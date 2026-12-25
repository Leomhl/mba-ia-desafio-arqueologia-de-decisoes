# ADR-003: Isolamento dos dados com um schema por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte (CEO), Rafael Lima (CTO), Juliana Prado (desenvolvedora)
- **Relações:**
  - superseded by [ADR-013: Schema único com tenant_id](./ADR-013-schema-unico-com-tenant-id.md)
  - depends on [ADR-001: PostgreSQL como banco de dados](./ADR-001-postgresql-como-banco-de-dados.md)

## Contexto e problema

O sistema guardaria dados de saúde de pacientes de várias clínicas. O advogado da empresa lembrou que a LGPD os trata como sensíveis e recomendou que os dados de cada clínica ficassem isolados “da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra” (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3).

## Opções consideradas

1. **Um schema por clínica no mesmo banco** (escolhida). Uma consulta que esqueça o filtro não enxerga outra clínica.
2. **Banco único com uma coluna `clinica_id` em cada tabela.** Descartada pelo risco de vazamento: “basta uma consulta sem o filtro para mostrar dados de outra clínica”.

## Decisão

Cada clínica ganha um schema próprio, `clinica_<slug>`, com as mesmas tabelas. A aplicação identifica a clínica pelo usuário logado e aponta a conexão para o schema certo a cada requisição.

A implementação veio em maio de 2019: a tabela de clínicas e o gerenciador de schemas (3b304c1), o middleware e a pasta separada de migrations (7a4da6a), o comando `tenants:migrate` (797ec44) e o comando `tenants:criar` (47031f4).

A decisão valeu até junho de 2022. O commit 827b1b7 removeu o middleware, o gerenciador e os comandos. Nada disso existe no HEAD.

## Consequências

### Positivas

- A separação vinha do banco: um filtro esquecido não expunha outra clínica. Esse foi o motivo da escolha.
- A DPO reconheceu em 2022 que essa proteção vinha “de graça” pela separação (`contexto/emails/2022-05-03-dpo-criptografia.md`).

### Negativas

- Toda migration de tabela de clínica precisava rodar em todos os schemas, um a um. Rafael apontou essa necessidade já no kickoff.
- O custo cresceu com o número de clínicas. Em 2022-04-12, uma migration levou cerca de 5h30 para passar por 380 schemas, e clínicas ainda não migradas receberam erro 500 (`docs/postmortems/2022-04-12-deploy-travado.md`).
- Durante cada deploy havia um estado misto, com parte das clínicas na estrutura nova e parte na antiga (mesmo postmortem).

## Divergência entre as fontes

As fontes de 2019 discordam sobre quem escolheu o schema. `docs/ARQUITETURA.md`, depois de descrever o isolamento por schema, afirma: “Essa foi a orientação do advogado da empresa.” A ata diz que o advogado pediu o isolamento mais forte que fosse viável, e que o schema por clínica foi decisão da reunião.

Esta ADR adota a ata: foi escrita no dia por quem participou, e o documento é um resumo posterior, de junho de 2019 (fd9a487). O motivo de fundo, proteger dados de saúde, é o mesmo nas duas.

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Commits | 3b304c1, 7a4da6a, 797ec44, 47031f4 | implementação, de 2019-05-06 a 2019-05-17 |
| Commit | 827b1b7 (2022-06-28) | remoção |
| Arquivo (removido) | `app/Tenancy/GerenciadorSchemas.php` | criação e troca de schema |
| Arquivo (removido) | `app/Http/Middleware/DefinirSchemaTenant.php` | schema escolhido a cada requisição |
| Arquivo (removido) | `app/Console/Commands/TenantsMigrate.php` | migration em sequência, schema por schema |
| Rastro | `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3 | decisão, motivo e alternativa |
| Rastro | `docs/ARQUITETURA.md` | funcionamento em 2019 e a versão divergente |
| Rastro | `docs/postmortems/2022-04-12-deploy-travado.md` | o custo que levou à substituição |
