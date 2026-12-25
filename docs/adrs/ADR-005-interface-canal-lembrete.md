# ADR-005: Interface CanalLembrete para isolar o canal de envio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (proposta), Helena Duarte, Marcos Teixeira, Juliana Prado
- **Relações:**
  - relates to [ADR-004: Fila no Redis com worker dedicado](./ADR-004-fila-redis-com-worker-dedicado.md)

## Contexto e problema

O job de lembrete enviava e-mail diretamente. Em março de 2020 o time decidiu passar a enviar SMS, e Helena avisou que o WhatsApp viria depois: “um dia vai ter WhatsApp, deixa preparado” ([2020-03-10 10:22], `contexto/slack/arquitetura.md`). Faltava definir como o job lidaria com mais de um canal ao longo do tempo.

Esta ADR trata só da abstração. A escolha do SMS e do provedor está na [ADR-006](./ADR-006-sms-pelo-twilio-como-canal.md), porque as duas tiveram destinos diferentes: a interface segue como foi pensada, e o papel do SMS mudou em 2023.

## Opções consideradas

1. **Uma interface `CanalLembrete`, com uma implementação por canal** (escolhida).
2. **O job chamar o Twilio diretamente.** Rafael a afastou ao propor a interface: “então o job não chama o Twilio direto” ([2020-03-10 10:24]).

> **Needs Input:** outras formas de abstrair o envio foram consideradas, como o sistema de notificações do próprio Laravel? A conversa não cita nenhuma.

## Decisão

Criar a interface `CanalLembrete`, com `enviar($paciente, $mensagem)`. O job depende só dela. O e-mail vira uma implementação, o SMS outra, e “quando vier whatsapp é só mais uma” ([2020-03-10 10:24]).

A decisão continua valendo: `app/Jobs/EnviarLembreteAgendamento.php` recebe um `CanalLembrete`, e `app/Lembretes/FabricaDeCanais.php` monta a implementação.

## Consequências

### Positivas

- O WhatsApp entrou em 2023 sem mudança no job: os commits 174d1ba e 16d93d2 não tocam nesse arquivo. Juliana resumiu: “a interface de 2020 se pagou” ([2023-09-12 10:06], `contexto/slack/geral.md`).
- O canal de log para desenvolvimento pôde ser feito como mais uma implementação (8e6ba6a).

### Negativas

- O contrato original não bastou para encadear canais. O commit 16d93d2 acrescentou o método `aceita()` à interface e, com isso, alterou todas as implementações existentes.
- A mensagem virou texto simples comum a todos os canais: 850b301 removeu o e-mail em HTML (`resources/views/emails/lembrete.blade.php`).

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Commit | 850b301 (2020-03-10) | criação da interface e do canal de e-mail |
| Commits | 8aad430, 8e6ba6a, 174d1ba | implementações de SMS, log e WhatsApp |
| Commit | 16d93d2 (2023-09-12) | método `aceita()` e cadeia de canais |
| Arquivo | `app/Lembretes/CanalLembrete.php` | a interface no HEAD |
| Rastro | `contexto/slack/arquitetura.md`, 2020-03-10 | motivo e desenho |
| Rastro | `contexto/slack/geral.md`, 2023-09-12 | avaliação do resultado |
