# ADR-003: Um schema do Postgres por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relações:**
  - Superseded by [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)
  - Relates to [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)

## Contexto e problema

O sistema guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. O advogado da empresa recomendou
que os dados de cada clínica ficassem isolados uns dos outros da forma mais forte que fosse viável, para que um erro de
programação não expusesse pacientes de uma clínica para outra.

## Opções consideradas

1. Um schema por clínica (`clinica_<slug>`) no mesmo banco, com as mesmas tabelas; a aplicação aponta para o schema
   certo em cada requisição.
2. Banco único com uma coluna de clínica em cada tabela, filtrando por ela nas consultas.

## Decisão

Opção 1. A opção 2 foi descartada pelo risco de vazamento entre clínicas: basta uma consulta sem o filtro para mostrar
dados de outra clínica, enquanto com schemas separados uma consulta esquecida não enxerga outra clínica.

Implementação: o middleware `DefinirSchemaTenant` trocava o `search_path` para o schema da clínica do usuário logado;
as migrations da clínica ficavam em `database/migrations/tenant` e rodavam schema por schema com `tenants:migrate`;
clínica nova era criada com `tenants:criar`.

## Consequências

### Positivas

- Isolamento físico entre clínicas: uma consulta sem filtro não alcançava outra clínica.

### Negativas

- Cada migration de tabela de clínica precisava rodar em todos os schemas. Com cerca de 60 clínicas em 2020 uma
  migration parecida levava uns 10 minutos; em 2022-04-12, com 380 schemas, o `tenants:migrate` levou cerca de 5h30 e
  as clínicas ainda não migradas ficaram com erro 500 durante o deploy (postmortem).
- O deploy passou a ter um estado misto, com parte das clínicas no schema novo e parte no antigo.
- A API do app precisou saber a clínica antes de autenticar: o app mandava o slug da clínica no login e no cabeçalho
  `X-Clinica`, e o middleware ajustava o `search_path` antes do Sanctum (#arquitetura, 2021-02-18).

Esses problemas levaram à reunião de 2022-05-20 e à substituição pela ADR-014. O schema por clínica foi removido em
`827b1b7` (2022-06-28).

## Evidências

- Commits: `3b304c1`, `7a4da6a`, `797ec44`, `47031f4`, `827b1b7` (remoção).
- Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php` e `app/Console/Commands/TenantsMigrate.php` (existiam até
  `827b1b7`), `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas"),
  `docs/postmortems/2022-04-12-deploy-travado.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3), `contexto/slack/arquitetura.md` (2019-05-14 e
  2021-02-18).
