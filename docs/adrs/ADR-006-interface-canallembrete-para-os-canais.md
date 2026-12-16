# ADR-006: Interface `CanalLembrete` para os canais de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - Relates to [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)
  - Relates to [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md)
  - Relates to [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)

## Contexto e problema

As clínicas pediam um canal além do e-mail para reduzir faltas (ADR-007), e a CEO pediu que o sistema ficasse
preparado para WhatsApp no futuro ("um dia vai ter WhatsApp, deixa preparado"). Era preciso decidir como o job de
lembrete chamaria cada canal.

## Opções consideradas

1. O job chama o provedor de SMS diretamente.
2. Uma interface de canal (`CanalLembrete`, com `enviar($paciente, $mensagem)`), com o e-mail e o SMS como
   implementações; o job depende só da interface.

## Decisão

Opção 2, nas palavras de Rafael: "o job não chama o Twilio direto. cria uma interface `CanalLembrete` [...] e o e-mail
vira só uma implementação dela. o SMS é outra implementação. quando vier whatsapp é só mais uma". Na época, um único
canal valia para todas as clínicas, escolhido no `.env`.

## Consequências

### Positivas

- Em 2023 o WhatsApp entrou como mais uma implementação, com uma cadeia de fallback, "quase sem mexer no job"
  (ADR-016). Juliana registrou: "a interface de 2020 se pagou".
- Em desenvolvimento os canais podem ser trocados por um canal que só escreve no log (`LogCanal`, `8e6ba6a`).

### Negativas

- O canal não pode ser escolhido por clínica: a escolha é global, por configuração.
- O canal de e-mail, a primeira implementação, foi removido em `5b4aca3` (2023-12-05). **Needs Input:** o motivo da
  remoção não está em nenhuma fonte; falta o relato de quem removeu (Juliana Prado, que saiu em 2023-12-19) ou de quem
  aprovou.

## Evidências

- Commits: `850b301`, `8e6ba6a`, `16d93d2`, `5b4aca3`.
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php` (existiu até `5b4aca3`),
  `app/Jobs/EnviarLembreteAgendamento.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10), `contexto/slack/geral.md` (2023-09-12).
