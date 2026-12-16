# ADR-013: Criptografia de campo para CPF e notas clínicas, com hash do CPF para a busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Relações:**
  - Relates to [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto e problema

Depois do incidente de 2022-04-12, o time avaliava deixar de separar cada clínica no seu schema e guardar os dados de
todas juntos. Rafael e Helena consultaram a DPO externa, Paula Mendes. A resposta, por e-mail de 2022-05-03, diz que a
unificação não é proibida pela LGPD, mas tira a proteção que vinha "de graça" da separação.

## Opções consideradas

1. Contar com a criptografia em repouso que o banco gerenciado da AWS já tinha.
2. Criptografar na aplicação, campo a campo, o CPF e as notas clínicas, e guardar ao lado do CPF um hash com chave
   própria para a busca por CPF continuar funcionando.

## Decisão

Opção 2, respondida por Rafael em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer
unificação, com o hash para a busca por CPF do jeito que você descreveu." A DPO explicou por que a opção 1 não basta:
a criptografia de disco protege contra alguém levar o disco ou um backup, mas não contra acesso pela aplicação nem
contra uma consulta mal escrita que traga registros de outra clínica.

Na implementação: cast `encrypted` do Laravel em `cpf` (paciente) e `notas_clinicas` (agendamento), coluna `cpf_hash`
com HMAC-SHA256 e chave própria (`CPF_HASH_KEY`, separada do banco) e um comando para converter os dados existentes.

## Consequências

### Positivas

- Quem consulta a tabela diretamente vê o CPF e as notas embaralhados; só a aplicação, com a chave, lê.
- A busca por CPF continua funcionando pelo hash.
- Foi a condição para a unificação dos schemas (ADR-014): casts e `cpf_hash` em produção desde 2022-05-17.

### Negativas

- O CPF não pode mais ser pesquisado diretamente nem por parte do número; a busca só acha o CPF completo.
- Duas chaves para guardar fora do banco: a da aplicação e a do hash.

## Evidências

- Commits: `1be1d22`, `98ff77d`, `1896d92`, `0b019de`.
- Arquivos: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php`,
  `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção
  "Condição para a migração").
