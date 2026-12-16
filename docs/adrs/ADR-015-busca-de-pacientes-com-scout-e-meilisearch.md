# ADR-015: Busca de pacientes com Laravel Scout e Meilisearch

- **Status:** Rejected
- **Data:** 2023-06-06
- **Relações:** nenhuma

## Contexto e problema

As clínicas grandes reclamavam da busca de pacientes por nome: se a recepção digitava o nome com erro ou sem acento,
não achava. Marcos Teixeira e Thiago Fonseca propuseram testar a busca com Laravel Scout e Meilisearch, um buscador
que tolera erros de digitação. Rafael aceitou como teste de duas semanas.

## Opções consideradas

1. Adotar Scout com Meilisearch em um contêiner próprio.
2. Manter a busca no banco e, se precisar, melhorar o filtro por nome.

## Decisão

Opção 1 rejeitada depois do teste, em 2023-06-06. Motivos registrados por Marcos e Thiago: é mais um serviço para
manter (índice, reindexação quando falha, backup, alerta) e, para o volume atual, a diferença foi pequena; a maior
clínica tem uns 30 mil pacientes e a busca no banco dá conta. Durante o teste o Meilisearch reiniciou de madrugada e o
índice da Serra Azul ficou desatualizado (#geral, 2023-05-24). As três mudanças foram revertidas na `main`.

## Consequências

### Positivas

- Nenhum serviço extra em produção; a busca continua no Postgres.

### Negativas

- A busca por nome continua sem tolerância a erro de digitação ou falta de acento, que era a reclamação original.

## Evidências

- Commits: `a08461f`, `0494bd3`, `8629f57`, `a9de541`, `307e564`, `c99efbb`.
- Arquivos: `config/scout.php` (existiu de `a08461f` a `c99efbb`), `app/Http/Controllers/PacienteController.php`.
- Rastros: `contexto/slack/geral.md` (2023-05-09 a 2023-06-07).
