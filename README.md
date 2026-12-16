# Arqueologia de Decisões da Horalis

Este fork reconstrói as decisões de arquitetura da Horalis, de 2019 a 2025, e descreve a arquitetura como ela está hoje.
Tudo foi tirado de três fontes: o código no HEAD, o histórico do git e os rastros (`contexto/`, `docs/ARQUITETURA.md` e
`docs/postmortems/`). Onde as fontes não respondem, a ADR diz isso com um marcador **Needs Input** em vez de preencher a
lacuna.

O enunciado original do desafio está no repositório base:
https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes

## Mapa da entrega e ordem de leitura

1. [`docs/adrs/README.md`](docs/adrs/README.md): o índice. Comece por aqui. Tem a lista das 16 ADRs em ordem, o grafo
   de relações em Mermaid, o resumo dos pontos em Needs Input e os 7 candidatos que avaliei e concluí que não pediam ADR.
2. [`docs/adrs/`](docs/adrs/): as ADRs, no formato MADR, uma decisão por arquivo. Leia na ordem numérica, que é a ordem
   cronológica das decisões. Cada uma termina com a seção Evidências, com os commits, arquivos e rastros que a sustentam.
3. [`docs/HLD.md`](docs/HLD.md): a arquitetura de hoje, com componentes, fluxos, modelo de dados, interfaces,
   escalabilidade, segurança, observabilidade e riscos. Linka as ADRs vigentes.
4. [`docs/c4/`](docs/c4/): os diagramas C4 do sistema de hoje, em C4-PlantUML.
   - [`horalis-c1.puml`](docs/c4/horalis-c1.puml): contexto (pessoas e sistemas externos).
   - [`horalis-c2.puml`](docs/c4/horalis-c2.puml): contêineres, com a tecnologia em cada relação.
   - [`horalis-c3.puml`](docs/c4/horalis-c3.puml): componentes da aplicação web Laravel.

Para compilar os diagramas, a partir da raiz do repositório:

