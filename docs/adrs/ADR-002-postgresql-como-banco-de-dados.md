# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Relações:**
  - Relates to [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md)
  - Relates to [ADR-003](ADR-003-um-schema-por-clinica.md)

## Contexto e problema

O MVP precisava de um banco relacional para agenda, pacientes e agendamentos das clínicas.

## Opções consideradas

**Needs Input:** as fontes não registram outra opção avaliada. A ata do kickoff só diz "Banco: Postgres (o Rafael
já deixou configurado)", e o primeiro commit já traz `DB_CONNECTION=pgsql` no `.env.example`.

## Decisão

PostgreSQL. **Needs Input:** o motivo da escolha não está em nenhuma fonte (ata, Slack, e-mail, documento de
arquitetura ou mensagens de commit). Falta o relato de quem escolheu (Rafael Lima, que saiu em 2024-06-28) sobre por
que Postgres e não outro banco.

## Consequências

### Positivas

- O isolamento por clínica da ADR-003 foi feito com schemas e `search_path` do Postgres (`DefinirSchemaTenant`).
- O banco continuou o mesmo em todas as mudanças de infraestrutura: VPS, RDS na AWS (ADR-010) e Postgres 16 no
  compose de desenvolvimento.

### Negativas

- Não há registro de negativas atribuídas à escolha do banco nas fontes.

## Evidências

- Commits: `c5c258b` (`.env.example` com `DB_CONNECTION=pgsql`), `c83bd4a` (Postgres 16 no compose).
- Arquivos: `.env.example`, `config/database.php`, `docker-compose.yml`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Outros pontos de stack").
