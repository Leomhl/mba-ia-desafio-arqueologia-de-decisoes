# ADR-010: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Juliana Prado, Thiago Fonseca
- **Relações:**
  - depends on [ADR-009: Migração da VPS para a AWS](./ADR-009-migracao-da-vps-para-a-aws.md)
  - relates to [ADR-011: Sessões no Redis](./ADR-011-sessoes-no-redis.md)

## Contexto e problema

Os anexos dos agendamentos ficavam no disco local do servidor (33e9bfb). Em 2021-08-09 entrou no ar uma segunda instância da aplicação. No dia seguinte, um exame enviado de manhã dava 404 “uma vez sim uma vez não”: o upload caía numa instância e o download, na outra ([2021-08-10 10:40] a [2021-08-10 10:45], `contexto/slack/arquitetura.md`). A segunda instância foi retirada até a correção.

## Opções consideradas

1. **S3, com download por URL pré-assinada de curta duração** (escolhida).
2. **Disco local com uma só instância**, a situação anterior. Serviu de contenção por alguns dias: “voltamos pra uma até resolver” ([2021-08-10 10:51]).

> **Needs Input:** outras formas de compartilhar arquivos entre instâncias foram avaliadas? Rafael anunciou a solução 14 minutos depois da contenção, sem citar alternativa.

## Decisão

Guardar os anexos num bucket S3 privado. O download redireciona para uma URL pré-assinada, “expirando em poucos minutos. o arquivo nunca fica público” ([2021-08-10 11:05]). No código, a validade é de 10 minutos.

A decisão continua valendo: `app/Anexos/ArmazenamentoAnexos.php` usa só o disco `s3`, e o disco local de anexos foi removido em d7a7363.

As sessões tinham o mesmo problema e foram resolvidas junto, por outro mecanismo: [ADR-011](./ADR-011-sessoes-no-redis.md).

## Consequências

### Positivas

- A segunda instância voltou ao balanceador em 2021-08-18, depois da cópia de cerca de 41 mil arquivos ([2021-08-18 08:50]).
- O arquivo é entregue pelo S3 diretamente ao navegador, e o bucket foi criado com bloqueio de acesso público e criptografia ([2021-08-10 11:08]).

### Negativas

- Foi preciso migrar os arquivos existentes com um comando próprio (220dd2e), já removido.
- A URL é uma credencial temporária: a aplicação confere login e clínica ao gerá-la, e não quando o arquivo é baixado (`app/Http/Controllers/AnexoController.php`).
- O ambiente de desenvolvimento ganhou um serviço que simula o S3. Começou com MinIO (72295a3) e hoje usa o S3Mock (23ac85a).

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Commit | 72295a3 (2021-08-10) | disco S3 e serviço local |
| Commit | 1eec607 (2021-08-11) | upload no S3 e URL temporária |
| Commit | 220dd2e (2021-08-12) | migração dos arquivos existentes |
| Commit | d7a7363 (2022-08-09) | remoção do disco local e do comando |
| Arquivo | `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php` | uso no HEAD |
| Rastro | `contexto/slack/arquitetura.md`, 2021-08-10 a 2021-08-19 | incidente, decisão e migração |
