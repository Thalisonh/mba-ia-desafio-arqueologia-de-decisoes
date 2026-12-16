# ADR-009: Laravel Sanctum com token opaco por dispositivo para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - Depends on [ADR-008](ADR-008-api-rest-versionada-na-url-dentro-do-monolito.md)

## Contexto e problema

A API do app do paciente (ADR-008) precisava de autenticação. Era preciso conseguir revogar o acesso quando o paciente
perde o celular ou quando a clínica bloqueia o paciente.

## Opções consideradas

1. JWT com `tymon/jwt-auth`, que Beatriz Nogueira usava no emprego anterior.
2. Laravel Sanctum, com token opaco guardado no banco.

## Decisão

Opção 2, com um token por dispositivo. Juliana Prado apontou que JWT stateless é difícil de revogar; as saídas
(blacklist no cache ou token curto com refresh) significariam, nas palavras de Rafael, "reinventar sessão em cima de
JWT". Com Sanctum, revogar é apagar a linha do token. Beatriz concordou, acrescentando que o Sanctum é oficial do
Laravel, uma dependência de terceiro a menos.

## Consequências

### Positivas

- Revogação simples, por apagar o token no banco.
- Sem dependência extra fora do ecossistema Laravel.

### Negativas

- Toda requisição autenticada consulta a tabela de tokens no banco.
- Com o schema por clínica (ADR-003), o paciente logava antes de a aplicação saber a clínica; o app passou a mandar o
  slug da clínica no login e no cabeçalho `X-Clinica` (#arquitetura, 2021-02-18). Depois do schema único (ADR-014), a
  clínica passou a ser identificada pelo dono do token (`9356b12`, 2022-07-12); o slug só vai no login.

## Evidências

- Commits: `4381c6b`, `e75f608`, `9356b12`.
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`,
  `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
