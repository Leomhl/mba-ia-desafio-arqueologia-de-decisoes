# ADR-014: WhatsApp pela Cloud API como canal principal, com SMS de fallback

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira
- **Relações:**
  - amends [ADR-006: SMS pelo Twilio como canal](./ADR-006-sms-pelo-twilio-como-canal.md)
  - depends on [ADR-005: Interface CanalLembrete](./ADR-005-interface-canal-lembrete.md)

## Contexto e problema

Desde 2020 os lembretes saíam por SMS. As clínicas pediam WhatsApp desde aquela época, e a integração oficial tinha sido adiada por ser burocrática. Num piloto com 40 clínicas em julho e agosto de 2023, as faltas caíram de 18% para 11% com o WhatsApp ([2023-09-12 10:02], `contexto/slack/geral.md`).

## Opções consideradas

1. **WhatsApp direto na Cloud API da Meta, com SMS de fallback** (escolhida).
2. **Continuar só com SMS.** Descartada: “o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp” ([2023-09-12 10:18]).
3. **WhatsApp por um intermediário (BSP).** O time olhou dois. Descartada porque “cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente” ([2023-09-12 10:24]).

## Decisão

Usar o WhatsApp como canal principal em todas as clínicas, chamando a Cloud API da Meta diretamente. O SMS sai quando o paciente não aceitou receber WhatsApp ou quando o envio falha.

A decisão **emenda** a [ADR-006](./ADR-006-sms-pelo-twilio-como-canal.md): acaba o canal único para todos, mas o SMS pelo Twilio continua em uso. Rafael resumiu no anúncio: “SMS fica de fallback” ([2023-09-12 10:00]).

A decisão continua valendo: `config/lembretes.php` lista `whatsapp` e `sms`, nessa ordem, e `app/Lembretes/CanalComFallback.php` percorre a lista.

## Consequências

### Positivas

- Queda das faltas nas clínicas do piloto, de 18% para 11%.
- Integração simples: “template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete” ([2023-09-12 10:25]).
- O job de lembrete não mudou, graças à [ADR-005](./ADR-005-interface-canal-lembrete.md).

### Negativas

- É preciso registrar o aceite do paciente (`aceita_whatsapp`, em e1dc55f), que nasce desmarcado. Sem aceite, continua saindo SMS.
- Dois provedores externos para manter, Meta e Twilio.
- O fallback só percebe a falha da chamada HTTP (`app/Lembretes/Canais/WhatsAppCloud.php`). Não há código que receba da Meta a confirmação de entrega.

## Lacunas e divergências

**Piloto e código.** O anúncio situa o piloto em julho e agosto de 2023, mas o primeiro commit do canal é de 2023-09-05 (174d1ba) e o aceite do paciente é do dia seguinte. O código que rodou no piloto não está neste histórico. Esta ADR adota o Slack para o resultado e os commits para a implementação.

> **Needs Input:** com que implementação o piloto rodou, e como as faltas foram medidas? O comando de relatório de faltas só surgiu em 2024 (da7e7f6).

**Aceite pelo app.** Beatriz disse que no app o aceite “entra na próxima versão” ([2023-09-12 10:09]). A API do HEAD não tem campo nem rota para isso: o aceite só é gravado pelo painel, no cadastro do paciente.

> **Needs Input:** o aceite pelo app foi abandonado ou adiado?

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Rastro | `contexto/slack/geral.md`, 2023-09-12 | anúncio, piloto, alternativas e motivos |
| Commit | 174d1ba (2023-09-05) | canal WhatsApp pela Cloud API |
| Commit | e1dc55f (2023-09-06) | aceite do paciente |
| Commit | 16d93d2 (2023-09-12) | WhatsApp como principal e cadeia com SMS |
| Commit | 0e38e8f (2023-09-19) | testes do fallback |
| Arquivo | `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php` | cadeia no HEAD |
