# HLD do Horalis (estado do HEAD)

Retrato do sistema como ele está no último commit da `main`. Fontes: o código, o `docker-compose.yml`, os arquivos de
`config/` e, para produção, o postmortem de 2022 e o Slack. O que vem só dessas fontes de produção está marcado como
tal, porque a infraestrutura de produção não está neste repositório. Decisões vigentes estão nos ADRs em
[docs/adrs/](adrs/README.md); os diagramas C4 estão em [docs/c4/](c4/).

## 1. Objetivo técnico

O Horalis é um SaaS de agendamento para clínicas. O sistema precisa:

- dar à equipe de cada clínica (admin, recepção e profissional) um painel web para agenda, pacientes, agendamentos,
  anexos e lista de espera;
- dar ao paciente, pelo app, uma API para ver horários livres, marcar, listar e cancelar agendamentos;
- mandar ao paciente um lembrete de cada atendimento com até 24 horas de antecedência;
- manter os dados de cada clínica isolados das outras e proteger CPF e notas clínicas, que são dados pessoais e de
  saúde (LGPD).

## 2. Arquitetura geral

Monólito Laravel 10 em PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-telas-blade.md)), com o painel em Blade e
a API do app no mesmo código ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-dentro-do-monolito.md)). O mesmo
código roda em três papéis: a aplicação web (PHP-FPM atrás do nginx), o worker da fila e o scheduler.

Os dados de todas as clínicas ficam num único schema do PostgreSQL, separados por `tenant_id`
([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md),
[ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)). O Redis guarda a fila, o cache e as sessões
([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md),
[ADR-012](adrs/ADR-012-sessoes-no-redis.md)). Os anexos ficam num bucket S3
([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)). Os lembretes saem por WhatsApp (Cloud API da Meta) e,
como fallback, por SMS (Twilio) ([ADR-015](adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)).

```
navegador (equipe) --> nginx --> app (PHP-FPM, Laravel) --> PostgreSQL
app do paciente ----/                     |  \--> Redis (sessão, cache, fila)
                                          \----> S3 (anexos)
scheduler (schedule:work) --> lembretes:enfileirar --> Redis (fila notificacoes)
worker (queue:work) --> EnviarLembreteAgendamento --> WhatsApp Cloud API / Twilio
```

## 3. Componentes

**Contêineres** (`docker-compose.yml`, ambiente de desenvolvimento):

