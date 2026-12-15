```mermaid
erDiagram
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
    }

    AVALIADOR_AREA {
        bigint avaliador_id FK
        bigint area_atuacao_id FK
    }

    DISPONIBILIDADE_AVALIADOR {
        bigint id PK
        bigint avaliador_id FK
        date data_disponivel
        time hora_inicio
        time hora_fim
        varchar modalidade "ONLINE|PRESENCIAL"
        boolean reservado
    }

    EDITAL {
        bigint id PK
        varchar titulo
        text descricao
        varchar modalidade "FLUXO_CONTINUO|PRAZO_DETERMINADO"
        date data_inicio
        date data_fim
        numeric nota_corte
        int prazo_recurso_dias
        varchar status "RASCUNHO|ABERTO|ENCERRADO"
        varchar arquivo_edital_s3_key
        varchar modelo_projeto_s3_key
    }

    EDITAL_DOCUMENTO_EXIGIDO {
        bigint id PK
        bigint edital_id FK
        varchar nome_documento
        text descricao
        boolean obrigatorio
        varchar tipo_etapa "SUBMISSAO|FORMALIZACAO"
    }

    EDITAL_CONHECIMENTO_CHUNK {
        bigint id PK
        bigint edital_id FK
        text conteudo_texto
        jsonb metadados
        vector embedding "pgvector VECTOR(1024) - qwen3-embedding:0.6b"
    }

    EMPREENDIMENTO {
        bigint id PK
        bigint proponente_id FK
        bigint area_atuacao_id FK
        varchar nome_empreendimento
        varchar nome_projeto
        varchar segmento
        varchar enquadramento "PESSOA_FISICA|MEI|PESSOA_JURIDICA"
        varchar razao_social "preenchido na formalizacao"
        varchar cnpj "preenchido na formalizacao"
        varchar nome_fantasia
        date data_abertura
        varchar inscricao_estadual
        varchar inscricao_municipal
        varchar endereco_empresa
        smallint trl_autodeclarado "1..9"
        smallint trl_validado "1..9"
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
        varchar status "RASCUNHO|INSCRITA|EM_TRIAGEM_IA|AGUARDANDO_REVISAO_HUMANA|CORRECAO_SOLICITADA|INAPTA_ETAPA_1|EM_RECURSO|APTA_PITCH|PITCH_AGENDADO|APROVADA|REPROVADA|FORMALIZADA"
        timestamp data_submissao
        boolean pesquisa_satisfacao_enviada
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

    SUBMISSAO_ARQUIVO {
        bigint id PK
        bigint submissao_id FK
        bigint documento_exigido_id FK
        varchar nome_original
        varchar chave_s3
        varchar tipo_mime
        varchar hash_sha256
        int versao
        varchar status_documento "PENDENTE|VALIDO|CORRECAO_SOLICITADA"
        timestamp enviado_em
    }

    TRIAGEM_IA {
        bigint id PK
        bigint submissao_id FK
        numeric nota_inovacao
        numeric nota_interacao_itep
        numeric nota_viabilidade_tecnica
        numeric nota_viabilidade_economica
        numeric nota_capacidade_gerencial
        numeric score_geral
        smallint trl_sugerido
        jsonb diagnostico_por_documento
        text pendencias_identificadas
        text parecer_preliminar
        timestamp processado_em
    }

    PARECER_ETAPA1 {
        bigint id PK
        bigint submissao_id FK
        bigint gestor_id FK "-> USUARIO"
        varchar resultado "APTA|CORRECAO_SOLICITADA|INAPTA"
        text motivo_justificativa
        text texto_ressalva
        timestamp data_manifestacao
    }

    RECURSO_ETAPA1 {
        bigint id PK
        bigint submissao_id FK
        text argumentos_proponente
        timestamp data_interposicao
        varchar deliberacao "PENDENTE|RECURSO_FAVORAVEL|RECURSO_NAO_FAVORAVEL"
        text justificativa_banca
        text avaliadores_banca
        bigint gestor_responsavel_id FK "-> USUARIO"
        timestamp data_deliberacao
    }

    AGENDAMENTO_PITCH {
        bigint id PK
        bigint submissao_id FK
        bigint disponibilidade_id FK "-> DISPONIBILIDADE_AVALIADOR"
        bigint avaliador_id FK
        timestamp data_hora_inicio
        timestamp data_hora_fim
        varchar modalidade "ONLINE|PRESENCIAL"
        varchar link_reuniao_ou_sala
        uuid token_avaliacao UK
        timestamp token_expira_em
        timestamp link_enviado_em
        varchar status "AGENDADO|CONCLUIDO|CANCELADO"
    }

    AVALIACAO_PITCH {
        bigint id PK
        bigint agendamento_pitch_id FK
        bigint avaliador_id FK
        numeric nota_perfil_empreendedor "0..10"
        numeric nota_carater_inovador "0..10"
        numeric nota_disponibilidade_financeira "0..10"
        numeric nota_conhecimento_mercado "0..10"
        numeric nota_exequibilidade_gestao "0..10"
        numeric pontuacao_media "calculada"
        text parecer_tecnico
        boolean assinatura_confirmada
        timestamp data_avaliacao
    }

    TERMO_ADESAO_FORMALIZACAO {
        bigint id PK
        bigint submissao_id FK
        boolean usa_espaco_fisico
        varchar tipo_espaco "SALA|LABORATORIO|AREA_COMPARTILHADA|OUTRO"
        varchar identificacao_espaco
        numeric metragem_m2
        boolean possui_cessao_equipamentos
        varchar status "PENDENTE|FORMALIZADA"
        timestamp data_formalizacao
    }

    EQUIPAMENTO_CEDIDO {
        bigint id PK
        bigint termo_adesao_id FK
        varchar nome_bem
        varchar modelo
        varchar numero_tombamento
    }

    HISTORICO_SUBMISSAO {
        bigint id PK
        bigint submissao_id FK
        bigint usuario_id FK "nullable"
        varchar status_anterior
        varchar status_novo
        text observacao
        timestamp registrado_em
    }

    USUARIO ||--o| PROPONENTE : "e um"
    USUARIO |o--o| AVALIADOR : "e um (opcional)"
    USUARIO ||--o{ PARECER_ETAPA1 : "emite (gestor)"
    USUARIO ||--o{ RECURSO_ETAPA1 : "delibera (gestor)"
    USUARIO ||--o{ HISTORICO_SUBMISSAO : "registra"

    PROPONENTE ||--o{ EMPREENDIMENTO : "possui"

    AREA_ATUACAO ||--o{ EMPREENDIMENTO : "classifica"
    AREA_ATUACAO ||--o{ AVALIADOR_AREA : "associa"
    AVALIADOR ||--o{ AVALIADOR_AREA : "atua em"
    AVALIADOR ||--o{ DISPONIBILIDADE_AVALIADOR : "possui"
    AVALIADOR ||--o{ AGENDAMENTO_PITCH : "e escalado para"
    AVALIADOR ||--o{ AVALIACAO_PITCH : "registra"

    EDITAL ||--o{ EDITAL_DOCUMENTO_EXIGIDO : "exige"
    EDITAL ||--o{ EDITAL_CONHECIMENTO_CHUNK : "indexa (RAG)"
    EDITAL ||--o{ SUBMISSAO : "recebe"

    EMPREENDIMENTO ||--o{ INTEGRANTE_EMPREENDIMENTO : "possui"
    EMPREENDIMENTO ||--o{ SUBMISSAO : "gera"

    SUBMISSAO ||--|| SUBMISSAO_QUESTIONARIO : "possui"
    SUBMISSAO ||--o{ SUBMISSAO_ARQUIVO : "anexa"
    EDITAL_DOCUMENTO_EXIGIDO ||--o{ SUBMISSAO_ARQUIVO : "e atendido por"
    SUBMISSAO ||--o| TRIAGEM_IA : "e triada por"
    SUBMISSAO ||--o{ PARECER_ETAPA1 : "recebe"
    SUBMISSAO ||--o{ RECURSO_ETAPA1 : "pode gerar"
    SUBMISSAO ||--o{ AGENDAMENTO_PITCH : "agenda"
    SUBMISSAO ||--o| TERMO_ADESAO_FORMALIZACAO : "formaliza"
    SUBMISSAO ||--o{ HISTORICO_SUBMISSAO : "audita"

    DISPONIBILIDADE_AVALIADOR ||--o| AGENDAMENTO_PITCH : "e reservada em"
    AGENDAMENTO_PITCH ||--o{ AVALIACAO_PITCH : "recebe notas da banca (1+ avaliadores)"

    TERMO_ADESAO_FORMALIZACAO ||--o{ EQUIPAMENTO_CEDIDO : "lista"
```