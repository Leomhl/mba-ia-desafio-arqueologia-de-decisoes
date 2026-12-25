# HLD: Horalis, estado atual

Retrato do sistema como está no código do HEAD, com imagens e dependências de novembro de 2025. `docs/ARQUITETURA.md` descreve o sistema de 2019 e **não** vale mais como referência do presente.

**Como ler a certeza das afirmações.** O que este documento descreve foi conferido no código. Informações sobre a **produção** vêm de rastros, porque o repositório só contém o ambiente de desenvolvimento, e aparecem identificadas como tal.

## 1. Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas. O sistema precisa:

- dar à equipe da clínica um painel web para agenda, pacientes, anexos e lista de espera;
- oferecer ao app do paciente uma API estável para ver horários, marcar, reagendar e cancelar;
- enviar lembretes de consulta sem intervenção humana, para reduzir faltas;
- atender muitas clínicas numa só instalação, sem que uma veja os dados da outra;
- proteger CPF e notas clínicas mesmo de quem acessa o banco diretamente.

Em fevereiro de 2025 eram 900 clínicas ativas ([2025-02-03 10:00], `contexto/slack/geral.md`).

## 2. Arquitetura geral

É um monólito em PHP 8.2 com Laravel 10 ([ADR-002](./adrs/ADR-002-monolito-laravel-com-blade.md)). A mesma imagem roda em três containers com papéis diferentes: a aplicação web, o worker e o scheduler. Os dados ficam em Postgres, Redis e S3.

```mermaid
flowchart LR
    equipe["Equipe da clínica"] --> nginx
    app_paciente["App do paciente"] --> nginx
    nginx --> app["app<br/>PHP-FPM"]
    app --> pg[("PostgreSQL")]
    app --> redis[("Redis")]
    app --> s3[("S3")]
    scheduler --> pg
    scheduler --> redis
    redis --> worker
    worker --> pg
    worker --> wa["WhatsApp Cloud API"]
    worker --> sms["Twilio"]
    app & worker & scheduler --> sentry["Sentry"]
    equipe -. "URL pré-assinada" .-> s3
```

Diagramas C4: [contexto](./c4/horalis-c1.puml), [containers](./c4/horalis-c2.puml) e [componentes](./c4/horalis-c3.puml).

### Containers

| Container | Tecnologia | Papel |
|---|---|---|
| `nginx` | nginx 1.27 | arquivos estáticos, gzip, corpo de até 20 MB, repasse ao PHP por FastCGI |
| `app` | PHP 8.2 FPM, Laravel 10 | painel e API |
| `worker` | a mesma imagem, `queue:work` | consome as filas `notificacoes` e `default` |
| `scheduler` | a mesma imagem, `schedule:work` | executa `lembretes:enfileirar` a cada 10 minutos |
| `postgres` | PostgreSQL 16 | dados de todas as clínicas |
| `redis` | Redis 7 | filas, sessões, cache e travas |
| `s3` | S3; no ambiente local, S3Mock | anexos |

Fonte: `docker-compose.yml` e `docker/Dockerfile`.

### Produção, segundo os rastros

Em 2021 a produção foi para a AWS, com RDS e ElastiCache ([ADR-009](./adrs/ADR-009-migracao-da-vps-para-a-aws.md)). Em abril de 2022 havia duas instâncias da aplicação atrás de um balanceador e um contêiner de worker (`docs/postmortems/2022-04-12-deploy-travado.md`). Não há fonte mais recente sobre a topologia.

> **Needs Input:** quantas instâncias rodam hoje, qual serviço da AWS as executa e onde está a pipeline de deploy? Nada disso está no repositório.

## 3. Componentes

| Componente | Onde | Responsabilidade |
|---|---|---|
| Painel | `app/Http/Controllers`, `resources/views` | telas em Blade, sem build de JavaScript |
| API v1 | `app/Http/Controllers/Api/V1` | contrato JSON do app do paciente ([ADR-007](./adrs/ADR-007-api-rest-versionada-na-url.md)) |
| Tenancy | `app/Tenancy`, `app/Http/Middleware/IdentificarTenant.php` | clínica da requisição e filtro por `tenant_id` ([ADR-013](./adrs/ADR-013-schema-unico-com-tenant-id.md)) |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | horários livres, conflitos, bloqueios e feriados; usado pelo painel e pela API |
| Lembretes | `app/Lembretes`, `app/Jobs`, `app/Console/Commands/EnfileirarLembretes.php` | seleção, fila e envio ([ADR-004](./adrs/ADR-004-fila-redis-com-worker-dedicado.md), [ADR-005](./adrs/ADR-005-interface-canal-lembrete.md)) |
| Canais | `app/Lembretes/Canais` | WhatsApp ([ADR-014](./adrs/ADR-014-whatsapp-como-canal-principal.md)), SMS ([ADR-006](./adrs/ADR-006-sms-pelo-twilio-como-canal.md)) e um canal de log para desenvolvimento |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | gravação no S3 e URLs temporárias ([ADR-010](./adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)) |
| Criptografia | `app/Criptografia/HashCpf.php` e casts dos models | campos protegidos e busca por CPF ([ADR-012](./adrs/ADR-012-criptografia-por-campo-de-cpf-e-notas.md)) |
| Eventos | `app/Events`, `app/Listeners` | na mudança de status, registra em log e marca a lista de espera; roda de forma síncrona |
| Comandos | `app/Console/Commands` | relatório de faltas e criptografia de dados antigos |

