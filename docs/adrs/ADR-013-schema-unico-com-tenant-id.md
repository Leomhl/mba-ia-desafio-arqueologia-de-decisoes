# ADR-013: Schema único com tenant_id e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003: Isolamento com um schema por clínica](./ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-012: Criptografia por campo de CPF e notas](./ADR-012-criptografia-por-campo-de-cpf-e-notas.md)
  - relates to [ADR-008: Tokens opacos com Sanctum](./ADR-008-tokens-opacos-com-sanctum.md)

## Contexto e problema

Em 2022-04-12, uma migration precisou passar por 380 schemas e levou cerca de 5h30. Nesse intervalo, clínicas ainda não migradas receberam erro 500 no painel e no app (`docs/postmortems/2022-04-12-deploy-travado.md`). O postmortem abriu a ação de avaliar o modelo de multi-tenancy.

A ata de 2022-05-20 fixou os dois problemas que qualquer opção teria de resolver: o tempo de migration cresce com o número de clínicas, e durante o deploy existe um estado misto (`contexto/atas/2022-05-20-reuniao-tenancy.md`).

## Opções consideradas

1. **Schema único, com coluna `tenant_id` e escopo global na aplicação** (escolhida).
2. **Manter um schema por clínica e migrar em paralelo.** Um protótipo baixaria o tempo para perto de 50 minutos. Descartada: “Só reduz o tempo; não muda a natureza do problema.”
3. **Um banco por clínica.** Descartada porque piora a migração e multiplica as conexões.
4. **Schema único com Row Level Security do Postgres.** Descartada por conflitar com o pool de conexões e porque “ninguém do time domina RLS”. Rafael registrou que pode ser revisitada.

## Decisão

Reunir os dados de todas as clínicas num schema só, com `tenant_id` nas tabelas da clínica. A trait `BelongsToTenant` filtra as consultas e preenche o campo na criação, e um middleware identifica a clínica do usuário ou do dono do token. As migrations voltam a rodar uma vez só.

A unificação só poderia começar com a criptografia da [ADR-012](./ADR-012-criptografia-por-campo-de-cpf-e-notas.md) em produção. Os commits respeitam a ordem: criptografia de 10 a 24 de maio, `tenant_id` a partir de 7 de junho. A janela em produção foi concluída no sábado anterior a 2022-06-27 ([2022-06-27 09:10], `contexto/slack/arquitetura.md`).

A decisão continua valendo no HEAD.

## Consequências

### Positivas

- Uma migration roda uma vez, independentemente do número de clínicas, e o deploy deixa de ter estado misto entre elas.
- Menos conexões e metadados no banco. A ata chama isso de “Efeito colateral bem-vindo”.

### Negativas

- A separação física acabou. O isolamento depende do código: uma consulta que fuja do escopo global pode trazer dados de outra clínica. A mitigação combinada foi testar o isolamento (f61f605) e revisar todo uso de `withoutGlobalScopes` ou `DB::table`.
- A reescrita do comando de lembretes em 827b1b7 passou a comparar horários com o relógio do Postgres, em UTC, e os lembretes saíram 3 horas adiantados até a correção em 81c9949 ([2022-11-08 21:53], `contexto/slack/geral.md`).
- Os tokens do app não foram copiados, conforme o aviso em `app/Console/Commands/UnificarSchemas.php` (f60eb60).
- O comando `tenants:criar` foi removido junto (827b1b7), sem substituto no repositório.

## Divergências entre as fontes

**Motivo da mudança.** Em 2023-10-17, Helena escreveu que “a unificação do banco foi pra economizar no RDS”, e Thiago confirmou que a conta caiu ([2023-10-17 15:00] e [2023-10-17 15:04], `contexto/slack/geral.md`). A ata de 2022 diz o contrário sobre a economia: “**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy.”

Esta ADR adota a ata. Ela foi escrita no dia por quem decidiu, bate com a ação aberta no postmortem e previu esse mal-entendido. A mensagem de Helena veio 17 meses depois, de quem não participou da reunião, enquanto montava uma apresentação. A redução de custo parece real, mas é consequência. A resposta de Thiago confirma a queda da conta, não o motivo.

**Tenant nos jobs.** A ata previa que “os jobs carregam o `tenant_id` no payload”. O código fez diferente: desde 827b1b7, `app/Jobs/EnviarLembreteAgendamento.php` leva só o id do agendamento e roda sem clínica no contexto, o que deixa o escopo global inativo. Vale o código. O comando que enfileira filtra por clínica de forma explícita.

> **Needs Input:** por que o `tenant_id` ficou fora do payload? Nenhuma fonte comenta a mudança em relação à ata.

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Rastro | `contexto/atas/2022-05-20-reuniao-tenancy.md` | opções, escolha, riscos e condição |
| Rastro | `docs/postmortems/2022-04-12-deploy-travado.md` | incidente que motivou a revisão |
| Commit | 396964c (2022-06-07) | trait, escopo global e contexto |
| Commit | e75b0d0 (2022-06-08) | middleware `IdentificarTenant` |
| Commit | 08fab1a (2022-06-09) | tabelas no schema comum, com `tenant_id` |
| Commit | f60eb60 (2022-06-14) | cópia dos dados |
| Commit | f61f605 (2022-06-21) | testes de isolamento |
| Commit | 827b1b7 (2022-06-28) | remoção do modelo anterior |
| Commit | 9356b12 (2022-07-12) | clínica pelo dono do token na API |
| Arquivo | `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php` | mecanismo no HEAD |
