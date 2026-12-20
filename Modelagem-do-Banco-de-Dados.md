```mermaid
%% =====================================================================
%% DER — INCUBATEP (ITEP) — v4.0
%% Alinhado à ERS v3.1 + Diagrama TO-BE (BPMN) pós-3ª reunião
%% Stacks: PostgreSQL + pgvector (chatbot FAQ) + Google Drive (arquivos)
%% Sem pipeline de IA na avaliação/formalização | Sem agendamento de pitch
%% Inscrição unificada (Submissão + Pitch) | Banca de 3 avaliadores
%% =====================================================================
erDiagram

    %% ---------------------------------------------------------------
    %% A. USUÁRIOS, PERFIS E AVALIADORES
    %% ---------------------------------------------------------------
    USUARIO {
        bigint id PK
        varchar nome
        varchar email UK
        varchar senha_hash
        varchar telefone
        varchar perfil "PROPONENTE|GESTOR|AVALIADOR"
        boolean ativo
        boolean consentimento_lgpd
        timestamp data_consentimento
        timestamp criado_em
    }

    PROPONENTE {
        bigint id PK
        bigint usuario_id FK
        varchar cpf UK
        varchar rg
        varchar orgao_emissor
        date data_emissao_rg
        date data_nascimento
        varchar nacionalidade
        varchar naturalidade
        varchar estado_civil
        varchar profissao
        varchar cargo
        varchar logradouro
        varchar numero
        varchar complemento
        varchar bairro
        varchar cidade
        char uf
        varchar cep
    }

    AREA_ATUACAO {
        bigint id PK
        varchar nome
        text descricao
    }

    AVALIADOR {
        bigint id PK
        bigint usuario_id FK "nullable"
        varchar nome
        varchar email
        varchar especialidade
        boolean ativo
        timestamp termo_sigilo_aceito_em "aceite de conta (RF015)"
    }

    AVALIADOR_AREA {
        bigint avaliador_id FK
        bigint area_atuacao_id FK
    }

    %% ---------------------------------------------------------------
    %% B. EDITAIS, CRITÉRIOS CONFIGURÁVEIS E BASE VETORIAL (RAG do FAQ)
    %% ---------------------------------------------------------------
    EDITAL {
        bigint id PK
        varchar titulo
        text descricao
        varchar modalidade "FLUXO_CONTINUO|PRAZO_DETERMINADO"
        date data_inicio
        date data_fim
        numeric nota_corte_aprovacao "media minima configuravel"
        varchar status "RASCUNHO|ABERTO|ENCERRADO"
        varchar arquivo_edital_drive_id
        varchar modelo_projeto_drive_id "template p/ download"
    }

    EDITAL_DOCUMENTO_EXIGIDO {
        bigint id PK
        bigint edital_id FK
        varchar nome_documento
        text descricao
        boolean obrigatorio
        varchar tipo_etapa "SUBMISSAO|FORMALIZACAO"
    }

    EDITAL_CRITERIO_AVALIACAO {
        bigint id PK
        bigint edital_id FK
        varchar nome
        text descricao
        numeric peso
        numeric nota_minima
        numeric nota_maxima
        boolean ativo
    }

    EDITAL_CONHECIMENTO_CHUNK {
        bigint id PK
        bigint edital_id FK
        text conteudo_texto
        jsonb metadados
        vector embedding "pgvector VECTOR(1024) - qwen3-embedding:0.6b"
    }

    %% ---------------------------------------------------------------
    %% C. EMPREENDIMENTO, INTEGRANTES E INSCRIÇÃO UNIFICADA
    %% ---------------------------------------------------------------
    EMPREENDIMENTO {
        bigint id PK
        bigint proponente_id FK
        bigint area_atuacao_id FK
        varchar nome_empreendimento
        varchar nome_projeto
        varchar segmento
        varchar enquadramento "PESSOA_FISICA|MEI|PESSOA_JURIDICA"
        varchar razao_social "confirmado na formalizacao"
        varchar cnpj "confirmado na formalizacao"
        varchar nome_fantasia
        date data_abertura
        varchar inscricao_estadual
        varchar inscricao_municipal
        varchar endereco_empresa
    }

    INTEGRANTE_EMPREENDIMENTO {
        bigint id PK
        bigint empreendimento_id FK
        varchar nome_completo
        varchar area_graduacao
        varchar cpf
        varchar logradouro
        varchar numero
        varchar complemento
        varchar cep
        jsonb telefones_whatsapp
        varchar email
    }

    SUBMISSAO {
        bigint id PK
        bigint empreendimento_id FK
        bigint edital_id FK
        varchar status "RECEBIDA|EM_AVALIACAO|APROVADA|REPROVADA|FORMALIZACAO_LIBERADA|EM_CORRECAO_FORMALIZACAO|AGUARDANDO_JURIDICO|AGUARDANDO_ASSINATURA|FORMALIZADA"
        timestamp termo_sigilo_aceite_em "aceite obrigatorio do proponente"
        timestamp data_submissao
        numeric media_final "calculada (3 avaliadores)"
        varchar resultado_calculado "APROVADA|REPROVADA"
        text justificativa_reprovacao
        timestamp decisao_confirmada_em
        bigint decisao_confirmada_por FK "-> USUARIO"
    }

    SUBMISSAO_QUESTIONARIO {
        bigint id PK
        bigint submissao_id FK "UK 1:1"
        text q01_historico_organizacao
        text q02_matriz_swot_projeto
        text q03_oportunidades_impacto_regional
        text q04_destaques_tecnologia_vantagem
        text q05_market_share_setor
        text q06_concorrencia
        text q07_swot_concorrentes
        text q08_capital_fluxo_caixa_atual
        text q09_projecao_receitas_despesas_ano1
        text q10_qualificacoes_equipe
        text q11_perfil_empreendedor_socios
        text q12_potenciais_clientes_localizacao
        text q13_pesquisa_mercado_previa
        text q14_estimativa_vendas
        text q15_estrategia_captacao_clientes
    }

    %% Metadados unificados de TODO arquivo do processo salvo no Drive:
    %% anexos da inscrição, vídeo de pitch, anexos da formalização,
    %% PDF de confirmação e Termo de Adesão (elaborado/assinado).
    DOCUMENTO_DRIVE {
        bigint id PK
        bigint submissao_id FK
        bigint documento_exigido_id FK "nullable"
        varchar tipo "ANEXO_SUBMISSAO|VIDEO_PITCH|ANEXO_FORMALIZACAO|PDF_CONFIRMACAO|TERMO_ADESAO_ELABORADO|TERMO_ADESAO_ASSINADO"
        varchar nome_original
        varchar drive_file_id
        varchar drive_link
        varchar tipo_mime
        varchar hash_sha256
        bigint tamanho_bytes
        int duracao_segundos "somente VIDEO_PITCH"
        int versao
        varchar status_documento "PENDENTE|VALIDO|CORRECAO_SOLICITADA"
        timestamp enviado_em
    }

    %% ---------------------------------------------------------------
    %% D. AVALIAÇÃO POR BANCA (3 AVALIADORES) E FÓRUM
    %% ---------------------------------------------------------------
    AVALIACAO_SUBMISSAO {
        bigint id PK
        bigint submissao_id FK
        bigint avaliador_id FK
        text parecer_tecnico
        timestamp assinatura_confirmada_em "assinatura digital do parecer"
        timestamp data_avaliacao
    }

    AVALIACAO_SUBMISSAO_NOTA {
        bigint id PK
        bigint avaliacao_submissao_id FK
        bigint criterio_id FK "-> EDITAL_CRITERIO_AVALIACAO"
        numeric nota
    }

    FORUM_MENSAGEM {
        bigint id PK
        bigint submissao_id FK
        bigint avaliador_id FK
        text mensagem
        timestamp criado_em
    }

    %% ---------------------------------------------------------------
    %% E. FORMALIZAÇÃO, JURÍDICO E TERMO DE ADESÃO
    %% ---------------------------------------------------------------
    FORMALIZACAO {
        bigint id PK
        bigint submissao_id FK "UK 1:1"
        boolean usa_espaco_fisico
        varchar tipo_espaco "SALA|LABORATORIO|AREA_COMPARTILHADA|OUTRO"
        varchar identificacao_espaco
        numeric metragem_m2
        boolean possui_cessao_equipamentos
        varchar status "PENDENTE|EM_CORRECAO|CONFORME|CONCLUIDA"
        text observacoes_correcao
        bigint revisado_por FK "-> USUARIO (Gestor)"
        timestamp revisado_em
    }

    EQUIPAMENTO_CEDIDO {
        bigint id PK
        bigint formalizacao_id FK
        varchar nome_bem
        varchar modelo
        varchar numero_tombamento
    }

    TERMO_ADESAO {
        bigint id PK
        bigint submissao_id FK "UK 1:1"
        uuid link_token UK "uso unico, nao sequencial"
        timestamp link_expira_em
        timestamp link_usado_em
        timestamp enviado_juridico_em
        timestamp assinado_proponente_em
        timestamp assinado_gestor_em
        varchar status "AGUARDANDO_JURIDICO|AGUARDANDO_ASSINATURA|ASSINADO"
    }

    %% ---------------------------------------------------------------
    %% F. AUDITORIA E NOTIFICAÇÕES
    %% ---------------------------------------------------------------
    HISTORICO_SUBMISSAO {
        bigint id PK
        bigint submissao_id FK
        bigint usuario_id FK "nullable"
        varchar status_anterior
        varchar status_novo
        text observacao
        timestamp registrado_em
    }

    NOTIFICACAO_EMAIL {
        bigint id PK
        bigint submissao_id FK "nullable"
        varchar destinatario_email
        varchar tipo "STATUS_INSCRICAO|NOVA_AVALIACAO|MENSAGEM_FORUM|HANDOFF_JURIDICO|ASSINATURA_PENDENTE"
        varchar status "PENDENTE|ENVIADA|FALHA"
        int tentativas
        timestamp criado_em
        timestamp enviado_em
    }

    %% =====================================================================
    %% RELACIONAMENTOS
    %% =====================================================================

    USUARIO       ||--o| PROPONENTE               : "e um"
    USUARIO       |o--o| AVALIADOR                 : "e um (opcional)"
    USUARIO       ||--o{ SUBMISSAO                 : "confirma decisao"
    USUARIO       ||--o{ FORMALIZACAO              : "revisa (Gestor)"
    USUARIO       ||--o{ HISTORICO_SUBMISSAO       : "registra"

    PROPONENTE    ||--o{ EMPREENDIMENTO            : "possui"

    AREA_ATUACAO  ||--o{ EMPREENDIMENTO            : "classifica"
    AREA_ATUACAO  ||--o{ AVALIADOR_AREA            : "associa"
    AVALIADOR     ||--o{ AVALIADOR_AREA            : "atua em"
    AVALIADOR     ||--o{ AVALIACAO_SUBMISSAO       : "emite parecer"
    AVALIADOR     ||--o{ FORUM_MENSAGEM            : "participa"

    EDITAL        ||--o{ EDITAL_DOCUMENTO_EXIGIDO  : "exige"
    EDITAL        ||--o{ EDITAL_CRITERIO_AVALIACAO : "configura"
    EDITAL        ||--o{ EDITAL_CONHECIMENTO_CHUNK : "indexa (RAG do FAQ)"
    EDITAL        ||--o{ SUBMISSAO                 : "recebe"

    EMPREENDIMENTO ||--o{ INTEGRANTE_EMPREENDIMENTO : "possui"
    EMPREENDIMENTO ||--o{ SUBMISSAO                 : "gera"

    SUBMISSAO     ||--|| SUBMISSAO_QUESTIONARIO     : "possui"
    SUBMISSAO     ||--o{ DOCUMENTO_DRIVE            : "armazena no Drive"
    EDITAL_DOCUMENTO_EXIGIDO ||--o{ DOCUMENTO_DRIVE  : "e atendido por"
    SUBMISSAO     ||--o{ AVALIACAO_SUBMISSAO        : "e avaliada por (3x)"
    SUBMISSAO     ||--o{ FORUM_MENSAGEM             : "possui fórum"
    SUBMISSAO     ||--o| FORMALIZACAO               : "formaliza"
    SUBMISSAO     ||--o| TERMO_ADESAO               : "gera"
    SUBMISSAO     ||--o{ HISTORICO_SUBMISSAO        : "audita"
    SUBMISSAO     ||--o{ NOTIFICACAO_EMAIL          : "dispara"

    AVALIACAO_SUBMISSAO ||--o{ AVALIACAO_SUBMISSAO_NOTA : "lanca notas por criterio"
    EDITAL_CRITERIO_AVALIACAO ||--o{ AVALIACAO_SUBMISSAO_NOTA : "e referenciado por"

    FORMALIZACAO  ||--o{ EQUIPAMENTO_CEDIDO         : "lista"
```