**Lista de espera.** Quando um agendamento é cancelado, o listener marca as entradas compatíveis como avisadas e escreve no log. Ele **não envia mensagem** a ninguém, apesar de o commit 3f24942 dizer que “avisa a lista de espera”. A tela mostra à recepção quem foi marcado.

## 4. Fluxo de requisição

### Painel

1. O nginx entrega arquivos estáticos ou repassa a requisição ao PHP-FPM.
2. O grupo `web` abre a sessão, guardada no Redis ([ADR-011](./adrs/ADR-011-sessoes-no-redis.md)), e verifica o token CSRF.
3. O middleware `auth` exige login. O middleware `tenant` busca a clínica do usuário e a grava no `TenantContext`.
4. O controller consulta os models, e o escopo global acrescenta o filtro por `tenant_id`.
5. A resposta é HTML em Blade.

### API do app

1. `POST /api/v1/auth/token` recebe e-mail, senha e o slug da clínica, e devolve um token opaco ([ADR-008](./adrs/ADR-008-tokens-opacos-com-sanctum.md)).
2. Nas demais rotas, o Sanctum valida o token e a clínica vem do paciente dono dele.
3. Ao marcar, a API abre uma transação e trava a linha do profissional. Responde 409 se o horário foi ocupado e 422 se está fora da agenda.
4. No reagendamento, a mesma transação cria o novo horário e cancela o anterior, informado em `reagendar_de`.

### Lembrete

```mermaid
sequenceDiagram
    participant S as scheduler
    participant P as PostgreSQL
    participant R as Redis
    participant W as worker
    participant M as WhatsApp (Meta)
    participant T as Twilio
    S->>P: a cada 10 min, por clínica: consultas nas próximas 24 h, sem lembrete
    S->>R: trava de 1 h por agendamento
    S->>R: despacha job na fila notificacoes
    R->>W: entrega o job
    W->>P: relê o agendamento
    alt paciente aceitou WhatsApp e tem telefone
        W->>M: envia template
        opt a chamada falhou
            W->>T: envia SMS
        end
    else sem aceite
        W->>T: envia SMS
    end
    W->>P: grava lembrete_enviado_em
```

A janela de 24 horas é calculada no fuso de cada clínica. O job tem 30 segundos de limite, 3 tentativas e esperas de 30, 120 e 300 segundos; com 3 tentativas, a terceira espera não chega a ser usada. O worker tem limite de 60 segundos, e a conexão devolve o job à fila depois de 90.

### Anexo

O upload passa pela aplicação e vai para o S3. No download, a aplicação confere o acesso e redireciona o navegador para uma URL do S3 válida por 10 minutos.

## 5. Modelo de dados

Um banco PostgreSQL ([ADR-001](./adrs/ADR-001-postgresql-como-banco-de-dados.md)) com um só schema para todas as clínicas ([ADR-013](./adrs/ADR-013-schema-unico-com-tenant-id.md)).

```mermaid
erDiagram
    tenants ||--o{ users : tem
    tenants ||--o{ profissionais : tem
    tenants ||--o{ servicos : tem
    tenants ||--o{ pacientes : tem
    profissionais ||--o{ disponibilidades : define
    profissionais |o--o{ bloqueios : "opcional"
    pacientes ||--o{ agendamentos : marca
    profissionais ||--o{ agendamentos : atende
    servicos ||--o{ agendamentos : tipo
    agendamentos ||--o{ anexos : possui
    pacientes ||--o{ lista_espera : aguarda
    profissionais |o--o{ lista_espera : "opcional"
    servicos |o--o{ lista_espera : "opcional"
    pacientes ||--o{ personal_access_tokens : autentica
```

