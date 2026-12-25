# Horalis: decisões reconstruídas e arquitetura atual

Este fork documenta a Horalis, um SaaS de agendamento para clínicas, a partir do código, do histórico do git e dos rastros que sobraram: 14 ADRs de 2019 a 2023, um HLD e os diagramas C4 do sistema de hoje. O código não foi alterado.

O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

## Por onde ler

1. [docs/HLD.md](docs/HLD.md): como o sistema é hoje, com riscos e divergências entre documentos e código.
2. [docs/c4](docs/c4): os diagramas em PlantUML, do [contexto](docs/c4/horalis-c1.puml) aos [containers](docs/c4/horalis-c2.puml) e [componentes](docs/c4/horalis-c3.puml).
3. [docs/adrs/README.md](docs/adrs/README.md): linha do tempo, grafo de relações, candidatos descartados e perguntas em aberto.
4. As ADRs. Para entender o sistema depressa, comece por [013](docs/adrs/ADR-013-schema-unico-com-tenant-id.md), [012](docs/adrs/ADR-012-criptografia-por-campo-de-cpf-e-notas.md) e [003](docs/adrs/ADR-003-isolamento-por-schema-por-clinica.md), que contam a mudança mais profunda, e siga para a [014](docs/adrs/ADR-014-whatsapp-como-canal-principal.md).

**Se você é um agente de IA:** use o HLD como verdade sobre o presente. `docs/ARQUITETURA.md` é de 2019 e descreve mecanismos que não existem mais. Uma ADR com status Superseded explica o passado e não autoriza código novo. **Needs Input** significa que ninguém sabe a resposta: pergunte, não complete.

## Ferramentas

| Ferramenta | Papel |
|---|---|
| Claude Code, com o modelo Claude Opus 5.6 | leu as fontes e os diffs, redigiu os documentos, escreveu o verificador e fez a revisão adversarial |
| Prompts dos [plugins do curso](https://github.com/devfullcycle/claude-mkt-place) | lidos como referência, não executados. Do `adr-analyzer` vieram os filtros do que não é ADR e a regra dos 3 Es; do `adr-linker`, as definições das relações |

Sem IA: git, o `plantuml.jar` 1.2026.10 para validar e desenhar os diagramas, e Docker para rodar a aplicação.

O trabalho foi conduzido por prompts, e a IA executou da leitura à revisão. A conferência descrita abaixo também foi feita por ela, com um script e com a releitura dos diffs.

## Como o trabalho foi organizado

1. **Rastros primeiro**, começando por `contexto/LEIA-ME.md`: as duas atas, o e-mail da DPO, os dois canais do Slack, o postmortem e o documento de 2019.
2. **Histórico completo**, com os arquivos tocados por commit, para montar a linha do tempo.
3. **Código do HEAD**: compose, rotas, models, migrations, jobs e configuração.
4. **Diffs das decisões**, um a um. A mensagem do commit serviu só para localizar.
5. **Triagem pelos 3 Es**, separando 14 decisões de 13 candidatos descartados.
6. **Redação das ADRs**, depois o índice e os diagramas C4, compilados assim que ficaram prontos.
7. **Aplicação em execução**, num clone descartável. Os 60 testes passaram. Também foram conferidos o fluxo do lembrete, a validade da URL dos anexos, o limite de requisições e a ausência de limite no login do painel.
8. **HLD**, já com esses resultados.
9. **Verificação e revisão.** Um script conferiu hashes, datas, caminhos, citações literais, mensagens do Slack, links, relações recíprocas e o grafo Mermaid. Para saber se ele reprovava de fato, erros foram plantados numa cópia, e ele acusou todos. Em seguida, cada ADR foi relida contra os diffs. O script não faz parte da entrega.

## Prompts usados

A missão, com os caminhos locais encurtados:

```text
Leia primeiro `brief.md` (regras obrigatórias). Depois resolva o desafio em `desafio 11/` (enunciado em `enunciado.txt`, repositório em `mba-ia-desafio-arqueologia-de-decisoes/`).

Tarefa: reconstruir as ADRs da Horalis a partir de código, histórico git e rastros, com índice, HLD, diagramas C4 1 a 3 e README do processo. É entrega documental.

Pontos de atenção:
- Toda evidência precisa existir: confira cada hash com `git cat-file`, cada caminho com o sistema de arquivos e cada citação com o texto. Escreva um verificador no scratchpad e rode-o no final sobre todos os documentos.
- Documento antigo, conversa e código podem se contradizer. Quando divergirem, o que vale para "hoje" é o código no HEAD; registre a divergência em vez de escolher em silêncio.
- Separe o que está provado do que é inferência, e diga quando o porquê se perdeu.
- Depois de escrever, faça uma revisão adversarial própria: tente refutar cada ADR lendo os diffs, não as mensagens de commit.
- Commits locais na branch que o enunciado indicar.
```

Trechos do `brief.md`, as regras gerais que acompanharam a missão:

```text
## Fonte de verdade
- `enunciado.txt` na pasta do desafio, texto integral da plataforma. Leia inteiro antes de agir. Os critérios de aceite, os passos do avaliador e as reprovas automáticas são a definição de pronto.

## Honestidade
- README ou relatório de processo só descreve o que aconteceu de verdade: prompts realmente usados, iterações e erros reais, saídas reais. Nunca invente evidência, hash, log, resultado de avaliação ou experiência pessoal do aluno. Se um item do enunciado só pode ser feito por uma pessoa, deixe explícito no relatório final.
- Se algo falhar ou não foi verificado, diga.
```

## Erros da IA e como foram pegos

**1. Causa errada para a queda da API.** O rascunho da ADR-007 dizia que, em 2022, a API caiu por morar no monólito. Soa razoável, mas é invenção. O postmortem mostra que a causa foi uma coluna que faltava nos schemas ainda não migrados, o que derrubaria a API mesmo separada, se usasse o mesmo banco. *Correção:* a ADR agora diz que painel e API compartilham código, banco e deploy, e atribui a falha à migration.

**2. Inferência escrita como fato.** O rascunho da ADR-009 afirmava que o scheduler em contêiner entrou no lugar do cron da VPS. O diff de d93c79b só altera o compose de desenvolvimento e não menciona a VPS. O que existe é proximidade: cad4e26 apagou o crontab uma semana antes. *Correção:* o texto passou a dizer que a substituição é inferência, na ADR e no índice.

**3. Frase do postmortem repetida sem conferir.** A ADR-004 dizia que os jobs com falha ficam no Redis, como está no postmortem. Mas o mesmo documento conta que eles foram reenviados com `queue:retry`, comando que lê a tabela `failed_jobs`, configurada em `config/queue.php` para ficar no banco. *Correção:* a ADR só afirma que os lembretes puderam ser reprocessados.

**4. Conclusão tirada da mensagem de commit.** Pela mensagem de 09c6423, “reagendamento pelo app”, a IA esperava uma rota de reagendamento e, sem encontrá-la em `routes/api.php`, supôs que a função tinha sumido. O diff mostrou que o reagendamento é o parâmetro opcional `reagendar_de` na rota que já criava agendamentos. *Correção:* o HLD descreve assim, na seção 6.

## O que a IA não conseguiu responder

Algumas perguntas não têm resposta nas fontes e só podem ser resolvidas com quem viveu a época, como o motivo do Postgres e o da ida para a AWS. Elas estão marcadas como **Needs Input** nas ADRs e resumidas no [índice](docs/adrs/README.md#perguntas-em-aberto).
