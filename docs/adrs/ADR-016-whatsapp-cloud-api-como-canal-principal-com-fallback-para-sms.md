# ADR-016: WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relações:**
  - Amends [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md)
  - Depends on [ADR-006](ADR-006-interface-canallembrete-para-os-canais.md)

## Contexto e problema

As clínicas pediam WhatsApp desde 2020 (ADR-007). Um piloto em 40 clínicas, em julho e agosto de 2023, reduziu as
faltas de 18% para 11%.

## Opções consideradas

1. Continuar só no SMS.
2. WhatsApp por um BSP (provedor intermediário de WhatsApp Business).
3. WhatsApp direto pela Cloud API da Meta.

## Decisão

Opção 3, como canal principal em todas as clínicas a partir de 2023-09-12, com o SMS como fallback. O WhatsApp só vai
para paciente com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS. Entrou como mais uma
implementação de `CanalLembrete`, com uma cadeia que tenta o WhatsApp e cai para o SMS.

Opções descartadas:

- Só SMS: é o 18% de faltas do piloto, caro por mensagem e muito menos lido que o WhatsApp (Rafael).
- BSP: os dois avaliados cobram por mensagem em cima do que a Meta já cobra, e seriam mais um intermediário guardando
  dado de paciente (Juliana). A Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada
  HTTP por lembrete (Rafael).

## Consequências

### Positivas

- Faltas de 18% para 11% nas clínicas do piloto.
- Quase não foi preciso mexer no job de lembrete (ADR-006).

### Negativas

- Depende do aceite do paciente e de template aprovado na Meta.
- Dois provedores externos na cadeia de envio (Meta e Twilio).

## Evidências

- Commits: `174d1ba`, `e1dc55f`, `16d93d2`, `0e38e8f`.
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`,
  `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`,
  `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12), `contexto/slack/arquitetura.md` (2020-03-10).
