# ADR-008: API REST versionada na URL (`/api/v1`) dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - Relates to [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md)
  - Relates to [ADR-009](ADR-009-sanctum-com-token-opaco-por-dispositivo.md)

## Contexto e problema

Em 2021 o time fechou o escopo do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até
então tudo era Blade, sem API. App instalado de loja não pode ser forçado a atualizar, e há pacientes que ficam meses
com a versão antiga.

## Opções consideradas

1. REST com a versão na URL (`/api/v1/...`), morando no mesmo monólito, em `routes/api.php`.
2. REST com a versão em cabeçalho, levantada por Marcos Teixeira como "mais correta".

## Decisão

Opção 1. Motivos de Beatriz Nogueira, aceitos por Rafael ("vai de URL. simples"): a versão na URL é mais fácil de ver
no log e de rotear, e no app é só a base URL. A regra combinada é não quebrar contrato: se mudar muito, vira `/api/v2`
e a v1 continua viva até os pacientes atualizarem.

## Consequências

### Positivas

- `/api/v1` em produção em 2021-03-24. O app 3.0 continuou usando a v1, sem precisar de v2 (#arquitetura,
  2023-08-01), e o upgrade para Laravel 10 não mudou nada para fora.
- A API reaproveita models, regras e tenancy do monólito.

### Negativas

- Compromisso de manter contratos antigos enquanto houver app desatualizado.
- O painel e a API dividem o mesmo processo e o mesmo deploy: um deploy com problema derruba os dois, como em
  2022-04-12 (postmortem).

## Divergências entre fontes

O `docs/ARQUITETURA.md` de 2019 previa, em "Próximos passos", um app em React Native "consumindo uma API GraphQL". A
API construída é REST. Adotei o Slack de 2021 e o código: o documento de 2019 é uma intenção que não foi seguida, e a
discussão de 2021 registra a escolha feita e o código a confirma.

## Evidências

- Commits: `4381c6b`, `e75f608`, `c1f87bc`, `5d1b376`, `b267361`, `4f09b9c`.
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`,
  `app/Http/Resources/AgendamentoResource.php`, `docs/ARQUITETURA.md` (seção "Próximos passos").
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24, 2023-07-05 e 2023-08-01).
