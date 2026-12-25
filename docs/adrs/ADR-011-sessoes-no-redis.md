# ADR-011: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Juliana Prado, Thiago Fonseca
- **Relações:**
  - depends on [ADR-004: Fila no Redis com worker dedicado](./ADR-004-fila-redis-com-worker-dedicado.md)
  - relates to [ADR-010: Anexos no S3](./ADR-010-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

As sessões do painel ficavam em arquivo, no disco de cada servidor. Com a segunda instância no ar, usuários passaram a ser deslogados do nada. Juliana explicou: “trocou de instância, perdeu a sessão” ([2021-08-10 10:47], `contexto/slack/arquitetura.md`).

O incidente é o mesmo da [ADR-010](./ADR-010-anexos-no-s3-com-url-pre-assinada.md), mas a decisão é outra: são dados diferentes, em armazenamentos diferentes, e cada uma pode mudar sem a outra.

## Opções consideradas

1. **Sessão no Redis que já existia** (escolhida).
2. **Sessão em arquivo**, a situação anterior, que só funcionava com uma instância.

> **Needs Input:** foram consideradas afinidade de sessão no balanceador ou sessão no banco? A conversa vai direto ao Redis.

## Decisão

Guardar as sessões no Redis. O motivo registrado é aproveitar o que já existia: “a sessão vai pro Redis, que a gente já tem no ElastiCache” ([2021-08-10 11:06]). A mudança era só de configuração ([2021-08-10 11:13]).

A decisão continua valendo: `config/session.php` tem `redis` como padrão.

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador em 2021-08-18 ([2021-08-18 08:50]).
- Nenhum serviço novo para operar.
- O mesmo commit (4e96d46) levou o cache padrão para o Redis. A trava que evita lembretes duplicados usa esse cache e, pela configuração do repositório, ficava em arquivo até ali.

### Negativas

- O Redis passou a concentrar fila, cache e sessão. No HEAD, filas e sessões usam a mesma conexão (`config/queue.php`, `config/session.php` e `config/database.php`), então uma falha dele afeta lembretes e login ao mesmo tempo.

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Commit | 4e96d46 (2021-08-17) | sessão e cache saem de arquivo para Redis |
| Arquivo | `config/session.php`, `config/cache.php` | configuração no HEAD |
| Rastro | `contexto/slack/arquitetura.md`, 2021-08-10 a 2021-08-18 | sintoma, causa e decisão |
| Rastro | `docs/postmortems/2022-04-12-deploy-travado.md` | ElastiCache usado para fila e sessões em 2022 |
