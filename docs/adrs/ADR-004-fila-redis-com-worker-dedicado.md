# ADR-004: Fila no Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira
- **Relações:**
  - relates to [ADR-005: Interface CanalLembrete](./ADR-005-interface-canal-lembrete.md)
  - relates to [ADR-009: Migração da VPS para a AWS](./ADR-009-migracao-da-vps-para-a-aws.md)

## Contexto e problema

O comando `lembretes:enviar` buscava os agendamentos e enviava os e-mails dentro da própria execução, uma conexão SMTP por mensagem. O cron o chamava a cada 10 minutos. Em fevereiro de 2020 uma execução levou 14 minutos, a seguinte começou antes de a anterior terminar e as duas pegaram os mesmos agendamentos: pacientes receberam o lembrete duas ou três vezes ([2020-02-11 09:14] a [2020-02-11 09:22], `contexto/slack/arquitetura.md`).

## Opções consideradas

1. **Fila no Redis com um worker separado** (escolhida). Juliana: “redis eu topo, é leve” ([2020-02-12 10:23]).
2. **Só impedir execuções sobrepostas** (`withoutOverlapping`). Insuficiente sozinha: “resolve a duplicação, não o tempo” ([2020-02-11 09:31]). Entrou junto com a fila.
3. **Fila no próprio banco** (driver database). Era a mais fácil de subir, mas Rafael recusou: o worker faria polling e lock na tabela o tempo todo, “isso pesaria no Postgres”, e havia dúvida sobre em qual schema a tabela ficaria ([2020-02-12 10:15] e [2020-02-12 10:16]).
4. **SQS.** Descartada porque a empresa não estava na AWS: “não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê” ([2020-02-12 10:19]).

## Decisão

Tirar o envio de dentro do comando. O comando vira `lembretes:enfileirar`, que só seleciona o que precisa sair e despacha um job por lembrete, `EnviarLembreteAgendamento`, na fila `notificacoes`. O Redis guarda a fila e um processo dedicado a consome. Uma trava por agendamento no cache evita despachar o mesmo lembrete duas vezes.

A decisão continua valendo no HEAD: o serviço `worker` do `docker-compose.yml` consome `notificacoes` e `default`, e a trava está em `app/Console/Commands/EnfileirarLembretes.php`.

## Consequências

### Positivas

- O comando passou a rodar em 3 segundos ([2020-02-17 11:20]).
- As reclamações de duplicidade pararam no dia seguinte ([2020-02-18 09:05]).
- Lembretes que falham podem ser reprocessados, como ocorreu no incidente de 2022 com `queue:retry` (`docs/postmortems/2022-04-12-deploy-travado.md`).
- O Redis pôde ser reaproveitado para as sessões ([ADR-011](./ADR-011-sessoes-no-redis.md)).

### Negativas

- Dois processos a mais para operar, o Redis e o worker.
- Limites de tempo e de tentativas precisam ser coerentes entre job, worker e conexão. Em março de 2024 não eram: o worker matava o job antes da hora, e lembretes saíram repetidos ([2024-03-12 09:52]). O commit 83763e2 ajustou os valores sem mudar esta decisão. O [índice](./README.md) explica por que esse ajuste não tem ADR.

## Lacunas

> **Needs Input:** a escolha do SQS foi reavaliada depois da ida para a AWS? Rafael condicionou a revisão a essa mudança, que terminou em junho de 2021. O HEAD continua com Redis e nenhuma fonte mostra a reavaliação.

**Divergência menor.** No Slack, Marcos diz que o worker roda “no container `worker`, com supervisor reiniciando se cair” ([2020-02-17 09:40]). O arquivo de produção da época, `scripts/supervisor/horalis-worker.conf` (e4cf1d5), executa o PHP direto na VPS, sem contêiner; o contêiner `worker` aparece só no compose. O repositório não permite saber qual das formas estava em produção. Isso não altera a decisão.

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Commit | e4cf1d5 (2020-02-12) | Redis e worker no compose, worker na VPS |
| Commit | 2fb26b9 (2020-02-13) | job `EnviarLembreteAgendamento` |
| Commit | d79772d (2020-02-17) | comando passa a enfileirar, com `withoutOverlapping` |
| Commit | 8142e75 (2020-02-27) | trava no cache por agendamento |
| Arquivo | `app/Jobs/EnviarLembreteAgendamento.php`, `config/queue.php` | fila em uso no HEAD |
| Rastro | `contexto/slack/arquitetura.md`, 2020-02-11 a 2020-02-18 | problema, opções, decisão e resultado |
