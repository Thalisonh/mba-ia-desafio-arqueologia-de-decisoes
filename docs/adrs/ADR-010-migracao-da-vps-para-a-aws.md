# ADR-010: Migração da VPS para a AWS (RDS e ElastiCache)

- **Status:** Accepted
- **Data:** 2021-06-04
- **Relações:**
  - Relates to [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)
  - Relates to [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto e problema

Desde 2019 a produção rodava numa única VPS contratada pelo Rafael, com nginx, PHP-FPM, Postgres e cron no mesmo
servidor e deploy por `scripts/deploy.sh` (`docs/ARQUITETURA.md`). Em 2020 o disco da VPS chegou a 85% por causa de
dumps de backup (#arquitetura, 2020-05-06).

**Needs Input:** as fontes não registram o problema que motivou a migração. Falta o relato de quem decidiu (Rafael
Lima) sobre o motivo.

## Opções consideradas

**Needs Input:** as fontes não registram as alternativas avaliadas (outro provedor, VPS maior, outro serviço da AWS).

## Decisão

Produção na AWS, com Postgres no RDS, Redis no ElastiCache, a aplicação e o worker. Rafael registrou em 2021-06-07
que a migração "terminou na sexta" e que a VPS seria desligada no dia 30.

**Needs Input:** a data da decisão não está registrada. Adotei 2021-06-04, a sexta-feira em que, pelo Slack, a migração
terminou, porque é o primeiro rastro que confirma a decisão. O commit `69b2887` (2021-05-11) ajusta a aplicação para
rodar atrás de balanceador, mas nenhuma fonte liga esse commit à migração.

## Consequências

### Positivas

- Duas instâncias da aplicação atrás de balanceador passaram a ser possíveis (a segunda subiu em 2021-08-09), depois
  de anexos e sessões saírem do disco local (ADR-011 e ADR-012).
- Banco e Redis gerenciados; o postmortem de 2022 descreve RDS e ElastiCache em produção.

### Negativas

- O `scripts/deploy.sh` da VPS foi removido (`cad4e26`); o deploy passou a ser feito por uma pipeline, que não está
  neste repositório.
- O limite de conexões do RDS passou a ser uma preocupação citada em 2022 (ata de 2022-05-20).

## Evidências

- Commits: `69b2887`, `cad4e26`.
- Arquivos: `scripts/deploy.sh` (existiu até `cad4e26`), `app/Http/Middleware/TrustProxies.php`,
  `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura").
- Rastros: `contexto/slack/arquitetura.md` (2020-05-06, 2021-06-07, 2021-08-10), `contexto/atas/2022-05-20-reuniao-tenancy.md`.
