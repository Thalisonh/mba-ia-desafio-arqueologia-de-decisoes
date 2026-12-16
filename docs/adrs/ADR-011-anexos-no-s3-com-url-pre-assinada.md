# ADR-011: Anexos no S3, com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - Depends on [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md)
  - Relates to [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto e problema

Os anexos (exames e documentos enviados pela recepção) ficavam no disco local do servidor, em `storage/app/anexos`.
Em 2021-08-09 subiu a segunda instância da aplicação atrás do balanceador. No dia seguinte a Clínica Movimento relatou
que "o anexo sumiu": o upload caía numa instância e o download na outra, e o arquivo dava 404 uma vez sim, uma vez não.

## Opções consideradas

1. Voltar a uma instância só, como paliativo enquanto não houvesse solução (Rafael: "tira a segunda instância por
   enquanto").
2. Anexos num bucket S3, com download por URL pré-assinada que expira em poucos minutos.

**Needs Input:** as fontes não registram outras alternativas avaliadas para o armazenamento compartilhado.

## Decisão

Opção 2. O arquivo nunca fica público: o download é feito por `temporaryUrl`, que expira em poucos minutos. Na infra,
bucket com bloqueio de acesso público e criptografia, e uma role da aplicação só com put e get nele (Thiago Fonseca).
Os cerca de 41 mil arquivos existentes foram copiados por um comando próprio e os locais, apagados depois de conferir
as contagens.

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador em 2021-08-18, com upload e download testados alternando instância.
- O link de download vale 10 minutos no código atual (`ArmazenamentoAnexos::VALIDADE_MINUTOS`) e os arquivos são
  separados por clínica no caminho (`tenants/<id>/agendamentos/<id>/...`).

### Negativas

- Mais um serviço externo para a aplicação; em desenvolvimento o compose sobe um S3 local (hoje `adobe/s3mock`).
- O download não entrega mais o arquivo pelo Laravel, como descrevia o `docs/ARQUITETURA.md` de 2019: o Laravel confere o login e redireciona para a URL temporária do S3.

## Evidências

- Commits: `72295a3`, `1eec607`, `220dd2e`, `6ac7756`, `d7a7363` (remove o comando de cópia, já executado).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php`, `app/Http/Controllers/AnexoController.php`,
  `docker-compose.yml` (serviço `s3`).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
