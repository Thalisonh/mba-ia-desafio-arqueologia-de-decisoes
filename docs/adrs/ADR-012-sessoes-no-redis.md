# ADR-012: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - Depends on [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)
  - Depends on [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md)
  - Relates to [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

A sessão do painel era a padrão do Laravel, em arquivo (`storage/framework/sessions`). Com a segunda instância atrás do
balanceador (2021-08-09), usuários passaram a ser deslogados "do nada": a requisição trocava de instância e perdia a
sessão (#arquitetura, 2021-08-10).

## Opções consideradas

1. Sessão no Redis que já existia no ElastiCache (`SESSION_DRIVER=redis`, usando a conexão existente).

**Needs Input:** as fontes não registram outras alternativas avaliadas (por exemplo, sessão no banco ou afinidade de
sessão no balanceador).

## Decisão

Opção 1, no mesmo movimento dos anexos no S3 (ADR-011). Rafael: "a sessão vai pro Redis, que a gente já tem no
ElastiCache".

## Consequências

### Positivas

- Qualquer instância atende qualquer requisição do painel; as duas instâncias voltaram em 2021-08-18.
- Nenhum serviço novo: reaproveita o Redis da fila (ADR-005).

### Negativas

- Fila, cache e sessão passaram a usar o mesmo Redis (`QUEUE_CONNECTION`, `CACHE_DRIVER` e `SESSION_DRIVER` em `.env.example`).

## Evidências

- Commits: `4e96d46`.
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example` (`SESSION_DRIVER=redis`).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10, 2021-08-17 e 2021-08-18), `docs/ARQUITETURA.md` (seção
  "Autenticação", que descreve a sessão em arquivo de 2019).
