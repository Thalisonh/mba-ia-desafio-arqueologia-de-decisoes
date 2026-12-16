# ADR-007: SMS pelo Twilio como canal de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - Depends on [ADR-006](ADR-006-interface-canallembrete-para-os-canais.md)
  - Amended by [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)

## Contexto e problema

Em março de 2020 seis clínicas relataram que os pacientes não liam o e-mail de lembrete. A Odonto Vila Mariana mediu
faltas de 22% em fevereiro. As clínicas pediam SMS, e muitas pediam WhatsApp.

## Opções consideradas

1. Continuar só no e-mail, melhorando texto e horário (por exemplo, 24 horas e de novo 2 horas antes), proposta de
   Marcos Teixeira.
2. WhatsApp oficial.
3. SMS por um provedor externo (Twilio).

## Decisão

Opção 3. A opção 1 foi descartada porque o paciente não abre o e-mail, e não é questão de horário (Helena Duarte,
com Rafael concordando: "ficar só no e-mail não resolve as faltas"). A opção 2 foi adiada: Juliana registrou que o
WhatsApp oficial era "bem burocrático", e SMS dava para fazer rápido. O provedor escolhido foi o Twilio, por ter "API
simples e número brasileiro" (Rafael: "provedor externo, não vou inventar nada").

## Consequências

### Positivas

- SMS em produção nas três parceiras em 2020-03-16 e no restante na semana seguinte.

### Negativas

- Custo por mensagem (Helena perguntou o preço no mesmo dia; "uns centavos").
- Dependência de um provedor externo: em 2024-03-11 a instabilidade do Twilio prendeu e repetiu jobs (ADR-005).
- Em 2023 a ADR-016 fez do WhatsApp o canal principal; o SMS ficou como fallback, porque continuava com faltas mais
  altas (18% no piloto) e custo maior por mensagem.

## Evidências

- Commits: `8aad430`, `ecca671`, `13eb367`.
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16 e 2024-03-12), `contexto/slack/geral.md`
  (2023-09-12).
