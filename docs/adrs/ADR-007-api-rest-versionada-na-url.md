# ADR-007: API REST com a versão na URL para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Beatriz Nogueira (proposta), Rafael Lima, Marcos Teixeira
- **Relações:**
  - depends on [ADR-002: Monólito Laravel com Blade](./ADR-002-monolito-laravel-com-blade.md)

## Contexto e problema

O app do paciente precisava consultar horários, marcar, listar e cancelar agendamentos, e o sistema só tinha telas em Blade. Beatriz trouxe a restrição principal: “app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada” ([2021-02-17 10:10], `contexto/slack/arquitetura.md`). Uma mudança de contrato quebraria quem não atualizasse.

## Opções consideradas

1. **REST com a versão na URL, `/api/v1`** (escolhida).
2. **Versão no cabeçalho HTTP.** Marcos perguntou se não seria o mais correto. Beatriz respondeu que “até seria, mas na URL é mais fácil de enxergar no log e de rotear”, e que no app bastaria mudar a URL base ([2021-02-17 10:15]).

GraphQL não aparece na conversa de 2021, embora estivesse previsto em 2019; ver a divergência abaixo.

## Decisão

Expor uma API REST em `/api/v1`, dentro do mesmo monólito, em `routes/api.php`. Uma mudança incompatível gera `/api/v2`, e a v1 continua no ar até os pacientes atualizarem.

A autenticação dessa API é uma decisão à parte, na [ADR-008](./ADR-008-tokens-opacos-com-sanctum.md).

## Consequências

### Positivas

- O app 3.0 continuou usando a v1: “não precisou de v2” ([2023-08-01 14:30]).
- Mudanças posteriores entraram como campos opcionais, sem quebrar o contrato. É o caso de `convenio` (bc6e413) e `reagendar_de` (09c6423).

### Negativas

- O time assumiu o compromisso de manter versões antigas vivas enquanto houver app instalado que as use.
- A API compartilha código, banco e deploy com o painel. No incidente de 2022, a mesma migration atrasada deu erro 500 nos dois (`docs/postmortems/2022-04-12-deploy-travado.md`).

## Divergência entre as fontes

`docs/ARQUITETURA.md`, de 2019, previa o app “consumindo uma API GraphQL”. O código nunca teve GraphQL: a primeira API é a REST de 2021. Esta ADR adota o Slack e os commits, que registram a decisão tomada; o documento registra um plano anterior e nunca foi atualizado depois de julho de 2019.

> **Needs Input:** por que o plano de GraphQL foi deixado de lado? Nenhuma fonte menciona a mudança.

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Commit | e75f608 (2021-03-04) | prefixo `v1` e primeira rota |
| Commits | c1f87bc, 5d1b376, b267361 | horários, agendamentos e cancelamento |
| Arquivo | `routes/api.php` | as rotas da v1 no HEAD, sem v2 |
| Arquivo | `app/Http/Controllers/Api/V1/AgendamentoController.php` | versão também no namespace |
| Rastro | `contexto/slack/arquitetura.md`, 2021-02-17 e 2023-08-01 | motivo, alternativa e resultado |
| Rastro | `docs/ARQUITETURA.md`, "Próximos passos" | plano anterior de GraphQL |
