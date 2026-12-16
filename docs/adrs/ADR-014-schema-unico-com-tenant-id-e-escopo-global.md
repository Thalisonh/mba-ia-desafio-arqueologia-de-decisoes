# ADR-014: Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Relações:**
  - Supersedes [ADR-003](ADR-003-um-schema-por-clinica.md)
  - Depends on [ADR-013](ADR-013-criptografia-de-campo-para-cpf-e-notas-clinicas.md)

## Contexto e problema

Em 2022-04-12 o deploy da release 2.14 precisou de uma coluna nova em `agendamentos` em todos os schemas de clínica. O
`tenants:migrate` percorreu os 380 schemas em sequência e levou cerca de 5h30; as clínicas ainda não migradas tiveram
erro 500 no painel e no app, cerca de 1.900 lembretes saíram atrasados e cerca de 300 não saíram. O postmortem pediu
avaliar o modelo de multi-tenancy. Dois problemas tinham de ser resolvidos: o tempo de migration crescendo com o número
de clínicas (380, com previsão de passar de 600 até o fim de 2023) e o estado misto durante o deploy.

## Opções consideradas

1. Manter um schema por clínica, rodando as migrations em paralelo (protótipo de Juliana: perto de 50 minutos com 8
   processos).
2. Um banco por clínica.
3. Schema único com Row Level Security (RLS) do Postgres.
4. Schema único com coluna `tenant_id` e escopo global na aplicação.

## Decisão

Opção 4: todas as tabelas de clínica com `tenant_id`; uma trait nos models (`BelongsToTenant`) aplica um escopo global
que filtra por `tenant_id` e preenche o campo na criação; um middleware identifica a clínica do usuário logado (ou do
token, na API); os jobs carregam o `tenant_id` no payload; o `tenants:migrate` deixa de existir. A migration passa a
rodar uma vez só, e o deploy deixa de ter estado misto.

Opções descartadas, segundo a ata:

- Paralelizar só reduz o tempo: ele continua crescendo com as clínicas, o estado misto continua e o paralelismo é
  limitado pela carga do banco em horário de uso.
- Um banco por clínica piora a migração (380 bancos) e complica custo e conexões; o limite de conexões do RDS já
  preocupava.
- RLS conflita com o pool de conexões (risco de uma requisição herdar a variável de sessão da anterior e ver outra
  clínica) e ninguém do time dominava RLS. Rafael registrou que a ideia pode ser revisitada se o time ganhar
  experiência.

Condições: a unificação só começa depois da criptografia de campo da ADR-013 em produção, com os dados existentes
convertidos; testes de isolamento entre clínicas na suíte; revisão obrigatória de qualquer `withoutGlobalScopes` ou
`DB::table`.

## Consequências

### Positivas

- Migrations voltaram a ser o `php artisan migrate` normal, uma vez só, sem estado misto entre clínicas.
- A migração em produção foi feita numa janela de sábado, com contagens batendo em todas as tabelas
  (#arquitetura, 2022-06-27); o schema por clínica foi removido em `827b1b7`.
- Efeito colateral citado por Thiago: menos conexões e metadados, provavelmente permitindo uma instância de RDS menor.
  A ata registra que isso não foi motivo da escolha.

### Negativas

- A separação física entre clínicas deixou de existir; uma consulta que fuja do escopo global (SQL cru, `DB::table`,
  `withoutGlobalScopes`) pode trazer dados de outra clínica.
- A reescrita do `lembretes:enfileirar` na unificação passou a comparar horários em UTC, e os lembretes saíram 3 horas
  adiantados até a correção de 2022-11-08 (`81c9949`, #geral).

## Divergências entre fontes

Em 2023-10-17, no #geral, Helena Duarte afirma que "a unificação do banco foi pra economizar no RDS", e Thiago confirma
que a conta caiu. A ata de 2022-05-20 diz o contrário: a economia "não foi motivo da escolha", e Rafael pediu para não
vender a mudança como economia, "porque o motivo é o deploy". Adotei a ata: é o registro da reunião que tomou a
decisão, escrito no dia, enquanto a mensagem de 2023 é uma lembrança de quem não participou da reunião, um ano e meio
depois. A queda de custo é real, mas é consequência, não motivo.

## Evidências

- Commits: `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7`, `9356b12`, `81c9949`.
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`,
  `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`, `docs/postmortems/2022-04-12-deploy-travado.md`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`,
  `contexto/slack/arquitetura.md` (2022-04-12, 2022-06-27), `contexto/slack/geral.md` (2022-11-08 e 2023-10-17).
