# Registro de decisões de arquitetura do Horalis

Decisões reconstruídas a partir do código, do histórico do Git (2019-04 a 2025-11), do `docs/ARQUITETURA.md` de 2019,
do postmortem de 2022 e do material em `contexto/`. Cada ADR cita os commits, os arquivos e os rastros em que se
apoia. Onde as fontes não dizem o motivo, as alternativas ou a data, o ADR marca **Needs Input** e diz o que falta.

Formato: MADR, com status em inglês (Proposed, Accepted, Rejected, Deprecated, Superseded) e data da decisão em
AAAA-MM-DD. A numeração segue a ordem cronológica das decisões.

## Lista

| Nº | Título | Status | Data | Arquivo |
|---|---|---|---|---|
| 001 | Monólito Laravel com telas renderizadas no servidor em Blade | Accepted | 2019-04-02 | [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md) |
| 002 | PostgreSQL como banco de dados | Accepted | 2019-04-02 | [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) |
| 003 | Um schema do Postgres por clínica | Superseded | 2019-04-02 | [ADR-003](ADR-003-um-schema-por-clinica.md) |
| 004 | Envio síncrono de lembretes por e-mail dentro do comando agendado | Superseded | 2019-06-03 | [ADR-004](ADR-004-envio-sincrono-de-lembretes-no-comando-agendado.md) |
| 005 | Fila no Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md) |
| 006 | Interface `CanalLembrete` para os canais de lembrete | Accepted | 2020-03-10 | [ADR-006](ADR-006-interface-canallembrete-para-os-canais.md) |
| 007 | SMS pelo Twilio como canal de lembrete | Accepted | 2020-03-10 | [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md) |
| 008 | API REST versionada na URL (`/api/v1`) dentro do monólito | Accepted | 2021-02-17 | [ADR-008](ADR-008-api-rest-versionada-na-url-dentro-do-monolito.md) |
| 009 | Laravel Sanctum com token opaco por dispositivo para o app do paciente | Accepted | 2021-02-17 | [ADR-009](ADR-009-sanctum-com-token-opaco-por-dispositivo.md) |
| 010 | Migração da VPS para a AWS (RDS e ElastiCache) | Accepted | 2021-06-04 | [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md) |
| 011 | Anexos no S3, com download por URL pré-assinada | Accepted | 2021-08-10 | [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) |
| 012 | Sessões do painel no Redis | Accepted | 2021-08-10 | [ADR-012](ADR-012-sessoes-no-redis.md) |
| 013 | Criptografia de campo para CPF e notas clínicas, com hash do CPF para a busca | Accepted | 2022-05-04 | [ADR-013](ADR-013-criptografia-de-campo-para-cpf-e-notas-clinicas.md) |
| 014 | Schema único com `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 | [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) |
| 015 | WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS | Accepted | 2023-09-12 | [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) |

ADRs com **Needs Input**: 002 (motivo e alternativas), 004 (alternativas), 006 (motivo da remoção do canal de
e-mail), 010 (motivo, alternativas e data), 011 e 012 (outras alternativas).

## Relações

```mermaid
flowchart LR
    A001["ADR-001 Monólito Laravel + Blade"]
    A002["ADR-002 PostgreSQL"]
    A003["ADR-003 Schema por clínica<br/>(Superseded)"]
    A004["ADR-004 Lembretes síncronos<br/>(Superseded)"]
    A005["ADR-005 Fila Redis + worker"]
    A006["ADR-006 Interface CanalLembrete"]
    A007["ADR-007 SMS Twilio"]
    A008["ADR-008 API REST /api/v1"]
    A009["ADR-009 Sanctum"]
    A010["ADR-010 Migração para AWS"]
    A011["ADR-011 Anexos no S3"]
    A012["ADR-012 Sessões no Redis"]
    A013["ADR-013 Criptografia de campo"]
    A014["ADR-014 Schema único + tenant_id"]
    A015["ADR-015 WhatsApp + fallback SMS"]

    A014 -- supersedes --> A003
    A005 -- supersedes --> A004
    A015 -- amends --> A007
    A014 -- depends on --> A013
    A007 -- depends on --> A006
    A015 -- depends on --> A006
    A009 -- depends on --> A008
    A011 -- depends on --> A010
    A012 -- depends on --> A010
    A012 -- depends on --> A005
    A001 -. relates to .- A002
    A001 -. relates to .- A008
    A002 -. relates to .- A003
    A005 -. relates to .- A006
    A011 -. relates to .- A012

    classDef superseded fill:#eee,stroke:#999,color:#666
    class A003,A004 superseded
