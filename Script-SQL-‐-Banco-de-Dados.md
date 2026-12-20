```sql
-- =====================================================================
-- INCUBATEP (ITEP) — DDL PostgreSQL v4.0
-- Alinhado à ERS v3.1 + Diagrama TO-BE (BPMN) pós-3ª reunião
-- Stacks: PostgreSQL + pgvector (chatbot FAQ) + Google Drive (arquivos)
--
-- Mudanças estruturais v3 -> v4:
--   1) Removidas triagem_ia, parecer_etapa1, recurso_etapa1 (pipeline de
--      IA eliminada da avaliação/formalização; decisão 100% humana).
--   2) Removidos agendamento_pitch e disponibilidade_avaliador (pitch
--      passa a ser vídeo gravado, avaliado de forma assíncrona).
--   3) submissao passa a representar a fase ÚNICA (Submissão + Pitch
--      fundidos), com os 20 campos de caracterização (q01-q15 em texto
--      livre + q16-q20 já modelados em integrante_empreendimento).
--   4) avaliacao_pitch (5 notas fixas) dá lugar a avaliacao_submissao +
--      avaliacao_submissao_nota, suportando critérios 100% configuráveis
--      por edital (edital_criterio_avaliacao), banca de 3 avaliadores.
--   5) Nova tabela forum_mensagem (discussão entre avaliadores).
--   6) Metadados de arquivo migrados de S3/MinIO para Google Drive e
--      unificados em documento_drive (anexos, vídeo de pitch, PDF de
--      confirmação e Termo de Adesão elaborado/assinado).
--   7) Nova tabela termo_adesao (link único tokenizado para o Jurídico,
--      assinatura dupla Proponente + Gestor).
--   8) Nova tabela notificacao_email (resiliência/retentativa de envio).
--   9) Triggers para (a) validar a faixa min/max da nota lançada por
--      critério e (b) calcular automaticamente a média final da
--      submissão assim que os 3 pareceres estiverem assinados.
-- =====================================================================

BEGIN;

-- ---------------------------------------------------------------------
-- 0. EXTENSÕES
-- ---------------------------------------------------------------------
CREATE EXTENSION IF NOT EXISTS "pgcrypto";   -- gen_random_uuid()
CREATE EXTENSION IF NOT EXISTS vector;       -- pgvector (RAG do chatbot FAQ)

-- ---------------------------------------------------------------------
-- 1. ENUMs
-- ---------------------------------------------------------------------
CREATE TYPE perfil_usuario            AS ENUM ('PROPONENTE', 'GESTOR', 'AVALIADOR');
CREATE TYPE modalidade_edital         AS ENUM ('FLUXO_CONTINUO', 'PRAZO_DETERMINADO');
CREATE TYPE status_edital             AS ENUM ('RASCUNHO', 'ABERTO', 'ENCERRADO');
CREATE TYPE tipo_etapa_documento      AS ENUM ('SUBMISSAO', 'FORMALIZACAO');
CREATE TYPE enquadramento_empresa     AS ENUM ('PESSOA_FISICA', 'MEI', 'PESSOA_JURIDICA');

CREATE TYPE status_submissao          AS ENUM (
    'RECEBIDA', 'EM_AVALIACAO', 'APROVADA', 'REPROVADA',
    'FORMALIZACAO_LIBERADA', 'EM_CORRECAO_FORMALIZACAO',
    'AGUARDANDO_JURIDICO', 'AGUARDANDO_ASSINATURA', 'FORMALIZADA'
);
CREATE TYPE resultado_avaliacao       AS ENUM ('APROVADA', 'REPROVADA');

CREATE TYPE tipo_documento_drive      AS ENUM (
    'ANEXO_SUBMISSAO', 'VIDEO_PITCH', 'ANEXO_FORMALIZACAO',
    'PDF_CONFIRMACAO', 'TERMO_ADESAO_ELABORADO', 'TERMO_ADESAO_ASSINADO'
);
CREATE TYPE status_documento_drive    AS ENUM ('PENDENTE', 'VALIDO', 'CORRECAO_SOLICITADA');

CREATE TYPE tipo_espaco_fisico        AS ENUM ('SALA', 'LABORATORIO', 'AREA_COMPARTILHADA', 'OUTRO');
CREATE TYPE status_formalizacao       AS ENUM ('PENDENTE', 'EM_CORRECAO', 'CONFORME', 'CONCLUIDA');

CREATE TYPE status_termo_adesao       AS ENUM ('AGUARDANDO_JURIDICO', 'AGUARDANDO_ASSINATURA', 'ASSINADO');

CREATE TYPE tipo_notificacao          AS ENUM (
    'STATUS_INSCRICAO', 'NOVA_AVALIACAO', 'MENSAGEM_FORUM',
    'HANDOFF_JURIDICO', 'ASSINATURA_PENDENTE'
);
CREATE TYPE status_notificacao        AS ENUM ('PENDENTE', 'ENVIADA', 'FALHA');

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

-- Termo de Sigilo e Confidencialidade do avaliador: aceite registrado na
-- conta (RF015); a confirmação por assinatura digital de CADA parecer é
-- registrada, por sua vez, em avaliacao_submissao.assinatura_confirmada_em.
CREATE TABLE avaliador (
    id                        BIGSERIAL PRIMARY KEY,
    usuario_id                BIGINT UNIQUE REFERENCES usuario(id) ON DELETE SET NULL,
    nome                      VARCHAR(200) NOT NULL,
    email                     VARCHAR(200) NOT NULL,
    especialidade             VARCHAR(150),
    ativo                     BOOLEAN NOT NULL DEFAULT TRUE,
    termo_sigilo_aceito_em    TIMESTAMPTZ
);

-- N:N entre avaliador e área de atuação (base para a distribuição por
-- compatibilidade de área — RF014)
CREATE TABLE avaliador_area (
    avaliador_id     BIGINT NOT NULL REFERENCES avaliador(id) ON DELETE CASCADE,
    area_atuacao_id  BIGINT NOT NULL REFERENCES area_atuacao(id) ON DELETE CASCADE,
    PRIMARY KEY (avaliador_id, area_atuacao_id)
);

-- ---------------------------------------------------------------------
-- 3. B. EDITAIS, CRITÉRIOS CONFIGURÁVEIS E BASE VETORIAL (RAG do FAQ)
-- ---------------------------------------------------------------------
CREATE TABLE edital (
    id                        BIGSERIAL PRIMARY KEY,
    titulo                    VARCHAR(250) NOT NULL,
    descricao                 TEXT,
    modalidade                modalidade_edital NOT NULL,
    data_inicio               DATE NOT NULL,
    data_fim                  DATE,
    nota_corte_aprovacao      NUMERIC(5,2) NOT NULL,
    status                    status_edital NOT NULL DEFAULT 'RASCUNHO',
    arquivo_edital_drive_id   VARCHAR(200),
    modelo_projeto_drive_id   VARCHAR(200),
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

-- Critérios de avaliação 100% configuráveis pelo Gestor, por edital
-- (RF006) — substitui os critérios fixos do item 7.3 que antes vinham
-- da triagem por IA.
CREATE TABLE edital_criterio_avaliacao (
    id              BIGSERIAL PRIMARY KEY,
    edital_id       BIGINT NOT NULL REFERENCES edital(id) ON DELETE CASCADE,
    nome            VARCHAR(150) NOT NULL,
    descricao       TEXT,
    peso            NUMERIC(5,2) NOT NULL DEFAULT 1,
    nota_minima     NUMERIC(5,2) NOT NULL DEFAULT 0,
    nota_maxima     NUMERIC(5,2) NOT NULL DEFAULT 10,
    ativo           BOOLEAN NOT NULL DEFAULT TRUE,
    CHECK (nota_maxima > nota_minima)
);

-- Base de conhecimento do edital para o chatbot FAQ (RAG) — único uso de
-- IA da arquitetura (RF007/RF008). Dimensão 1024 = qwen3-embedding:0.6b.
CREATE TABLE edital_conhecimento_chunk (
    id               BIGSERIAL PRIMARY KEY,
    edital_id        BIGINT NOT NULL REFERENCES edital(id) ON DELETE CASCADE,
    conteudo_texto   TEXT NOT NULL,
    metadados        JSONB NOT NULL DEFAULT '{}'::jsonb,
    embedding        VECTOR(1024) NOT NULL
);

-- ---------------------------------------------------------------------
-- 4. C. EMPREENDIMENTO, INTEGRANTES E INSCRIÇÃO UNIFICADA
-- ---------------------------------------------------------------------
CREATE TABLE empreendimento (
    id                     BIGSERIAL PRIMARY KEY,
    proponente_id          BIGINT NOT NULL REFERENCES proponente(id) ON DELETE CASCADE,
    area_atuacao_id        BIGINT NOT NULL REFERENCES area_atuacao(id),
    nome_empreendimento    VARCHAR(200) NOT NULL,
    nome_projeto           VARCHAR(200),
    segmento               VARCHAR(150),
    enquadramento          enquadramento_empresa NOT NULL,
    -- razao_social/cnpj continuam opcionais na inscrição inicial; a
    -- conferência humana do Gestor na formalização (RF019) é quem exige
    -- e valida esses dados quando o enquadramento é MEI/PJ.
    razao_social           VARCHAR(200),
    cnpj                   VARCHAR(18),
    nome_fantasia          VARCHAR(200),
    data_abertura          DATE,
    inscricao_estadual     VARCHAR(30),
    inscricao_municipal    VARCHAR(30),
    endereco_empresa       VARCHAR(250)
);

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

-- Fase única (Submissão + Pitch fundidos). O resultado da banca de 3
-- avaliadores é consolidado diretamente aqui (media_final/resultado),
-- e o status reflete toda a linha do tempo exigida pelo RF013.
CREATE TABLE submissao (
    id                          BIGSERIAL PRIMARY KEY,
    empreendimento_id           BIGINT NOT NULL REFERENCES empreendimento(id) ON DELETE CASCADE,
    edital_id                   BIGINT NOT NULL REFERENCES edital(id),
    status                      status_submissao NOT NULL DEFAULT 'RECEBIDA',
    termo_sigilo_aceite_em      TIMESTAMPTZ NOT NULL,
    data_submissao              TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Preenchidos automaticamente (trigger) quando os 3 pareceres estão
    -- assinados; justificativa_reprovacao é preenchida pelo avaliador/
    -- Gestor antes da confirmação (RF016).
    media_final                 NUMERIC(5,2),
    resultado_calculado         resultado_avaliacao,
    justificativa_reprovacao    TEXT,
    decisao_confirmada_em       TIMESTAMPTZ,
    decisao_confirmada_por      BIGINT REFERENCES usuario(id),
    UNIQUE (empreendimento_id, edital_id),
    CHECK (
        decisao_confirmada_em IS NULL
        OR resultado_calculado <> 'REPROVADA'
        OR justificativa_reprovacao IS NOT NULL
    )
);

-- 1:1 com submissao — questões de texto livre dos blocos 2.1/2.2 da
-- Referência Funcional (as questões 16-20, sobre os integrantes, já são
-- modeladas estruturalmente em integrante_empreendimento).
CREATE TABLE submissao_questionario (
    id                                       BIGSERIAL PRIMARY KEY,
    submissao_id                             BIGINT NOT NULL UNIQUE REFERENCES submissao(id) ON DELETE CASCADE,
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
    q12_potenciais_clientes_localizacao      TEXT,
    q13_pesquisa_mercado_previa               TEXT,
    q14_estimativa_vendas                    TEXT,
    q15_estrategia_captacao_clientes         TEXT
);

-- Metadados unificados de TODO arquivo do processo armazenado no Google
-- Drive da Incubatep (RF018): anexos da inscrição, vídeo de pitch,
-- anexos da formalização, PDF de confirmação e Termo de Adesão
-- (elaborado pelo Jurídico e, por fim, assinado). O banco nunca guarda
-- binário — apenas o id/link do arquivo no Drive.
CREATE TABLE documento_drive (
    id                     BIGSERIAL PRIMARY KEY,
    submissao_id           BIGINT NOT NULL REFERENCES submissao(id) ON DELETE CASCADE,
    documento_exigido_id   BIGINT REFERENCES edital_documento_exigido(id),
    tipo                   tipo_documento_drive NOT NULL,
    nome_original          VARCHAR(300) NOT NULL,
    drive_file_id          VARCHAR(200) NOT NULL,
    drive_link             VARCHAR(500),
    tipo_mime              VARCHAR(100),
    hash_sha256            CHAR(64),
    tamanho_bytes          BIGINT,
    duracao_segundos       INTEGER,
    versao                 INTEGER NOT NULL DEFAULT 1,
    status_documento       status_documento_drive NOT NULL DEFAULT 'PENDENTE',
    enviado_em             TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (tipo <> 'VIDEO_PITCH' OR duracao_segundos IS NOT NULL)
);

-- Garante no máximo um vídeo de pitch "corrente" por inscrição
CREATE UNIQUE INDEX uq_documento_drive_video_pitch
    ON documento_drive (submissao_id)
    WHERE tipo = 'VIDEO_PITCH';

-- ---------------------------------------------------------------------
-- 5. D. AVALIAÇÃO POR BANCA (3 AVALIADORES) E FÓRUM
-- ---------------------------------------------------------------------
-- Um parecer por avaliador, por inscrição (UNIQUE). A média final só é
-- calculada quando exatamente 3 pareceres distintos estão assinados
-- (ver trigger fn_consolidar_avaliacao_submissao mais abaixo).
CREATE TABLE avaliacao_submissao (
    id                         BIGSERIAL PRIMARY KEY,
    submissao_id               BIGINT NOT NULL REFERENCES submissao(id) ON DELETE CASCADE,
    avaliador_id               BIGINT NOT NULL REFERENCES avaliador(id),
    parecer_tecnico            TEXT,
    assinatura_confirmada_em   TIMESTAMPTZ,
    data_avaliacao             TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (submissao_id, avaliador_id)
);

-- Nota lançada por critério configurável do edital
CREATE TABLE avaliacao_submissao_nota (
    id                        BIGSERIAL PRIMARY KEY,
    avaliacao_submissao_id    BIGINT NOT NULL REFERENCES avaliacao_submissao(id) ON DELETE CASCADE,
    criterio_id               BIGINT NOT NULL REFERENCES edital_criterio_avaliacao(id),
    nota                      NUMERIC(5,2) NOT NULL CHECK (nota >= 0),
    UNIQUE (avaliacao_submissao_id, criterio_id)
);

-- Fórum de discussão por inscrição, entre os avaliadores (RF017)
CREATE TABLE forum_mensagem (
    id              BIGSERIAL PRIMARY KEY,
    submissao_id    BIGINT NOT NULL REFERENCES submissao(id) ON DELETE CASCADE,
    avaliador_id    BIGINT NOT NULL REFERENCES avaliador(id),
    mensagem        TEXT NOT NULL,
    criado_em       TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ---------------------------------------------------------------------
-- 6. E. FORMALIZAÇÃO, JURÍDICO E TERMO DE ADESÃO
-- ---------------------------------------------------------------------
CREATE TABLE formalizacao (
    id                             BIGSERIAL PRIMARY KEY,
    submissao_id                   BIGINT NOT NULL UNIQUE REFERENCES submissao(id) ON DELETE CASCADE,
    usa_espaco_fisico              BOOLEAN NOT NULL DEFAULT FALSE,
    tipo_espaco                    tipo_espaco_fisico,
    identificacao_espaco           VARCHAR(100),
    metragem_m2                    NUMERIC(8,2),
    possui_cessao_equipamentos     BOOLEAN NOT NULL DEFAULT FALSE,
    status                         status_formalizacao NOT NULL DEFAULT 'PENDENTE',
    observacoes_correcao           TEXT,
    revisado_por                   BIGINT REFERENCES usuario(id),
    revisado_em                    TIMESTAMPTZ,
    CHECK (NOT usa_espaco_fisico OR tipo_espaco IS NOT NULL),
    CHECK (status <> 'EM_CORRECAO' OR observacoes_correcao IS NOT NULL)
);

CREATE TABLE equipamento_cedido (
    id                     BIGSERIAL PRIMARY KEY,
    formalizacao_id        BIGINT NOT NULL REFERENCES formalizacao(id) ON DELETE CASCADE,
    nome_bem               VARCHAR(200) NOT NULL,
    modelo                 VARCHAR(150),
    numero_tombamento      VARCHAR(50)
);

-- Handoff ao setor Jurídico via link único tokenizado (RF020) e
-- assinatura dupla (Proponente + Gestor) do Termo de Adesão (RF021).
CREATE TABLE termo_adesao (
    id                         BIGSERIAL PRIMARY KEY,
    submissao_id               BIGINT NOT NULL UNIQUE REFERENCES submissao(id) ON DELETE CASCADE,
    link_token                 UUID NOT NULL UNIQUE DEFAULT gen_random_uuid(),
    link_expira_em             TIMESTAMPTZ NOT NULL,
    link_usado_em              TIMESTAMPTZ,
    enviado_juridico_em        TIMESTAMPTZ NOT NULL DEFAULT now(),
    assinado_proponente_em     TIMESTAMPTZ,
    assinado_gestor_em         TIMESTAMPTZ,
    status                     status_termo_adesao NOT NULL DEFAULT 'AGUARDANDO_JURIDICO'
);

-- ---------------------------------------------------------------------
-- 7. F. AUDITORIA E NOTIFICAÇÕES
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

-- Log de notificações por e-mail com suporte a retentativa (RNF012)
CREATE TABLE notificacao_email (
    id                     BIGSERIAL PRIMARY KEY,
    submissao_id           BIGINT REFERENCES submissao(id) ON DELETE CASCADE,
    destinatario_email     VARCHAR(200) NOT NULL,
    tipo                   tipo_notificacao NOT NULL,
    status                 status_notificacao NOT NULL DEFAULT 'PENDENTE',
    tentativas             INTEGER NOT NULL DEFAULT 0,
    criado_em              TIMESTAMPTZ NOT NULL DEFAULT now(),
    enviado_em             TIMESTAMPTZ
);

-- =====================================================================
-- 8. REGRAS AUTOMATIZADAS (TRIGGERS)
-- =====================================================================

-- 8.1 Valida que toda nota lançada respeita a faixa [nota_minima,
--     nota_maxima] configurada pelo Gestor para o critério (RF006/RF015).
CREATE OR REPLACE FUNCTION fn_valida_faixa_nota() RETURNS TRIGGER AS $$
DECLARE
    v_min NUMERIC(5,2);
    v_max NUMERIC(5,2);
BEGIN
    SELECT nota_minima, nota_maxima INTO v_min, v_max
    FROM edital_criterio_avaliacao
    WHERE id = NEW.criterio_id;

    IF NEW.nota < v_min OR NEW.nota > v_max THEN
        RAISE EXCEPTION 'Nota % fora da faixa permitida [%, %] para o critério %',
            NEW.nota, v_min, v_max, NEW.criterio_id;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_valida_faixa_nota
    BEFORE INSERT OR UPDATE ON avaliacao_submissao_nota
    FOR EACH ROW EXECUTE FUNCTION fn_valida_faixa_nota();

-- 8.2 Consolida automaticamente a média final da inscrição assim que os
--     3 pareceres distintos estiverem assinados (RF016): calcula a média
--     ponderada pelos pesos dos critérios e grava o resultado calculado.
--     A confirmação final (com justificativa, se reprovada) permanece
--     uma ação humana, registrada em decisao_confirmada_em/_por.
CREATE OR REPLACE FUNCTION fn_consolidar_avaliacao_submissao() RETURNS TRIGGER AS $$
DECLARE
    v_submissao_id BIGINT;
    v_qtd_assinados INTEGER;
    v_media NUMERIC(5,2);
    v_nota_corte NUMERIC(5,2);
BEGIN
    v_submissao_id := NEW.submissao_id;

    SELECT COUNT(*) INTO v_qtd_assinados
    FROM avaliacao_submissao
    WHERE submissao_id = v_submissao_id
      AND assinatura_confirmada_em IS NOT NULL;

    IF v_qtd_assinados >= 3 THEN
        SELECT
            ROUND(SUM(n.nota * c.peso) / NULLIF(SUM(c.peso), 0), 2)
        INTO v_media
        FROM avaliacao_submissao a
        JOIN avaliacao_submissao_nota n ON n.avaliacao_submissao_id = a.id
        JOIN edital_criterio_avaliacao c ON c.id = n.criterio_id
        WHERE a.submissao_id = v_submissao_id
          AND a.assinatura_confirmada_em IS NOT NULL;

        SELECT e.nota_corte_aprovacao INTO v_nota_corte
        FROM submissao s
        JOIN edital e ON e.id = s.edital_id
        WHERE s.id = v_submissao_id;

        UPDATE submissao
        SET media_final = v_media,
            resultado_calculado = CASE
                WHEN v_media >= v_nota_corte THEN 'APROVADA'::resultado_avaliacao
                ELSE 'REPROVADA'::resultado_avaliacao
            END
        WHERE id = v_submissao_id;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_consolidar_avaliacao_submissao
    AFTER INSERT OR UPDATE OF assinatura_confirmada_em ON avaliacao_submissao
    FOR EACH ROW
    WHEN (NEW.assinatura_confirmada_em IS NOT NULL)
    EXECUTE FUNCTION fn_consolidar_avaliacao_submissao();

-- =====================================================================
-- 9. ÍNDICES
-- =====================================================================

CREATE INDEX idx_submissao_edital_id         ON submissao (edital_id);
CREATE INDEX idx_submissao_status            ON submissao (status);
CREATE INDEX idx_submissao_empreendimento    ON submissao (empreendimento_id);

CREATE INDEX idx_empreendimento_area_id      ON empreendimento (area_atuacao_id);
CREATE INDEX idx_empreendimento_proponente   ON empreendimento (proponente_id);

CREATE INDEX idx_edital_status               ON edital (status);
CREATE INDEX idx_edital_doc_exigido_edital    ON edital_documento_exigido (edital_id);
CREATE INDEX idx_edital_criterio_edital_id    ON edital_criterio_avaliacao (edital_id);

CREATE INDEX idx_documento_drive_submissao    ON documento_drive (submissao_id);
CREATE INDEX idx_documento_drive_status       ON documento_drive (status_documento);
CREATE INDEX idx_documento_drive_tipo         ON documento_drive (tipo);

CREATE INDEX idx_avaliacao_submissao_id       ON avaliacao_submissao (submissao_id);
CREATE INDEX idx_avaliacao_submissao_avaliador ON avaliacao_submissao (avaliador_id);
CREATE INDEX idx_avaliacao_nota_avaliacao_id  ON avaliacao_submissao_nota (avaliacao_submissao_id);

CREATE INDEX idx_forum_mensagem_submissao     ON forum_mensagem (submissao_id);

CREATE INDEX idx_avaliador_area_area_id       ON avaliador_area (area_atuacao_id);

CREATE INDEX idx_historico_submissao_id       ON historico_submissao (submissao_id);

CREATE INDEX idx_notificacao_status           ON notificacao_email (status);
CREATE INDEX idx_notificacao_submissao        ON notificacao_email (submissao_id);

-- Índice vetorial (HNSW) para busca por similaridade (RAG do chatbot FAQ)
CREATE INDEX idx_edital_chunk_edital_id       ON edital_conhecimento_chunk (edital_id);
CREATE INDEX idx_edital_chunk_embedding_hnsw  ON edital_conhecimento_chunk
    USING hnsw (embedding vector_cosine_ops);

COMMIT;
```