| Tabela | Observações |
|---|---|
| `tenants` | a clínica: nome, slug e fuso horário |
| `users` | equipe da clínica, com papel admin, recepção ou profissional |
| `pacientes` | `cpf` criptografado, `cpf_hash` para busca, `senha` do app, `aceita_whatsapp`; e-mail único por clínica |
| `agendamentos` | status agendado, confirmado, cancelado, faltou ou realizado; `notas_clinicas` criptografadas; `convenio`, `link_teleconsulta`, `lembrete_enviado_em` |
| `bloqueios` | sem profissional, o bloqueio vale para a clínica inteira |
| `anexos` | metadados e caminho no S3 |
| `lista_espera` | pedido de encaixe, com `avisado_em` |
| `personal_access_tokens` | tokens do Sanctum; sem `tenant_id`, chega-se à clínica pelo paciente |
| `failed_jobs` | jobs que esgotaram as tentativas |

Todas as tabelas da clínica têm `tenant_id`, inclusive as que o diagrama não liga a `tenants` para não poluir. A coluna é obrigatória em `users` e `lista_espera` e aceita nulo nas demais. Os feriados não estão no banco: ficam em `config/feriados.php`.

## 6. Interfaces públicas

### API do paciente, `/api/v1`

| Método e rota | Função | Autenticação |
|---|---|---|
| `POST /api/v1/auth/token` | troca e-mail, senha e clínica por um token | nenhuma |
| `GET /api/v1/horarios` | horários livres por profissional, serviço e data | Bearer |
| `GET /api/v1/agendamentos` | agendamentos do paciente, 20 por página | Bearer |
| `POST /api/v1/agendamentos` | marca ou, com `reagendar_de`, reagenda | Bearer |
| `DELETE /api/v1/agendamentos/{id}` | cancela | Bearer |

Há limite de 60 requisições por minuto, por usuário autenticado ou por IP.

### Painel

Rotas em `routes/web.php`, com sessão: `/login`, `/agenda`, `/agendamentos`, `/pacientes`, `/profissionais`, `/lista-espera` e `/anexos/{id}`. Profissionais e lista de espera são só leitura.

### Operação

- `GET /health` responde `{"status":"ok"}`.
- Comandos: `lembretes:enfileirar`, `relatorios:faltas` e `pacientes:criptografar`.

### Integrações de saída

| Sistema | Protocolo | Uso |
|---|---|---|
| WhatsApp Cloud API | JSON sobre HTTPS | template de lembrete |
| Twilio | formulário sobre HTTPS | SMS |
| S3 | API S3 | anexos |
| Sentry | HTTPS, pelo SDK | exceções |

Não há integração de e-mail: `MAIL_MAILER` é `log` em `.env.example`, e nenhum código da aplicação envia e-mail.

## 7. Escalabilidade

- **Aplicação sem estado local.** Sessões no Redis e anexos no S3 permitem várias instâncias ([ADR-010](./adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md), [ADR-011](./adrs/ADR-011-sessoes-no-redis.md)).
- **Envio de lembretes desacoplado.** O volume é absorvido pela fila, e o Redis permite mais de um worker. O compose define um.
- **Clínica nova não aumenta o custo de migration.** As migrations rodam uma vez para todas ([ADR-013](./adrs/ADR-013-schema-unico-com-tenant-id.md)).
- **Pontos de concentração.** Um banco e um Redis atendem todas as clínicas. O comando de lembretes percorre as clínicas em sequência, numa só execução.
- **Busca por nome.** Usa `ilike` com curinga nos dois lados e sem índice próprio. Em 2023 o time julgou suficiente para a maior clínica, com cerca de 30 mil pacientes ([2023-06-06 10:32], `contexto/slack/geral.md`).

## 8. Segurança

