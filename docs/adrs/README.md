# Decisões arquiteturais da Horalis

Este índice reúne as 14 decisões reconstruídas a partir do código, do histórico do git e dos rastros em `contexto/` e `docs/`. Para saber como o sistema é hoje, comece pelo [HLD](../HLD.md).

## Linha do tempo

| Nº | Decisão | Status | Data |
|---|---|---|---|
| 001 | [PostgreSQL como banco de dados](./ADR-001-postgresql-como-banco-de-dados.md) | Accepted | 2019-04-01 |
| 002 | [Monólito Laravel com telas renderizadas em Blade](./ADR-002-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 |
| 003 | [Isolamento dos dados com um schema por clínica](./ADR-003-isolamento-por-schema-por-clinica.md) | Superseded | 2019-04-02 |
| 004 | [Fila no Redis com worker dedicado para os lembretes](./ADR-004-fila-redis-com-worker-dedicado.md) | Accepted | 2020-02-12 |
| 005 | [Interface CanalLembrete para isolar o canal de envio](./ADR-005-interface-canal-lembrete.md) | Accepted | 2020-03-10 |
| 006 | [SMS pelo Twilio como canal dos lembretes](./ADR-006-sms-pelo-twilio-como-canal.md) | Accepted (emendada pela 014) | 2020-03-10 |
| 007 | [API REST com a versão na URL para o app do paciente](./ADR-007-api-rest-versionada-na-url.md) | Accepted | 2021-02-17 |
| 008 | [Autenticação do app com tokens opacos do Sanctum](./ADR-008-tokens-opacos-com-sanctum.md) | Accepted | 2021-02-17 |
| 009 | [Migração da VPS única para serviços gerenciados na AWS](./ADR-009-migracao-da-vps-para-a-aws.md) | Accepted | 2021-06-07 |
| 010 | [Anexos no S3 com download por URL pré-assinada](./ADR-010-anexos-no-s3-com-url-pre-assinada.md) | Accepted | 2021-08-10 |
| 011 | [Sessões do painel no Redis](./ADR-011-sessoes-no-redis.md) | Accepted | 2021-08-10 |
| 012 | [Criptografia por campo de CPF e notas clínicas, com hash para busca](./ADR-012-criptografia-por-campo-de-cpf-e-notas.md) | Accepted | 2022-05-04 |
| 013 | [Schema único com tenant_id e escopo global na aplicação](./ADR-013-schema-unico-com-tenant-id.md) | Accepted | 2022-05-20 |
| 014 | [WhatsApp pela Cloud API como canal principal, com SMS de fallback](./ADR-014-whatsapp-como-canal-principal.md) | Accepted | 2023-09-12 |

Não encontrei decisão que pedisse ADR depois de setembro de 2023. O histórico de 2024 e 2025 traz funcionalidades, correções, ajustes e manutenção do ambiente de desenvolvimento.

## Relações

Cada seta sai da ADR que declara a relação e aponta para a ADR citada. As linhas tracejadas sem ponta são `relates to`, que vale nos dois sentidos.

```mermaid
flowchart TD
    A001["001 PostgreSQL"]
    A002["002 Monólito Laravel e Blade"]
    A003["003 Schema por clínica"]
    A004["004 Fila Redis e worker"]
    A005["005 Interface CanalLembrete"]
    A006["006 SMS pelo Twilio"]
    A007["007 API REST v1"]
    A008["008 Tokens Sanctum"]
    A009["009 VPS para AWS"]
    A010["010 Anexos no S3"]
    A011["011 Sessões no Redis"]
    A012["012 Criptografia por campo"]
    A013["013 Schema único com tenant_id"]
    A014["014 WhatsApp com SMS de fallback"]

    A013 ==>|supersedes| A003
    A014 ==>|amends| A006
    A003 -->|depends on| A001
    A006 -->|depends on| A005
    A007 -->|depends on| A002
    A008 -->|depends on| A007
    A010 -->|depends on| A009
    A011 -->|depends on| A004
    A013 -->|depends on| A012
    A014 -->|depends on| A005
    A004 -.-|relates to| A005
    A004 -.-|relates to| A009
    A008 -.-|relates to| A013
    A010 -.-|relates to| A011

    classDef superseded fill:#eeeeee,stroke:#888888,color:#555555,stroke-dasharray:5 5
    class A003 superseded
```

## Candidatos que não viraram ADR

Critério: a regra dos 3 Es. Uma decisão pede ADR quando é **estrutural** (afeta como o sistema é construído), **evidente** (outras pessoas vão precisar entender o porquê) e **estável** (vale por meses ou anos). Basta falhar em uma para ficar de fora.

| Candidato | Evidência | Por que ficou de fora |
|---|---|---|
| Busca de pacientes com Scout e Meilisearch | a08461f, 0494bd3, 8629f57; revertidos em a9de541, 307e564, c99efbb. `contexto/slack/geral.md`, 2023-05-09 a 2023-06-07 | **Não é estável.** Nasceu como teste de duas semanas e foi revertido por inteiro em três semanas. A busca voltou ao `ilike` no banco, e nada do experimento ficou no HEAD. O resultado está neste registro: “é mais um serviço pra manter”, e com o volume da época “a diferença foi pequena” ([2023-06-06 10:31]). |
| Ajuste de timeout, tentativas e backoff do job de lembrete | 83763e2. `contexto/slack/arquitetura.md`, 2024-03-12 | **Não é estrutural.** Muda valores de configuração para corrigir uma incoerência entre job e worker. Fila, worker e retentativa são os mesmos da [ADR-004](./ADR-004-fila-redis-com-worker-dedicado.md), onde o ajuste está citado. |
| Correção dos lembretes 3 horas adiantados | 81c9949. `contexto/slack/geral.md`, 2022-11-08 | **Não é estrutural.** É correção de defeito. O horário já deveria respeitar o fuso da clínica, e o hotfix repôs o comportamento esperado. |
| Troca do php-cs-fixer pelo Pint | d179407, 97ab0bf. `contexto/slack/geral.md`, 2023-01-10 | **Não é estrutural.** É ferramenta de formatação. O commit em massa muda estilo e não altera o desenho do sistema. |
| Atualizações de Laravel e PHP | 5f57d55 (6), 2069974 (8), 9cae2ef (9), 40d1dc9 (10) | **Não são estruturais nem estáveis.** Mantêm a escolha da [ADR-002](./ADR-002-monolito-laravel-com-blade.md), e cada versão durou até a seguinte. |
| Atualizações de Postgres e Redis no ambiente local | ea99585, 3962b4f, c83bd4a | **Não são estruturais.** Trocam a versão, não o produto. |
| Evento de mudança de status do agendamento | 8aad4ed, 9c5c3ab, 3f24942 | **Não é estrutural.** Usa um recurso do Laravel dentro do mesmo processo, em torno de um único método, e pode ser desfeito em poucos arquivos. É o caso mais próximo do limite: se os eventos passarem a ligar módulos ou a ir para a fila, a decisão pedirá ADR. |
| Scheduler em contêiner próprio | d93c79b | **Não é uma decisão separada.** Pela ordem dos commits, é desdobramento da saída da VPS, cujo crontab tinha sido apagado uma semana antes. Está citado na [ADR-009](./ADR-009-migracao-da-vps-para-a-aws.md). |
| Sentry para erros | 2bc64ae | **Falha em estrutural.** A integração se resume ao pacote, à configuração e a um ponto de `app/Exceptions/Handler.php`. As fontes não registram motivo nem alternativa. Está descrito no HLD. |
| Serviço de disponibilidade da agenda | e3b2252, 8cd4f7d | **Não é estrutural.** Refatoração que junta, numa classe, regras que estavam repetidas. |
| Trava do profissional ao marcar pela API | 7be0a67 | **Não é estrutural.** Correção de concorrência local a um endpoint. |
| Troca do MinIO pelo S3Mock | 23ac85a | **Não é estrutural.** Afeta só o ambiente de desenvolvimento. |
| GraphQL e microsserviço de agenda | `docs/ARQUITETURA.md`, "Próximos passos" | **Não são decisões tomadas.** São planos de 2019 que nunca chegaram ao código. As divergências estão nas ADRs [007](./ADR-007-api-rest-versionada-na-url.md) e [002](./ADR-002-monolito-laravel-com-blade.md). |

## Como ler as ADRs

- Textos entre aspas curvas (“ ”) são cópias literais das fontes.
- Marcas como [2020-02-12 10:15] identificam a mensagem do Slack pela data e hora do export.
- **Needs Input** marca o que as fontes não respondem.
- Arquivos descritos como removidos existem no histórico, mas não no HEAD.

### Perguntas em aberto

Estas são as lacunas que mais limitam o entendimento do sistema:

1. Por que Postgres, e contra quais alternativas? ([ADR-001](./ADR-001-postgresql-como-banco-de-dados.md))
2. Por que sair da VPS e por que a AWS? ([ADR-009](./ADR-009-migracao-da-vps-para-a-aws.md))
3. Como a clínica revoga o token de um paciente? ([ADR-008](./ADR-008-tokens-opacos-com-sanctum.md))
4. A conversão dos dados criptografados foi confirmada antes da unificação? ([ADR-012](./ADR-012-criptografia-por-campo-de-cpf-e-notas.md))
5. Com que implementação rodou o piloto do WhatsApp? ([ADR-014](./ADR-014-whatsapp-como-canal-principal.md))