| Contêiner | Imagem | Papel |
|---|---|---|
| `nginx` | `nginx:1.27.5-alpine` | Servidor web, porta 8080; serve `public/` e repassa PHP para o `app` por FastCGI; gzip ligado. |
| `app` | `horalis-app:dev` (`docker/Dockerfile`, PHP 8.2 FPM) | Painel e API. Na subida espera o banco, roda `migrate` e `db:seed` (`docker/entrypoint.sh`). |
| `worker` | `horalis-app:dev` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`. |
| `scheduler` | `horalis-app:dev` | `php artisan schedule:work`; roda `lembretes:enfileirar` a cada 10 minutos, sem sobreposição. |
| `postgres` | `postgres:16.15-alpine` | Banco `horalis` e banco de testes `horalis_test`. |
| `redis` | `redis:7.2.16-alpine` | Fila, cache e sessão. |
| `s3` | `adobe/s3mock:4.7.0` | S3 local com o bucket `horalis-anexos`, porta 9090. |

**Produção**, pelo último registro (postmortem de 2022-04-14 e Slack): AWS, com Postgres no RDS, Redis no ElastiCache,
bucket S3, duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, Sentry para erros e deploy por
pipeline ([ADR-010](adrs/ADR-010-migracao-da-vps-para-a-aws.md)).

**Módulos do código:**

| Módulo | Responsabilidade |
|---|---|
| `app/Http/Controllers/` | Painel (`AgendaController`, `AgendamentoController`, `PacienteController`, `AnexoController`, `ProfissionalController`, `ListaEsperaController`, `Auth/LoginController`) e API (`Api/V1/AuthController`, `HorarioController`, `AgendamentoController`). |
| `app/Http/Middleware/IdentificarTenant.php` | Define a clínica da requisição a partir do usuário autenticado (equipe ou paciente). |
| `app/Tenancy/` | `TenantContext` (clínica atual), `TenantScope` (filtro global por `tenant_id`) e `BelongsToTenant` (aplica o filtro e preenche o `tenant_id`). |
| `app/Agenda/Disponibilidade.php` | Calcula horários livres a partir de disponibilidades, bloqueios e agendamentos não cancelados. |
| `app/Anexos/ArmazenamentoAnexos.php` | Grava anexos no S3 e gera URL temporária de 10 minutos. |
| `app/Criptografia/HashCpf.php` | HMAC-SHA256 do CPF para a busca ([ADR-013](adrs/ADR-013-criptografia-de-campo-para-cpf-e-notas-clinicas.md)). |
| `app/Lembretes/` | `CanalLembrete` e suas implementações (`WhatsAppCloud`, `SmsTwilio`, `LogCanal`), `CanalComFallback` e `FabricaDeCanais` ([ADR-006](adrs/ADR-006-interface-canallembrete-para-os-canais.md)). |
| `app/Jobs/EnviarLembreteAgendamento.php` | Job da fila `notificacoes`: 3 tentativas, timeout de 30 s, backoff de 30, 120 e 300 s. |
| `app/Events/`, `app/Listeners/` | `AgendamentoStatusAlterado`, que registra a mudança no log e avisa a lista de espera quando um agendamento é cancelado. |
| `app/Console/Commands/` | `lembretes:enfileirar`, `relatorios:faltas` (taxa de faltas por profissional no mês) e o comando de criptografia dos dados existentes. |

## 4. Fluxo de requisição

**Painel.** O navegador chama o nginx, que repassa ao PHP-FPM. A rota passa pelos middlewares `auth` (sessão no Redis)
e `tenant` (`IdentificarTenant`), que carrega a clínica do usuário em `TenantContext`. Os models com `BelongsToTenant`
passam a filtrar por `tenant_id` automaticamente. O controller devolve uma view Blade. Exemplo, mudança de status:
`PATCH /agendamentos/{id}/status` busca o agendamento já filtrado pela clínica e chama `Agendamento::alterarStatus`,
que grava e dispara `AgendamentoStatusAlterado`; os listeners registram a mudança no log e, se for cancelamento,
avisam a lista de espera. O mesmo método é usado pela API ao cancelar ou reagendar.

**App do paciente.** `POST /api/v1/auth/token` recebe e-mail, senha e slug da clínica e devolve um token Sanctum por
dispositivo ([ADR-009](adrs/ADR-009-sanctum-com-token-opaco-por-dispositivo.md)). As demais rotas usam `auth:sanctum` e
`tenant`; a clínica vem do dono do token.

**Anexo.** Upload: `POST /agendamentos/{id}/anexos` grava em `tenants/<tenant>/agendamentos/<id>/<uuid>.<ext>` no S3.
Download: `GET /anexos/{id}` exige login, busca o anexo já filtrado pela clínica e redireciona para uma URL pré-assinada de 10 minutos.

**Lembrete.** A cada 10 minutos o scheduler roda `lembretes:enfileirar`, que percorre as clínicas, calcula o "agora"
no fuso de cada uma e despacha um job por agendamento agendado ou confirmado das próximas 24 horas ainda sem lembrete,
com uma trava no cache para não despachar duas vezes. O worker executa o job: monta a mensagem (com o link da
teleconsulta, se houver), tenta o WhatsApp para quem aceitou e tem telefone, cai para o SMS se não der, e grava
`lembrete_enviado_em`.

## 5. Modelo de dados

Um schema (`public`). Tabelas da clínica com `tenant_id` e índice nele.

| Tabela | Conteúdo principal |
|---|---|
| `tenants` | Clínica: nome, slug e fuso horário. |
| `users` | Equipe da clínica: `tenant_id`, nome, e-mail, senha e papel (`admin`, `recepcao`, `profissional`). |
| `profissionais`, `servicos` | Profissionais (especialidade, registro, ativo) e serviços (duração em minutos). |
| `disponibilidades`, `bloqueios` | Faixas de atendimento por dia da semana; dias bloqueados (com data de fim). |
| `pacientes` | Nome, CPF criptografado, `cpf_hash`, telefone, e-mail, nascimento, senha do app e `aceita_whatsapp`. |
| `agendamentos` | Paciente, profissional, serviço, início, fim, status (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), notas clínicas criptografadas, convênio, link de teleconsulta e `lembrete_enviado_em`. |
| `anexos` | Agendamento, caminho no S3, nome original, tipo e tamanho. |
| `lista_espera` | Paciente, profissional e serviço desejados, data desejada, observação e `avisado_em`. |
| `personal_access_tokens` | Tokens Sanctum dos pacientes, com expiração. |
| `failed_jobs` | Jobs que esgotaram as tentativas. |

## 6. Interfaces públicas

- **Painel web** (`routes/web.php`): `/login`, `/logout`, `/agenda`, `/agendamentos/novo`, `POST /agendamentos`,
  `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `/anexos/{id}`, `/pacientes`,
  `/pacientes/busca`, `/pacientes/{id}`, `POST /pacientes`, `/profissionais`, `/lista-espera`.