```

Setas cheias: `supersedes`, `amends` e `depends on`, no sentido em que estão escritas no ADR de origem. Linhas
pontilhadas: `relates to` entre ADRs que se citam sem que uma dependa da outra. Quando uma ADR depende de outra, a
dependida registra `relates to` de volta nos metadados, e o grafo mostra só a seta `depends on`.

## Candidatos descartados

Casos que apareceram na investigação e não viraram ADR, pela regra dos 3 Es. Neste registro: **estrutural** é o que
muda a forma do sistema (componentes, dados, integrações, implantação); **evidente** é o que tem rastro de que foi uma
escolha entre caminhos; **estável** é o que vale por muito tempo, e não um ajuste que muda a qualquer momento.

| Candidato | Evidência | Por que não é ADR |
|---|---|---|
| Microsserviço da agenda e app consumindo API GraphQL | `docs/ARQUITETURA.md` (seção "Próximos passos"), escrito em 2019 por Rafael | Não é evidente: são intenções de 2019 que nunca foram decididas nem implementadas. O HEAD mostra o contrário: a disponibilidade da agenda virou um serviço dentro do monólito (`e3b2252`) e a API é REST (ADR-008). |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`, `pint.json`, #geral (2023-01-10) | Não é estrutural: é a ferramenta de formatação do código, sem efeito na forma do sistema. |
| Upgrades de Laravel, PHP, Postgres e Redis | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`, `ea99585`, `3962b4f`, `c83bd4a` | Não é evidente como decisão: é manutenção de versão dentro das escolhas das ADR-001 e ADR-002, sem alternativa em jogo. |
| Timeout, tentativas e backoff do job de lembrete | `83763e2`, #arquitetura (2024-03-12) | Não é estável nem estrutural: são parâmetros de operação, ajustados conforme o provedor se comporta. O registro fica como consequência na ADR-005. |
| Regras de deploy: nada na sexta à tarde, janela depois das 20h, congelamento de fim de ano | #arquitetura (2020-02-14, 2020-11-27, 2022-12-15), #geral (2024-12-13), postmortem de 2022 | Não é estrutural: é processo do time, não arquitetura do software. |
| Correção dos lembretes 3 horas adiantados | `81c9949`, #geral (2022-11-08) | Não é evidente como decisão: é a correção de um bug, sem escolha entre caminhos. Fica como consequência na ADR-014. |
| Evento de mudança de status do agendamento e listener que escreve no log | `8aad4ed`, `9c5c3ab`, `app/Listeners/RegistrarMudancaDeStatus.php` | Não é evidente: nenhuma fonte registra uma escolha ou um motivo; é um padrão do framework usado num ponto do código. |
| Teste de busca de pacientes com Laravel Scout e Meilisearch, maio e junho de 2023 | `a08461f`, `0494bd3`, `8629f57` (2023-05-16 a 2023-05-18), os reverts `a9de541`, `307e564`, `c99efbb` (2023-06-06), #geral (2023-05-09 a 2023-06-07) | É evidente, porque houve uma escolha discutida entre manter a busca no banco e usar um buscador, mas não é estrutural nem estável: foi uma prova de conceito de duas semanas, combinada desde o início como temporária, e os três reverts tiraram o pacote, o `config/scout.php` e o contêiner do compose. Nada dela ficou no código de hoje, e a busca continua no Postgres (HLD, seção 7). |