```
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

Nada fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e deste README foi alterado, e o histórico do repositório base está
intacto.

## Ferramentas de IA e o papel de cada uma

- **Claude Code** foi a ferramenta principal. Fez a leitura do histórico e do código, cruzou commits com rastros e
  escreveu os rascunhos das ADRs, do HLD e dos diagramas.
- **Plugin `adrs-management`** do curso (https://github.com/devfullcycle/claude-mkt-place). Usei os agentes
  `adr-analyzer` e `adr-generator` como referência de estrutura e de critério. Não usei a saída do gerador como veio,
  pelos motivos do primeiro erro descrito abaixo.
- **Um script de conferência**, escrito durante o trabalho e rodado fora do repositório, para não alterar nada fora das
  pastas permitidas. Ele lê cada ADR, o índice e o HLD e confere:
  - se cada hash citado existe no histórico (`git cat-file -e`);
  - se cada caminho citado entre crases existe no HEAD ou em algum commit;
  - se os nomes seguem `ADR-NNN-titulo-em-kebab-case.md`, com numeração sem buracos e datas em ordem crescente;
  - se os status são do conjunto do curso;
  - se cada supersedes e amends tem o par recíproco na outra ADR, com link.

  Nenhum texto foi aceito antes de o script devolver zero problemas.

O meu papel foi conduzir: decidir a ordem da investigação, escrever os prompts, exigir evidência para cada afirmação e
conferir as afirmações contra as fontes antes de aceitá-las.

## Ordem da investigação

1. `contexto/LEIA-ME.md`, para saber o que a tech lead exportou e o que se perdeu.
2. As duas atas (`contexto/atas/`), porque registram decisões com data e participantes. A de 2019-04-02 sustenta as
   ADRs 001, 002 e 003; a de 2022-05-20 sustenta a ADR-014.
3. `docs/ARQUITETURA.md`, o documento de 2019. Li como intenção da época, não como retrato do presente. Ele planejava
   GraphQL e microsserviços, e o histórico mostra outra coisa (ADR-008 e candidatos descartados).
4. O histórico completo do git, primeiro em ordem cronológica e depois filtrado por caminho: `composer.json`,
   `docker-compose.yml`, `config/`, `database/migrations/`, `app/Jobs/`, `app/Console/` e `routes/`. Foi aqui que
   apareceram as decisões que nenhuma ata cobre, como a fila de lembretes (ADR-005) e as sessões no Redis (ADR-012),
   cujo porquê só aparece depois, no Slack.
5. O postmortem de 2022 (`docs/postmortems/`) e o e-mail do DPO (`contexto/emails/`), que explicam as ADRs 013 e 014.
6. Os dois canais do Slack (`contexto/slack/`), por último, porque são os rastros menos confiáveis: mensagens soltas,
   escritas anos depois em alguns casos. Usei para preencher o porquê quando concordavam com commits ou atas, e registrei
   como divergência quando não concordavam.
7. O código no HEAD, para o HLD e os diagramas C4: `docker-compose.yml`, rotas, middlewares, models, providers, jobs e
   comandos agendados.

## Prompts

Os prompts abaixo resumem as instruções dadas à IA em cada etapa.

Para levantar as decisões candidatas a partir do histórico:

```
Leia o histórico completo deste repositório (git log --stat, do primeiro ao último commit) e o
contexto/LEIA-ME.md. Liste as mudanças que parecem decisões de arquitetura: troca de tecnologia,
de modelo de dados, de forma de implantação, de integração externa ou de estilo de API.
Para cada uma, dê: o hash e a data do primeiro commit que a materializa, os arquivos tocados,
e qualquer rastro em contexto/, docs/ARQUITETURA.md ou docs/postmortems/ que fale dela, citando
o arquivo e o trecho. Não explique o porquê de nenhuma mudança se nenhum rastro disser.
Nesse caso, escreva "sem rastro". Não invente hashes nem caminhos: se não encontrar, diga.
```

Para escrever cada ADR depois que a decisão estava confirmada:

```
Escreva a ADR desta decisão no formato MADR, em português, mas com o status em inglês
(Proposed, Accepted, Rejected, Deprecated ou Superseded) e a data no formato AAAA-MM-DD.
A data é a da decisão (ata, mensagem ou primeiro commit que a materializa), nunca a de hoje.
Seções: Contexto e problema, Opções consideradas, Decisão, Consequências, Evidências.
Cada frase de contexto, motivo ou alternativa precisa vir de uma fonte que você cite em
Evidências (hash, caminho ou arquivo de contexto/). O que nenhuma fonte responde vira um
marcador "Needs Input:" com a pergunta específica. Não escreva opinião nem recomendação.
Se duas fontes discordam, registre as duas numa seção "Divergências entre fontes" e diga
qual foi adotada e por quê.
```

Para o HLD e os diagramas:

```
Descreva a arquitetura da Horalis como ela está no HEAD, lendo docker-compose.yml, routes/,
app/ e config/. Não use as ADRs nem docs/ARQUITETURA.md como fonte do estado atual: só o código.
Para cada componente e cada fluxo, cite o arquivo e a classe ou método de onde tirou a
informação. Liste separadamente o que existiu no passado e não existe mais, para que eu
confira que nada disso aparece como atual.
```

## Erros da IA e como foram corrigidos

### 1. O gerador de ADRs do curso contraria o enunciado em três pontos

Antes de usar o agente `adr-generator` do plugin do curso, li as regras dele e encontrei três conflitos com o enunciado:

- Com idioma diferente de inglês, ele traduz o status e o marcador Needs Input: "Translate: Section headings,
  [NEEDS INPUT] markers, Status values, Date format" (arquivo plugins/adrs-management/agents/adr-generator.md do repositório claude-mkt-place, linha 35).
- Ele troca a data para `DD-MM-AAAA` fora do inglês (linha 111) e, sem data clara, chega a usar "Date Identified minus
  1-2 years" (linha 220).
- O cabeçalho só aceita Status, Date e Related ADRs, com exatamente 7 seções e nenhuma seção extra (linha 340). Não sobra
  lugar para citar commits e arquivos.

Por isso não usei a saída do gerador como veio. As ADRs ficaram com o status em inglês, a data em `AAAA-MM-DD` tirada
da ata ou do commit da decisão, e uma seção Evidências em todas. O script de conferência reprova qualquer status fora do
conjunto do curso.

### 2. Um commit sem relação citado como evidência da migração para a AWS

No primeiro rascunho da [ADR-010](docs/adrs/ADR-010-migracao-da-vps-para-a-aws.md), a IA listou `d93c79b` como evidência
da saída da VPS. O hash existe, então o script de conferência não o pegou, mas o commit é outra coisa:

```
$ git show -s --format='%h %ad %an %s' --date=short d93c79b
d93c79b 2021-06-15 Thiago Fonseca feat(infra): scheduler em contêiner próprio
```

Tirei o hash da ADR. A evidência que ficou é a que fala da VPS, como `cad4e26` ("chore: remove script de deploy da
vps", 2021-06-08). Como nenhum rastro diz o motivo da migração nem as alternativas, a ADR ficou com Needs Input nesses
dois pontos. Depois desse caso, passei a abrir cada commit citado, e não só a conferir se o hash existe.

### 3. O fluxo de requisição do HLD disparava o evento no lugar errado

O primeiro rascunho do HLD dizia que criar um agendamento (`POST /agendamentos`) dispara o evento
`AgendamentoStatusAlterado`, que avisa a lista de espera. No código, o evento só é disparado dentro de
`Agendamento::alterarStatus`:

```
$ grep -rn "AgendamentoStatusAlterado::dispatch" app
app/Models/Agendamento.php:86:        AgendamentoStatusAlterado::dispatch($this, $anterior);
```

No painel, quem chama esse método é a rota `PATCH /agendamentos/{id}/status` (`routes/web.php`, linha 28). Corrigi o
exemplo do fluxo para essa rota e acrescentei que a API usa o mesmo método ao cancelar ou remarcar.

### 4. Caminhos incompletos na tabela de módulos do HLD

A primeira versão da tabela de módulos do HLD citava caminhos relativos, como Agenda/Disponibilidade.php, que não
existem a partir da raiz do repositório. O script de conferência apontou cada um como caminho inexistente. Troquei pelos
caminhos completos, como `app/Agenda/Disponibilidade.php`, e a conferência voltou a dar zero problemas.

## Como as divergências entre fontes foram tratadas

Quando duas fontes discordam, a ADR registra as duas e diz qual foi adotada. Três exemplos:

- [ADR-001](docs/adrs/ADR-001-monolito-laravel-com-telas-blade.md): os commits `c5c258b` e `92b00f0` são de 2019-04-01,
  um dia antes da ata que registra a decisão. Mantive a data da ata e registrei a diferença.
- [ADR-008](docs/adrs/ADR-008-api-rest-versionada-na-url-dentro-do-monolito.md): o `docs/ARQUITETURA.md` planejava
  GraphQL, e o código e o histórico mostram REST versionada na URL.
- [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md): uma mensagem de 2023 no Slack diz que o
  motivo foi custo; a ata de 2022-05-20 diz que não foi. Adotei a ata, que é da época e tem os participantes da decisão.
