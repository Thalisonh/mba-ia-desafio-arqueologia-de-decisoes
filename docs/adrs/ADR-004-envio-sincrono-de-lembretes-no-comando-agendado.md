# ADR-004: Envio síncrono de lembretes por e-mail dentro do comando agendado

- **Status:** Superseded
- **Data:** 2019-06-03
- **Relações:**
  - Superseded by [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

O lembrete por e-mail fazia parte do escopo do MVP. A ata do kickoff já previa "Lembretes: comando agendado no cron
(detalhes com a Juliana)". Faltava decidir como o envio aconteceria.

## Opções consideradas

1. O comando agendado seleciona os agendamentos das próximas 24 horas e envia cada e-mail na hora, dentro da própria
   execução, pelo SMTP do provedor da VPS.
2. **Needs Input:** as fontes não registram outra opção avaliada em 2019 (por exemplo, fila); a fila só aparece na
   discussão de 2020 (ADR-005).

## Decisão

Opção 1: comando `lembretes:enviar` agendado a cada 10 minutos, envio síncrono. Rafael registrou o motivo em
2019-06-03: "por enquanto síncrono mesmo, são 3 clínicas".

## Consequências

### Positivas

- Solução simples, sem serviço extra, entregue a tempo do MVP.

### Negativas

- O tempo de execução cresceu com o número de clínicas e com a lentidão do SMTP da VPS à tarde. Em 2020-02-10 uma
  execução levou 14 minutos; como o comando rodava a cada 10, a execução seguinte começava antes da anterior acabar e
  pacientes recebiam o lembrete duas ou três vezes (#arquitetura, 2020-02-11).

Substituída pela ADR-005; o comando `lembretes:enviar` foi removido em `d79772d` (2020-02-17).

## Divergências entre fontes

A mensagem do Slack que dá o lembrete como pronto é de 2019-06-03; o commit `2187466` é de 2019-06-04. Adotei a data da
mensagem, que registra a decisão do envio síncrono e o motivo; o commit é o registro da entrega.

## Evidências

- Commits: `2187466`, `d79772d` (remoção do envio síncrono).
- Arquivos: `app/Console/Commands/EnviarLembretes.php` e `app/Mail/LembreteConsulta.php` (existiam até 2020),
  `docs/ARQUITETURA.md` (seção "Lembretes").
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `contexto/slack/arquitetura.md` (2019-06-03 e
  2020-02-11).
