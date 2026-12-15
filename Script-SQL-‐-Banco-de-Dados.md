```sql
-- =====================================================================
-- INCUBATEP (ITEP) — DDL PostgreSQL v3.0
-- Alinhado à ERS v2.0 + Referência Funcional do Processo Seletivo
-- Arquitetura: PostgreSQL + pgvector | Object Storage (S3/MinIO) para binários
--
-- Ajustes v3:
--   1) Removida a tabela chamado_suporte (pós-MVP / requisito desejável).
--   2) Removida a coluna url_acesso de submissao_arquivo (presigned URL é
--      gerada dinamicamente pelo back-end a partir de chave_s3).
--   3) disponibilidade_avaliador simplificada (sem dia_semana).
--   4) CHECK de empreendimento corrigida: razao_social/cnpj não são mais
--      obrigatórios no cadastro inicial (só na formalização); cnpj recebeu
--      unicidade parcial quando informado.
--   5) avaliacao_pitch agora permite banca com 1+ avaliadores por
--      agendamento_pitch (UNIQUE composta em vez de UNIQUE simples).
--   6) embedding de edital_conhecimento_chunk ajustado para VECTOR(1024)
--      (dimensão nativa do modelo qwen3-embedding:0.6b via Ollama).
-- =====================================================================

BEGIN;

-- ---------------------------------------------------------------------
-- 0. EXTENSÕES
-- ---------------------------------------------------------------------
CREATE EXTENSION IF NOT EXISTS "pgcrypto";   -- gen_random_uuid()
CREATE EXTENSION IF NOT EXISTS vector;       -- pgvector (RAG / embeddings)

-- ---------------------------------------------------------------------
-- 1. ENUMs
-- ---------------------------------------------------------------------
CREATE TYPE perfil_usuario            AS ENUM ('PROPONENTE', 'GESTOR', 'AVALIADOR');
CREATE TYPE modalidade_disponibilidade AS ENUM ('ONLINE', 'PRESENCIAL');
CREATE TYPE modalidade_edital         AS ENUM ('FLUXO_CONTINUO', 'PRAZO_DETERMINADO');
CREATE TYPE status_edital             AS ENUM ('RASCUNHO', 'ABERTO', 'ENCERRADO');
CREATE TYPE tipo_etapa_documento      AS ENUM ('SUBMISSAO', 'FORMALIZACAO');
CREATE TYPE enquadramento_empresa     AS ENUM ('PESSOA_FISICA', 'MEI', 'PESSOA_JURIDICA');
CREATE TYPE status_submissao          AS ENUM (
    'RASCUNHO', 'INSCRITA', 'EM_TRIAGEM_IA', 'AGUARDANDO_REVISAO_HUMANA',
    'CORRECAO_SOLICITADA', 'INAPTA_ETAPA_1', 'EM_RECURSO', 'APTA_PITCH',
    'PITCH_AGENDADO', 'APROVADA', 'REPROVADA', 'FORMALIZADA'
);
CREATE TYPE status_arquivo            AS ENUM ('PENDENTE', 'VALIDO', 'CORRECAO_SOLICITADA');
CREATE TYPE resultado_etapa1          AS ENUM ('APTA', 'CORRECAO_SOLICITADA', 'INAPTA');
CREATE TYPE deliberacao_recurso       AS ENUM ('PENDENTE', 'RECURSO_FAVORAVEL', 'RECURSO_NAO_FAVORAVEL');
CREATE TYPE status_agendamento        AS ENUM ('AGENDADO', 'CONCLUIDO', 'CANCELADO');
CREATE TYPE tipo_espaco_fisico        AS ENUM ('SALA', 'LABORATORIO', 'AREA_COMPARTILHADA', 'OUTRO');
CREATE TYPE status_formalizacao       AS ENUM ('PENDENTE', 'FORMALIZADA');

-- ---------------------------------------------------------------------
-- 2. A. USUÁRIOS, PERFIS E AVALIADORES
-- ---------------------------------------------------------------------
CREATE TABLE usuario (
    id                    BIGSERIAL PRIMARY KEY,
    nome                  VARCHAR(200) NOT NULL,
    email                 VARCHAR(200) NOT NULL UNIQUE,
    senha_hash            VARCHAR(255) NOT NULL,
    telefone              VARCHAR(30),
    perfil                perfil_usuario NOT NULL,
    ativo                 BOOLEAN NOT NULL DEFAULT TRUE,
    consentimento_lgpd    BOOLEAN NOT NULL DEFAULT FALSE,
    data_consentimento    TIMESTAMPTZ,
    criado_em             TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE proponente (
    id                BIGSERIAL PRIMARY KEY,
    usuario_id        BIGINT NOT NULL UNIQUE REFERENCES usuario(id) ON DELETE CASCADE,
    cpf               VARCHAR(14) NOT NULL UNIQUE,
    rg                VARCHAR(20),
    orgao_emissor     VARCHAR(20),
    data_emissao_rg   DATE,
    data_nascimento   DATE,
    nacionalidade     VARCHAR(80),
    naturalidade      VARCHAR(80),
    estado_civil      VARCHAR(30),
    profissao         VARCHAR(100),
    cargo             VARCHAR(100),
    logradouro        VARCHAR(150),
    numero            VARCHAR(20),
    complemento       VARCHAR(100),
    bairro            VARCHAR(100),
    cidade            VARCHAR(100),
    uf                CHAR(2),
    cep               VARCHAR(9)
);

CREATE TABLE area_atuacao (
    id          BIGSERIAL PRIMARY KEY,
    nome        VARCHAR(120) NOT NULL UNIQUE,
    descricao   TEXT
);

CREATE TABLE avaliador (
    id              BIGSERIAL PRIMARY KEY,
    usuario_id      BIGINT UNIQUE REFERENCES usuario(id) ON DELETE SET NULL,
    nome            VARCHAR(200) NOT NULL,
    email           VARCHAR(200) NOT NULL,
    especialidade   VARCHAR(150),
    ativo           BOOLEAN NOT NULL DEFAULT TRUE
);

-- N:N entre avaliador e área de atuação (cruzamento relacional do pitch)
CREATE TABLE avaliador_area (
    avaliador_id     BIGINT NOT NULL REFERENCES avaliador(id) ON DELETE CASCADE,
    area_atuacao_id  BIGINT NOT NULL REFERENCES area_atuacao(id) ON DELETE CASCADE,
    PRIMARY KEY (avaliador_id, area_atuacao_id)
);

-- Simplificada: apenas slots por data (sem recorrência semanal)
CREATE TABLE disponibilidade_avaliador (
    id                BIGSERIAL PRIMARY KEY,
    avaliador_id      BIGINT NOT NULL REFERENCES avaliador(id) ON DELETE CASCADE,
    data_disponivel   DATE NOT NULL,
    hora_inicio       TIME NOT NULL,
    hora_fim          TIME NOT NULL,
    modalidade        modalidade_disponibilidade NOT NULL,
    reservado         BOOLEAN NOT NULL DEFAULT FALSE,
    CHECK (hora_fim > hora_inicio)
);

-- ---------------------------------------------------------------------
-- 3. B. EDITAIS, DOCUMENTOS EXIGIDOS E BASE VETORIAL (RAG)
-- ---------------------------------------------------------------------
CREATE TABLE edital (
    id                      BIGSERIAL PRIMARY KEY,
    titulo                  VARCHAR(250) NOT NULL,
    descricao               TEXT,
    modalidade              modalidade_edital NOT NULL,
    data_inicio             DATE NOT NULL,
    data_fim                DATE,
    nota_corte              NUMERIC(4,2),
    prazo_recurso_dias      INTEGER NOT NULL DEFAULT 2,
    status                  status_edital NOT NULL DEFAULT 'RASCUNHO',
    arquivo_edital_s3_key   VARCHAR(500),
    modelo_projeto_s3_key   VARCHAR(500),
    CHECK (data_fim IS NULL OR data_fim >= data_inicio)
);

CREATE TABLE edital_documento_exigido (
    id                BIGSERIAL PRIMARY KEY,
    edital_id         BIGINT NOT NULL REFERENCES edital(id) ON DELETE CASCADE,
    nome_documento    VARCHAR(200) NOT NULL,
    descricao         TEXT,
    obrigatorio       BOOLEAN NOT NULL DEFAULT TRUE,
    tipo_etapa        tipo_etapa_documento NOT NULL
);

-- Chunks indexados do edital (texto + metadados + embedding) para RAG
-- Dimensão do vetor: 1024 (modelo Ollama qwen3-embedding:0.6b)
CREATE TABLE edital_conhecimento_chunk (
    id               BIGSERIAL PRIMARY KEY,
    edital_id        BIGINT NOT NULL REFERENCES edital(id) ON DELETE CASCADE,
    conteudo_texto   TEXT NOT NULL,
    metadados        JSONB NOT NULL DEFAULT '{}'::jsonb,
    embedding        VECTOR(1024) NOT NULL
);

-- ---------------------------------------------------------------------
-- 4. C. EMPREENDIMENTO, INTEGRANTES E SUBMISSÃO (ETAPA I)
-- ---------------------------------------------------------------------
CREATE TABLE empreendimento (
    id                     BIGSERIAL PRIMARY KEY,
    proponente_id          BIGINT NOT NULL REFERENCES proponente(id) ON DELETE CASCADE,
    area_atuacao_id        BIGINT NOT NULL REFERENCES area_atuacao(id),
    nome_empreendimento    VARCHAR(200) NOT NULL,
    nome_projeto           VARCHAR(200),
    segmento               VARCHAR(150),
    enquadramento          enquadramento_empresa NOT NULL,
    -- razao_social/cnpj são opcionais no cadastro inicial: a exigência de
    -- PJ/MEI é validada apenas na formalização (termo_adesao_formalizacao),
    -- quando os dados empresariais já estão consolidados.
    razao_social           VARCHAR(200),
    cnpj                   VARCHAR(18),
    nome_fantasia          VARCHAR(200),
    data_abertura          DATE,
    inscricao_estadual     VARCHAR(30),
    inscricao_municipal    VARCHAR(30),
    endereco_empresa       VARCHAR(250),
    trl_autodeclarado      SMALLINT CHECK (trl_autodeclarado BETWEEN 1 AND 9),
    trl_validado           SMALLINT CHECK (trl_validado BETWEEN 1 AND 9)
);

-- CNPJ é único apenas quando informado (permite múltiplos NULL enquanto
-- o empreendimento ainda não formalizou seus dados empresariais)
CREATE UNIQUE INDEX uq_empreendimento_cnpj
    ON empreendimento (cnpj)
    WHERE cnpj IS NOT NULL;

CREATE TABLE integrante_empreendimento (
    id                     BIGSERIAL PRIMARY KEY,
    empreendimento_id      BIGINT NOT NULL REFERENCES empreendimento(id) ON DELETE CASCADE,
    nome_completo          VARCHAR(200) NOT NULL,
    area_graduacao         VARCHAR(150),
    cpf                    VARCHAR(14) NOT NULL,
    logradouro             VARCHAR(150),
    numero                 VARCHAR(20),
    complemento            VARCHAR(100),
    cep                    VARCHAR(9),
    telefones_whatsapp     JSONB NOT NULL DEFAULT '[]'::jsonb,
    email                  VARCHAR(200)
);

CREATE TABLE submissao (
    id                             BIGSERIAL PRIMARY KEY,
    empreendimento_id              BIGINT NOT NULL REFERENCES empreendimento(id) ON DELETE CASCADE,
    edital_id                      BIGINT NOT NULL REFERENCES edital(id),
    status                         status_submissao NOT NULL DEFAULT 'RASCUNHO',
    data_submissao                 TIMESTAMPTZ,
    pesquisa_satisfacao_enviada    BOOLEAN NOT NULL DEFAULT FALSE,
    UNIQUE (empreendimento_id, edital_id)
);

-- 1:1 com submissao — 15 questões de caracterização (blocos 2.1 e 2.2)
CREATE TABLE submissao_questionario (
    id                                       BIGSERIAL PRIMARY KEY,
    submissao_id                             BIGINT NOT NULL UNIQUE REFERENCES submissao(id) ON DELETE CASCADE,
    -- Bloco 2.1 — Público / Negócio
    q01_historico_organizacao                TEXT,
    q02_matriz_swot_projeto                  TEXT,
    q03_oportunidades_impacto_regional        TEXT,
    q04_destaques_tecnologia_vantagem        TEXT,
    q05_market_share_setor                   TEXT,
    q06_concorrencia                         TEXT,
    q07_swot_concorrentes                    TEXT,
    q08_capital_fluxo_caixa_atual             TEXT,
    q09_projecao_receitas_despesas_ano1       TEXT,
    q10_qualificacoes_equipe                 TEXT,
    q11_perfil_empreendedor_socios           TEXT,
    -- Bloco 2.2 — Projeto / Mercado
    q12_potenciais_clientes_localizacao      TEXT,
    q13_pesquisa_mercado_previa               TEXT,
    q14_estimativa_vendas                    TEXT,
    q15_estrategia_captacao_clientes         TEXT
);

-- Metadados de arquivo — binário fica em Object Storage (S3/MinIO), nunca em
-- BYTEA. Sem url_acesso: o back-end gera Presigned URLs sob demanda a partir
-- de chave_s3, evitando links expirados/obsoletos persistidos no banco.
CREATE TABLE submissao_arquivo (
    id                     BIGSERIAL PRIMARY KEY,
    submissao_id           BIGINT NOT NULL REFERENCES submissao(id) ON DELETE CASCADE,
    documento_exigido_id   BIGINT REFERENCES edital_documento_exigido(id),
    nome_original          VARCHAR(300) NOT NULL,
    chave_s3               VARCHAR(500) NOT NULL,
    tipo_mime              VARCHAR(100),
    hash_sha256            CHAR(64),
    versao                 INTEGER NOT NULL DEFAULT 1,
    status_documento       status_arquivo NOT NULL DEFAULT 'PENDENTE',
    enviado_em             TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ---------------------------------------------------------------------
-- 5. D. TRIAGEM POR IA, PARECER HUMANO E RECURSO (ETAPA I)
-- ---------------------------------------------------------------------
-- Triagem assíncrona via LangChain4j + Ollama, critérios do item 7.3 do edital
CREATE TABLE triagem_ia (
    id                             BIGSERIAL PRIMARY KEY,
    submissao_id                   BIGINT NOT NULL UNIQUE REFERENCES submissao(id) ON DELETE CASCADE,
    nota_inovacao                  NUMERIC(4,2),
    nota_interacao_itep            NUMERIC(4,2),
    nota_viabilidade_tecnica       NUMERIC(4,2),
    nota_viabilidade_economica     NUMERIC(4,2),
    nota_capacidade_gerencial      NUMERIC(4,2),
    score_geral                    NUMERIC(4,2),
    trl_sugerido                   SMALLINT CHECK (trl_sugerido BETWEEN 1 AND 9),
    diagnostico_por_documento      JSONB NOT NULL DEFAULT '{}'::jsonb,
    pendencias_identificadas       TEXT,
    parecer_preliminar             TEXT,
    processado_em                  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Decisão humana (Human-in-the-Loop) obrigatória sobre a Etapa I
CREATE TABLE parecer_etapa1 (
    id                     BIGSERIAL PRIMARY KEY,
    submissao_id           BIGINT NOT NULL REFERENCES submissao(id) ON DELETE CASCADE,
    gestor_id              BIGINT NOT NULL REFERENCES usuario(id),
    resultado              resultado_etapa1 NOT NULL,
    motivo_justificativa   TEXT,
    texto_ressalva         TEXT,
    data_manifestacao      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (resultado = 'APTA' OR motivo_justificativa IS NOT NULL)
);

-- Recurso administrativo contra o resultado da Etapa I
CREATE TABLE recurso_etapa1 (
    id                        BIGSERIAL PRIMARY KEY,
    submissao_id              BIGINT NOT NULL REFERENCES submissao(id) ON DELETE CASCADE,
    argumentos_proponente     TEXT NOT NULL,
    data_interposicao         TIMESTAMPTZ NOT NULL DEFAULT now(),
    deliberacao               deliberacao_recurso NOT NULL DEFAULT 'PENDENTE',
    justificativa_banca       TEXT,
    avaliadores_banca         TEXT,
    gestor_responsavel_id     BIGINT REFERENCES usuario(id),
    data_deliberacao          TIMESTAMPTZ
);

-- ---------------------------------------------------------------------
-- 6. E. AGENDAMENTO E AVALIAÇÃO DO PITCH
-- ---------------------------------------------------------------------
CREATE TABLE agendamento_pitch (
    id                     BIGSERIAL PRIMARY KEY,
    submissao_id           BIGINT NOT NULL REFERENCES submissao(id) ON DELETE CASCADE,
    disponibilidade_id     BIGINT NOT NULL UNIQUE REFERENCES disponibilidade_avaliador(id),
    avaliador_id           BIGINT NOT NULL REFERENCES avaliador(id),
    data_hora_inicio       TIMESTAMPTZ NOT NULL,
    data_hora_fim          TIMESTAMPTZ NOT NULL,
    modalidade             modalidade_disponibilidade NOT NULL,
    link_reuniao_ou_sala   VARCHAR(300),
    token_avaliacao        UUID NOT NULL UNIQUE DEFAULT gen_random_uuid(),
    token_expira_em        TIMESTAMPTZ,
    link_enviado_em        TIMESTAMPTZ,
    status                 status_agendamento NOT NULL DEFAULT 'AGENDADO',
    CHECK (data_hora_fim > data_hora_inicio)
);

-- 5 critérios oficiais (nota 0 a 10) + média aritmética calculada.
-- Um mesmo agendamento_pitch pode receber avaliações de 1+ avaliadores da
-- banca; a UNIQUE composta impede que o mesmo avaliador avalie duas vezes
-- o mesmo pitch, sem limitar a banca a um único avaliador.
CREATE TABLE avaliacao_pitch (
    id                                    BIGSERIAL PRIMARY KEY,
    agendamento_pitch_id                  BIGINT NOT NULL REFERENCES agendamento_pitch(id) ON DELETE CASCADE,
    avaliador_id                          BIGINT NOT NULL REFERENCES avaliador(id),
    nota_perfil_empreendedor              NUMERIC(4,2) NOT NULL CHECK (nota_perfil_empreendedor BETWEEN 0 AND 10),
    nota_carater_inovador                 NUMERIC(4,2) NOT NULL CHECK (nota_carater_inovador BETWEEN 0 AND 10),
    nota_disponibilidade_financeira       NUMERIC(4,2) NOT NULL CHECK (nota_disponibilidade_financeira BETWEEN 0 AND 10),
    nota_conhecimento_mercado             NUMERIC(4,2) NOT NULL CHECK (nota_conhecimento_mercado BETWEEN 0 AND 10),
    nota_exequibilidade_gestao            NUMERIC(4,2) NOT NULL CHECK (nota_exequibilidade_gestao BETWEEN 0 AND 10),
    pontuacao_media                       NUMERIC(4,2) GENERATED ALWAYS AS (
        ROUND(
            (nota_perfil_empreendedor
             + nota_carater_inovador
             + nota_disponibilidade_financeira
             + nota_conhecimento_mercado
             + nota_exequibilidade_gestao) / 5.0
        , 2)
    ) STORED,
    parecer_tecnico          TEXT,
    assinatura_confirmada    BOOLEAN NOT NULL DEFAULT FALSE,
    data_avaliacao           TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (agendamento_pitch_id, avaliador_id)
);

-- ---------------------------------------------------------------------
-- 7. F. FORMALIZAÇÃO DE INGRESSO
-- ---------------------------------------------------------------------
CREATE TABLE termo_adesao_formalizacao (
    id                             BIGSERIAL PRIMARY KEY,
    submissao_id                   BIGINT NOT NULL UNIQUE REFERENCES submissao(id) ON DELETE CASCADE,
    usa_espaco_fisico              BOOLEAN NOT NULL DEFAULT FALSE,
    tipo_espaco                    tipo_espaco_fisico,
    identificacao_espaco           VARCHAR(100),
    metragem_m2                    NUMERIC(8,2),
    possui_cessao_equipamentos     BOOLEAN NOT NULL DEFAULT FALSE,
    status                         status_formalizacao NOT NULL DEFAULT 'PENDENTE',
    data_formalizacao              TIMESTAMPTZ,
    CHECK (NOT usa_espaco_fisico OR tipo_espaco IS NOT NULL)
);

CREATE TABLE equipamento_cedido (
    id                     BIGSERIAL PRIMARY KEY,
    termo_adesao_id        BIGINT NOT NULL REFERENCES termo_adesao_formalizacao(id) ON DELETE CASCADE,
    nome_bem               VARCHAR(200) NOT NULL,
    modelo                 VARCHAR(150),
    numero_tombamento      VARCHAR(50)
);

-- ---------------------------------------------------------------------
-- 8. G. AUDITORIA
-- ---------------------------------------------------------------------
CREATE TABLE historico_submissao (
    id                 BIGSERIAL PRIMARY KEY,
    submissao_id       BIGINT NOT NULL REFERENCES submissao(id) ON DELETE CASCADE,
    usuario_id         BIGINT REFERENCES usuario(id) ON DELETE SET NULL,
    status_anterior    status_submissao,
    status_novo        status_submissao NOT NULL,
    observacao         TEXT,
    registrado_em      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =====================================================================
-- 9. ÍNDICES
-- =====================================================================

-- Busca/listagem por edital e status (fluxos mais acessados do sistema)
CREATE INDEX idx_submissao_edital_id        ON submissao (edital_id);
CREATE INDEX idx_submissao_status           ON submissao (status);
CREATE INDEX idx_submissao_empreendimento   ON submissao (empreendimento_id);

CREATE INDEX idx_empreendimento_area_id     ON empreendimento (area_atuacao_id);
CREATE INDEX idx_empreendimento_proponente  ON empreendimento (proponente_id);

CREATE INDEX idx_edital_status              ON edital (status);
CREATE INDEX idx_edital_doc_exigido_edital   ON edital_documento_exigido (edital_id);

CREATE INDEX idx_submissao_arquivo_submissao ON submissao_arquivo (submissao_id);
CREATE INDEX idx_submissao_arquivo_status    ON submissao_arquivo (status_documento);

CREATE INDEX idx_parecer_etapa1_submissao    ON parecer_etapa1 (submissao_id);
CREATE INDEX idx_recurso_etapa1_submissao    ON recurso_etapa1 (submissao_id);
CREATE INDEX idx_recurso_etapa1_deliberacao  ON recurso_etapa1 (deliberacao);

CREATE INDEX idx_agendamento_pitch_submissao ON agendamento_pitch (submissao_id);
CREATE INDEX idx_agendamento_pitch_avaliador ON agendamento_pitch (avaliador_id);
CREATE INDEX idx_agendamento_pitch_status    ON agendamento_pitch (status);

CREATE INDEX idx_avaliacao_pitch_agendamento ON avaliacao_pitch (agendamento_pitch_id);

CREATE INDEX idx_disponibilidade_avaliador_id ON disponibilidade_avaliador (avaliador_id);
CREATE INDEX idx_avaliador_area_area_id       ON avaliador_area (area_atuacao_id);

CREATE INDEX idx_historico_submissao_id      ON historico_submissao (submissao_id);

-- Índice vetorial (HNSW) para busca por similaridade (RAG do edital)
CREATE INDEX idx_edital_chunk_edital_id      ON edital_conhecimento_chunk (edital_id);
CREATE INDEX idx_edital_chunk_embedding_hnsw ON edital_conhecimento_chunk
    USING hnsw (embedding vector_cosine_ops);

COMMIT;
```