# ADR-009: Migração da VPS única para serviços gerenciados na AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Needs Input (o anúncio é de Rafael Lima)
- **Relações:**
  - relates to [ADR-004: Fila no Redis com worker dedicado](./ADR-004-fila-redis-com-worker-dedicado.md)

## Contexto e problema

Desde 2019 a produção rodava numa única VPS, com nginx, PHP-FPM, Postgres e cron no mesmo servidor (`docs/ARQUITETURA.md`). Em 2021-06-07 Rafael anunciou o fato consumado: “a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30” ([2021-06-07 09:35], `contexto/slack/arquitetura.md`).

> **Needs Input:** por que sair da VPS, e por que naquele momento? Nenhuma fonte explica. É um dos casos que o `contexto/LEIA-ME.md` descreve, de decisões que “aparecem só depois de tomadas”.

As fontes registram dificuldades anteriores com a VPS: o SMTP lento à tarde ([2020-02-11 09:22]), o Postgres apertado no mesmo horário ([2020-02-12 10:15]) e o disco em 85% ([2020-05-06 14:20]). Nenhuma delas é citada como motivo da migração. Ficam aqui como pistas para quem for perguntar, não como resposta.

## Opções consideradas

1. **AWS com serviços gerenciados** (escolhida): RDS para o Postgres e ElastiCache para o Redis.
2. **Permanecer na VPS**, a situação anterior.

> **Needs Input:** outros provedores foram avaliados, ou uma VPS maior? Por que serviços gerenciados em vez de máquinas próprias na AWS? Nenhuma fonte responde.

## Decisão

Hospedar a aplicação, o worker, o banco e o Redis na AWS e desligar a VPS.

**Sobre a data.** O dia em que a decisão foi tomada se perdeu. A data adotada é a do anúncio, primeira fonte que nomeia a AWS como destino. O commit 69b2887, de 2021-05-11, já preparava a aplicação para “rodar atrás do load balancer”, sinal de que a decisão é anterior, mas não cita a AWS.

## Consequências

### Positivas

- Tornou possível ter mais de uma instância da aplicação atrás do balanceador, o que ocorreu em agosto de 2021 ([2021-08-10 09:12]).
- O banco na AWS passou a ter criptografia de disco (`contexto/emails/2022-05-03-dpo-criptografia.md`, item 2).
- O S3 ficou disponível para os anexos ([ADR-010](./ADR-010-anexos-no-s3-com-url-pre-assinada.md)).

### Negativas

- Com duas instâncias, tudo o que dependia do disco local quebrou: anexos e sessões ([ADR-010](./ADR-010-anexos-no-s3-com-url-pre-assinada.md) e [ADR-011](./ADR-011-sessoes-no-redis.md)).
- O limite de conexões do RDS virou preocupação em 2022, segundo a ata de 2022-05-20.
- O repositório deixou de conter o deploy: cad4e26 apagou os scripts da VPS, e a pipeline citada no postmortem de 2022 não está versionada aqui. A topologia de produção só é conhecida pelos rastros.

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Rastro | `contexto/slack/arquitetura.md`, 2021-06-07 | fim da migração e serviços usados |
| Commit | 69b2887 (2021-05-11) | preparo para balanceador e log em stderr |
| Commit | cad4e26 (2021-06-08) | remoção de `scripts/deploy.sh`, `scripts/crontab` e do supervisor |
| Commit | d93c79b (2021-06-15) | scheduler em contêiner próprio no compose, uma semana depois de cad4e26 apagar o crontab da VPS; que um substitua o outro é inferência |
| Rastro | `docs/postmortems/2022-04-12-deploy-travado.md` | topologia em produção em abril de 2022 |
| Rastro | `docs/ARQUITETURA.md` | a VPS de 2019 |