- **API do app** (`routes/api.php`, prefixo `/api/v1`): `POST /auth/token`, `GET /horarios`, `GET /agendamentos`,
  `POST /agendamentos`, `DELETE /agendamentos/{id}`. Regra de evolução: não quebrar a v1; mudança incompatível vira
  `/api/v2`.
- **Health check**: `GET /health` devolve `{"status":"ok"}`.
- **Comandos**: `php artisan lembretes:enfileirar` e `php artisan relatorios:faltas {clinica} --mes=AAAA-MM`.
- **Integrações de saída**: WhatsApp Cloud API (`graph.facebook.com`), Twilio, S3 e Sentry.

## 7. Escalabilidade

- A aplicação web não guarda estado em disco: sessão no Redis e anexos no S3. Por isso mais de uma instância pode
  atender atrás de um balanceador (duas em produção, pelo último registro).
- Uma migration roda uma vez para todas as clínicas, sem custo proporcional ao número de clínicas
  ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- O envio de lembretes é assíncrono; o comando agendado só seleciona e enfileira, e o worker pode ser escalado à parte.
- O scheduler roda num contêiner próprio, uma única vez, independente do número de instâncias web.
- A busca de pacientes é no Postgres (`ilike` por nome, igualdade por `cpf_hash`). Um teste com buscador externo em
  2023 foi revertido sem deixar nada no código; está entre os candidatos descartados do
  [índice de ADRs](adrs/README.md#candidatos-descartados).

## 8. Segurança

- **Isolamento entre clínicas:** escopo global por `tenant_id` nos models, middleware `tenant` em todas as rotas
  autenticadas e testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`).
- **Dados sensíveis:** CPF e notas clínicas com o cast `encrypted`; busca por CPF pelo `cpf_hash` com chave própria
  (`CPF_HASH_KEY`); CPF, hash e senha escondidos na serialização do paciente.
- **Autenticação:** sessão para a equipe, com papéis; token Sanctum opaco por dispositivo para o paciente, revogável.
- **Anexos:** bucket privado; download só por URL pré-assinada de 10 minutos, gerada depois de conferir login e
  clínica.
- **Segredos** em variáveis de ambiente (`.env`): chave da aplicação, chave do hash, credenciais de S3, Twilio, Meta e
  Sentry.

## 9. Observabilidade

- Erros no Sentry (`sentry/sentry-laravel` 4; DSN e taxa de traces por ambiente).
- Logs no `stderr` (`LOG_CHANNEL=stderr`), incluindo mudança de status de agendamento, aviso à lista de espera e falha
  de canal de lembrete.
- Jobs que esgotam as tentativas vão para `failed_jobs`.
- `GET /health` para o balanceador e verificação de vida; o contêiner `app` tem healthcheck próprio.

## 10. Riscos

- **Consulta fora do escopo global** (`DB::table`, SQL cru, `withoutGlobalScopes`) pode trazer dados de outra
  clínica; a mitigação é revisão e os testes de isolamento. O job de lembrete e o `lembretes:enfileirar` rodam sem
  clínica no `TenantContext` e dependem de filtros explícitos ou do próprio agendamento.
- **Redis como ponto único** de fila, cache e sessão: se ele cair, lembretes e login do painel param juntos.
- **Dependência de provedores de mensagem** (Meta e Twilio); instabilidade já repetiu e prendeu jobs em 2024.
- **Gestão de chaves:** perder `APP_KEY` ou `CPF_HASH_KEY` torna CPF e notas ilegíveis ou a busca por CPF inútil;
  trocar a chave do hash exige recalcular `cpf_hash`.
- **Contrato da v1** precisa ser mantido enquanto houver app antigo instalado.
- **Busca por nome** sem tolerância a erro de digitação, que era a reclamação das clínicas grandes em 2023.
- **Lacunas de registro:** motivos de algumas decisões não estão em nenhuma fonte (marcadas como Needs Input nos ADRs),
  e a infraestrutura de produção não está versionada neste repositório.
