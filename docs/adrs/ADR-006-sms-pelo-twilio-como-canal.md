# ADR-006: SMS pelo Twilio como canal dos lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte, Marcos Teixeira
- **Relações:**
  - depends on [ADR-005: Interface CanalLembrete](./ADR-005-interface-canal-lembrete.md)
  - amended by [ADR-014: WhatsApp como canal principal](./ADR-014-whatsapp-como-canal-principal.md)

## Contexto e problema

Os lembretes saíam só por e-mail. Helena conversou com seis clínicas e ouviu de todas que “paciente não lê e-mail”; uma delas mediu 22% de faltas em fevereiro ([2020-03-10 10:02] e [2020-03-10 10:03], `contexto/slack/arquitetura.md`). As clínicas pediam SMS, e muitas pediam WhatsApp.

## Opções consideradas

1. **SMS por um provedor externo, o Twilio** (escolhida).
2. **Continuar só no e-mail, melhorando texto e horário.** Descartada por Helena: “o paciente não abre o e-mail, não é questão de horário” ([2020-03-10 10:14]).
3. **WhatsApp.** Adiado: Juliana avaliou que “whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido” ([2020-03-10 10:10]).

> **Needs Input:** que outros provedores de SMS foram comparados? Rafael cita só o Twilio.

## Decisão

Enviar os lembretes por SMS pelo Twilio, com “um canal pra todo mundo, configurado no .env” ([2020-03-10 10:27]). O Twilio foi escolhido por ter “API simples” e número brasileiro ([2020-03-10 10:18]).

**O que mudou depois.** A [ADR-014](./ADR-014-whatsapp-como-canal-principal.md) emendou esta decisão em 2023. O WhatsApp virou o canal principal, a configuração de canal único deixou de existir e o SMS passou a ser o segundo da cadeia. O SMS pelo Twilio continua em uso, como fallback e para quem não aceitou WhatsApp. Por isso o status segue Accepted, e não Superseded.

## Consequências

### Positivas

- O SMS entrou em produção nas três clínicas parceiras em menos de uma semana ([2020-03-16 11:45]).
- A integração sobreviveu à troca de canal principal e hoje cobre as falhas do WhatsApp.

### Negativas

- Custo por mensagem. Em 2023 Rafael avaliou: “é caro por mensagem e paciente lê muito menos que whatsapp” ([2023-09-12 10:18], `contexto/slack/geral.md`).
- Dependência da disponibilidade de um terceiro: em março de 2024 o provedor ficou instável e prendeu jobs ([2024-03-12 09:50], `contexto/slack/arquitetura.md`).

## Lacunas

> **Needs Input:** por que o canal de e-mail foi removido do código em dezembro de 2023 (5b4aca3)? Ele já não podia ser selecionado desde 16d93d2, mas nenhuma fonte comenta a remoção.

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Commit | 8aad430 (2020-03-12) | canal `SmsTwilio` |
| Commit | ecca671 (2020-03-16) | SMS como padrão na configuração |
| Commit | 16d93d2 (2023-09-12) | fim do canal único |
| Arquivo | `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php` | integração em uso no HEAD |
| Arquivo (removido) | `app/Lembretes/Canais/EmailCanal.php` | canal de e-mail, que não existe mais |
| Rastro | `contexto/slack/arquitetura.md`, 2020-03-10 a 2020-03-16 | motivo, alternativas e entrada em produção |
