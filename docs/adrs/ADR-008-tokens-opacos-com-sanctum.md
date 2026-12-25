# ADR-008: Autenticação do app com tokens opacos do Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Beatriz Nogueira, Rafael Lima, Juliana Prado
- **Relações:**
  - depends on [ADR-007: API REST com a versão na URL](./ADR-007-api-rest-versionada-na-url.md)
  - relates to [ADR-013: Schema único com tenant_id](./ADR-013-schema-unico-com-tenant-id.md)

## Contexto e problema

A API do app do paciente precisava de autenticação. Juliana pôs o requisito que orientou a escolha: “paciente perde o celular, clínica bloqueia o paciente, como derruba o token?” ([2021-02-17 10:24], `contexto/slack/arquitetura.md`).

## Opções consideradas

1. **Laravel Sanctum, com token opaco guardado no banco** (escolhida).
2. **JWT com um pacote de terceiro.** Proposta inicial de Beatriz, que o usava no emprego anterior. A objeção foi que “jwt stateless é chato de revogar” ([2021-02-17 10:24]). As saídas seriam uma blacklist no cache ou token curto com refresh, e Rafael concluiu que “aí a gente reinventa sessão em cima de jwt” ([2021-02-17 10:27]).

## Decisão

Usar o Sanctum, com um token por dispositivo. O token é opaco e fica no banco: “revogar é apagar a linha” ([2021-02-17 10:27]). Também pesou ser oficial do Laravel, “menos uma dependência de terceiro” ([2021-02-17 10:28]).

A decisão continua valendo no HEAD.

**O que mudou em volta.** Em 2021 a tabela de tokens ficava no schema de cada clínica, e o app mandava o cabeçalho `X-Clinica` para o middleware achar o schema antes de autenticar ([2021-02-18 15:20]). Com o schema único da [ADR-013](./ADR-013-schema-unico-com-tenant-id.md), a tabela foi para o schema comum (08fab1a). Desde 9356b12, a clínica vem do dono do token e o cabeçalho deixou de existir.

## Consequências

### Positivas

- Um token pode ser invalidado de imediato, apagando a linha em `personal_access_tokens`.
- Uma dependência mantida pelo próprio framework.

### Negativas

- O token só pode ser lido no banco, então cada requisição autenticada depende dele. É o oposto do JWT, que a conversa chama de stateless.
- “Um token por dispositivo” é convenção, não regra: cada login cria um token novo com o nome do dispositivo e não apaga o anterior (`app/Http/Controllers/Api/V1/AuthController.php`).
- Na unificação dos schemas, os tokens não foram copiados e os pacientes precisariam entrar de novo, segundo o aviso do próprio comando de cópia (`app/Console/Commands/UnificarSchemas.php`, f60eb60).

## Lacunas

> **Needs Input:** como a clínica revoga o token de um paciente na prática? Esse foi o motivo da escolha, mas o HEAD não tem rota nem comando que apague tokens. As fontes não dizem se é feito à mão no banco.

> **Needs Input:** por que os tokens não expiram? `config/sanctum.php` traz `expiration` nulo desde 4381c6b, o padrão do pacote, e a conversa não trata de validade.

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Commit | 4381c6b (2021-03-02) | Sanctum e tabela de tokens |
| Commit | e75f608 (2021-03-04) | emissão do token no login, com o nome do dispositivo |
| Commit | 9356b12 (2022-07-12) | clínica identificada pelo dono do token |
| Arquivo | `app/Http/Controllers/Api/V1/AuthController.php` | emissão no HEAD |
| Arquivo | `config/sanctum.php` | configuração no HEAD |
| Rastro | `contexto/slack/arquitetura.md`, 2021-02-17 e 2021-02-18 | requisito, alternativa e motivo |
