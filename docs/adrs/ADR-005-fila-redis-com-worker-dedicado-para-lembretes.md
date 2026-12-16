# ADR-005: Fila no Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Relações:**
  - Supersedes [ADR-004](ADR-004-envio-sincrono-de-lembretes-no-comando-agendado.md)
  - Relates to [ADR-006](ADR-006-interface-canallembrete-para-os-canais.md)
  - Relates to [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto e problema

O envio síncrono da ADR-004 passou a levar mais que o intervalo do agendamento (14 minutos numa execução que roda a
cada 10) e lembretes saíam duplicados. O paliativo `withoutOverlapping` resolveria a duplicação, mas não o tempo: a
execução seguinte só pularia e os lembretes atrasariam.

## Opções consideradas

1. Fila com driver `database` (tabela `jobs` no Postgres).
2. Fila no Redis, com um worker em contêiner separado.
3. Fila no Amazon SQS.

## Decisão

Opção 2. O comando passa a ser `lembretes:enfileirar`: só seleciona o que tem que sair e despacha um job
`EnviarLembreteAgendamento` por lembrete, na fila `notificacoes`, separada da `default`. O `withoutOverlapping` entra
junto no agendamento, e um lock no cache por agendamento evita despachar o mesmo lembrete duas vezes.

Motivos das opções descartadas, segundo Rafael:

- `database`: o worker faria polling e lock na tabela `jobs` o tempo todo, pesando no Postgres, que já ficava apertado
  na VPS à tarde; além disso havia a dúvida de em qual schema a tabela ficaria (ADR-003).
- SQS: a empresa não estava na AWS e não valia abrir conta só para ter fila ("se um dia a gente for pra lá a gente
  revê").

## Consequências

### Positivas

- O `lembretes:enfileirar` passou a rodar em 3 segundos e não houve mais reclamação de duplicados
  (#arquitetura, 2020-02-17 e 2020-02-18).
- Os jobs ficam no Redis e podem ser reprocessados: no incidente de 2022-04-12 os lembretes falhos foram reenviados
  com `queue:retry` (postmortem).
- A fila é a base dos canais de lembrete (ADR-006, ADR-007, ADR-016).

### Negativas

- Mais dois serviços para operar: Redis e o worker.
- Os parâmetros de tempo do job e do worker precisaram de ajuste: em 2024-03-11, com o Twilio instável, o worker
  (timeout padrão de 60 s) matava jobs com timeout de 120 s e alguns SMS saíram repetidos; o ajuste foi feito em
  `83763e2`.

## Evidências

- Commits: `e4cf1d5`, `2fb26b9`, `d79772d`, `6252025`, `8142e75`, `83763e2`.
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`,
  `app/Console/Kernel.php`, `docker-compose.yml` (serviços `redis` e `worker`).
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18 e 2024-03-12),
  `docs/postmortems/2022-04-12-deploy-travado.md`.