- **Isolamento entre clínicas** por escopo global no código, coberto por testes em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` ([ADR-013](./adrs/ADR-013-schema-unico-com-tenant-id.md)).
- **Criptografia por campo** em CPF e notas clínicas, com chave de hash separada ([ADR-012](./adrs/ADR-012-criptografia-por-campo-de-cpf-e-notas.md)).
- **Autenticação** por sessão no painel e por token opaco na API ([ADR-008](./adrs/ADR-008-tokens-opacos-com-sanctum.md)). Senhas com hash nos dois casos.
- **Anexos privados**, com URL temporária de 10 minutos ([ADR-010](./adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)). O upload aceita PDF, imagem e texto, até 10 MB.
- **CSRF** ativo no painel.

As fraquezas conhecidas estão na seção 10.

## 9. Observabilidade

- **Erros:** o Sentry recebe exceções não tratadas (`app/Exceptions/Handler.php`). O rastreamento de desempenho vem desligado no `.env.example`.
- **Logs:** saem em stderr. Há registro de mudança de status, com quem mudou, de falha por canal de lembrete e de lista de espera.
- **Saúde:** `/health` confirma só que o PHP responde. Não testa banco, Redis nem S3.
- **Jobs:** falhas definitivas ficam em `failed_jobs`.
- **Lacuna:** o repositório não tem métricas de negócio, de fila nem painéis.

> **Needs Input:** existem alertas em produção? O postmortem de 2022 previa um alerta no Sentry, e nenhuma fonte confirma que ele foi criado.

## 10. Riscos

A coluna "Base" separa o que o código prova do que é inferência sobre a produção.

| # | Risco | Base |
|---|---|---|
| 1 | **O isolamento falha aberto.** Sem clínica no contexto, `app/Tenancy/TenantScope.php` não filtra nada. É assim que jobs e comandos rodam, e eles precisam filtrar por conta própria. | Código e o teste `tests/Feature/Tenancy/IdentificarTenantTest.php` |
| 2 | **Proxy não confiável.** 69b2887 fez a aplicação confiar no balanceador, e o upgrade para o Laravel 10 (40d1dc9) desfez isso em `app/Http/Middleware/TrustProxies.php`, sem comentário. O cabeçalho `X-Forwarded-For` é ignorado. Se a produção ainda usa balanceador, pacientes sem token compartilham o mesmo limite por IP. | Código e teste em execução; o efeito em produção é inferência |
| 3 | **Marcação dupla pelo painel.** A API trava o profissional ao marcar; o painel verifica o conflito sem trava nem transação (`app/Http/Controllers/AgendamentoController.php`). | Código |
| 4 | **Papéis sem efeito.** Admin, recepção e profissional têm o mesmo acesso, porque nenhum código consulta o papel para autorizar. | Código |
| 5 | **Login do painel sem limite de tentativas.** A API tem limite; o formulário web, não. Setenta tentativas erradas seguidas não foram barradas. | Código e teste em execução |
| 6 | **Tokens sem validade nem revogação pela aplicação.** Não expiram, e não há rota ou comando para apagá-los. A revogação foi o motivo da [ADR-008](./adrs/ADR-008-tokens-opacos-com-sanctum.md). | Código |
| 7 | **Falha tardia do WhatsApp passa despercebida.** O fallback reage só ao erro da chamada HTTP. Mensagem aceita pela Meta e não entregue conta como enviada. | Código |
| 8 | **Lembrete repetido.** Se o envio der certo e o job falhar antes de gravar `lembrete_enviado_em`, a nova tentativa envia outra vez. O ajuste 83763e2 reduziu a chance, mas não a eliminou. | Código |
| 9 | **Feriados móveis parados em 2020.** `config/feriados.php` não tem datas posteriores, e a agenda aceita marcação em Carnaval, Sexta-feira Santa e Corpus Christi. | Código |
| 10 | **Cadastro de clínica fora do código.** `tenants:criar` saiu em 827b1b7, e não há tela nem comando para criar clínicas, usuários, profissionais, serviços, bloqueios ou entradas na lista de espera, fora o seed. | Código; como se faz em produção é Needs Input |
| 11 | **Dados pessoais em texto claro.** Só CPF e notas clínicas são criptografados. | Código |
| 12 | **Redis como ponto único.** Uma falha afeta login, filas e limites ao mesmo tempo. | Código; a redundância em produção é desconhecida |
| 13 | **Migrations na subida do container.** `docker/entrypoint.sh` executa migrations e seed sempre que o PHP-FPM inicia. | Código; se a produção usa essa imagem, é inferência |

## Divergências entre rastros e código

| Fonte | O que diz | O que o HEAD mostra |
|---|---|---|
| `docs/ARQUITETURA.md` | schema por clínica, lembrete por e-mail, anexos e sessões em disco, VPS, API em GraphQL e microsserviço de agenda no futuro | nada disso vale hoje |
| `contexto/atas/2022-05-20-reuniao-tenancy.md` | jobs carregam o `tenant_id` no payload | o job leva só o id do agendamento |
| `contexto/slack/geral.md` ([2023-09-12 10:09]) | aceite de WhatsApp chegaria ao app | só o painel grava o aceite |
| `contexto/slack/arquitetura.md` ([2021-11-03 15:30]) | havia um PR de push notification na API | nenhum commit nem código de push |
| Mensagem do commit 3f24942 | avisa a lista de espera | só marca e registra em log |
