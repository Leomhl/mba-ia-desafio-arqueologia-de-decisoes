# ADR-001: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima (CTO)

## Contexto e problema

A Horalis precisava de um banco para o MVP de agendamento. A escolha chegou pronta à reunião de kickoff: a ata de 2019-04-02 a registra numa linha, “Banco: Postgres (o Rafael já deixou configurado)”, sem discussão. O repositório confirma: o commit inicial, c5c258b, feito na véspera da reunião, já trazia `docker-compose.yml` com a imagem do Postgres 11 e a conexão padrão `pgsql` em `config/database.php`.

> **Needs Input:** por que Postgres? Nenhuma fonte registra o critério. A preferência de Rafael está implícita, mas o motivo dela não aparece.

## Opções consideradas

1. **PostgreSQL** (escolhida).

> **Needs Input:** quais outros bancos foram avaliados, se algum foi? A ata descreve alternativas para a stack e para o isolamento de dados, mas nenhuma para o banco.

## Decisão

Usar PostgreSQL como único banco relacional da aplicação. A data registrada é a do commit que o configurou, porque a ata do dia seguinte trata a escolha como já feita.

A decisão continua valendo. O HEAD usa a imagem `postgres:16.15-alpine`; no ambiente de desenvolvimento a versão subiu de 11 para 13 (ea99585), 15 (3962b4f) e 16 (c83bd4a), sem trocar de produto. Em produção, o banco passou a ser um RDS em 2021, conforme o postmortem de 2022.

## Consequências

### Positivas

- O recurso nativo de schemas do Postgres viabilizou o isolamento por clínica de 2019 ([ADR-003](./ADR-003-isolamento-por-schema-por-clinica.md)): `app/Tenancy/GerenciadorSchemas.php`, criado em 3b304c1 e já removido, executava `CREATE SCHEMA`, e o middleware trocava o schema da conexão.
- A opção de Row Level Security, específica do Postgres, pôde ser avaliada em 2022, embora tenha sido descartada (`contexto/atas/2022-05-20-reuniao-tenancy.md`).

### Negativas

- O código depende do dialeto: a busca por nome usa `ilike` em `app/Http/Controllers/PacienteController.php`, e a migration `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php` usa SQL próprio.
- Em 2020 o banco já era ponto de aperto na VPS: Rafael o descreve como algo “que já fica apertado na VPS de tarde” ([2020-02-12 10:15], `contexto/slack/arquitetura.md`). Isso pesou contra usar o banco como fila na [ADR-004](./ADR-004-fila-redis-com-worker-dedicado.md).

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Commit | c5c258b (2019-04-01) | Postgres configurado desde o primeiro commit |
| Commits | ea99585, 3962b4f, c83bd4a | trocas de versão no ambiente de desenvolvimento |
| Arquivo | `config/database.php`, `docker-compose.yml` | `pgsql` como conexão padrão no HEAD |
| Rastro | `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2 | a escolha precede a reunião e não teve motivo registrado |
| Rastro | `docs/postmortems/2022-04-12-deploy-travado.md` | Postgres gerenciado (RDS) em produção em 2022 |
