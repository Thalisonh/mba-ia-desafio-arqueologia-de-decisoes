# ADR-001: Monólito Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Relações:**
  - Relates to [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)
  - Relates to [ADR-008](ADR-008-api-rest-versionada-na-url-dentro-do-monolito.md)

## Contexto e problema

O Horalis começou com um MVP para três clínicas parceiras (agenda por profissional, cadastro de pacientes,
marcação pela recepção e lembrete por e-mail), com prazo de três meses e produção prevista para o começo de
julho de 2019. O time técnico eram duas pessoas, Rafael Lima (CTO) e Juliana Prado. Era preciso escolher a stack e
a forma de construir o sistema.

## Opções consideradas

1. Monólito em PHP com Laravel e telas renderizadas no servidor em Blade, sem front-end separado.
2. Back-end em Node com uma SPA em React.

## Decisão

Opção 1. A ata do kickoff registra três motivos: o time domina PHP e Laravel e já entregou projetos assim; com três
meses de prazo não há espaço para aprender stack nova nem para manter dois projetos (API e front); as telas do MVP
são formulários e listagens, sem necessidade de interface muito dinâmica.

A opção 2 foi descartada porque ninguém do time tinha experiência real com a combinação e o prazo não comportava a
curva de aprendizado. Rafael registrou que poderia fazer sentido rever no futuro se houvesse app ou front mais rico.

## Consequências

### Positivas

- Um único projeto, um único deploy e nenhum build de JavaScript: o MVP entrou no ar para as três parceiras em
  2019-07-01 (#arquitetura).
- Quando o app do paciente chegou, a API foi colocada dentro do mesmo monólito (ver ADR-008), sem novo serviço.
- O monólito segue no HEAD: painel Blade em `resources/views/`, rotas em `routes/web.php` e `routes/api.php`.

### Negativas

- O painel não tem front-end rico: cada tela é uma view Blade e o visual vem de um CSS simples (`public/css/painel.css`).
- O framework precisou acompanhar quatro upgrades de versão maior (5.8 → 6 → 8 → 9 → 10) no mesmo código.

## Divergências entre fontes

Os commits `c5c258b` ("projeto inicial (laravel 5.8)") e `92b00f0` ("remove frontend do skeleton, vamos de blade
puro") têm data de 2019-04-01, um dia antes da reunião de kickoff. Adotei a data da ata (2019-04-02), porque é ela
que registra a decisão e os motivos; os commits mostram que Rafael começou o projeto antes da reunião (a própria ata
diz que o Postgres "já" estava configurado por ele).

## Evidências

- Commits: `c5c258b`, `92b00f0`, `40d1dc9` (upgrade para Laravel 10, ainda o mesmo monólito).
- Arquivos: `composer.json`, `resources/views/layouts/painel.blade.php`, `routes/web.php`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `contexto/slack/arquitetura.md` (2019-07-01).
