# ADR-002: Monólito Laravel com telas renderizadas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte (CEO), Rafael Lima (CTO), Juliana Prado (desenvolvedora)

## Contexto e problema

O MVP tinha três meses para entrar em produção em três clínicas parceiras, com um time de desenvolvimento de duas pessoas. O prazo era inegociável, porque a primeira mensalidade das parceiras começava a contar em julho. O escopo era agenda, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e um relatório simples; o app do paciente ficou fora. Tudo isso está na ata do kickoff (`contexto/atas/2019-04-02-kickoff-tecnico.md`).

## Opções consideradas

1. **Monólito em PHP com Laravel e telas em Blade**, sem front-end separado (escolhida).
2. **Back-end em Node com uma SPA em React.** Descartada porque “ninguém do time tem experiência real com essa combinação e o prazo do MVP não comporta a curva de aprendizado”.

## Decisão

Construir um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade e sem projeto de front-end. Os motivos registrados na ata são:

- o time dominava PHP e Laravel e já tinha entregue projetos assim;
- o prazo não deixava espaço para aprender outra stack nem para manter dois projetos;
- as telas do MVP eram formulários e listagens, sem interface muito dinâmica.

O projeto Laravel (c5c258b) e a remoção dos arquivos de front-end do esqueleto (92b00f0) são de 2019-04-01, um dia antes da reunião. A data adotada é a da ata, que é onde a decisão, os motivos e a alternativa foram registrados.

A decisão continua valendo. O HEAD mantém um só projeto Laravel, agora na versão 10, com telas em `resources/views/layouts/painel.blade.php` e afins, e sem `package.json`. A partir de 2021 o mesmo monólito passou a servir também uma API JSON ([ADR-007](./ADR-007-api-rest-versionada-na-url.md)).

## Consequências

### Positivas

- O MVP entrou no ar em 2019-07-01, dentro do prazo ([2019-07-01 09:00], `contexto/slack/arquitetura.md`).
- Não existe build de JavaScript: o visual vem de `public/css/painel.css`.
- Painel, API, worker e scheduler compartilham os mesmos models e regras, e saem da mesma imagem (`docker-compose.yml`).

### Negativas

- Na decisão, um front mais rico ficou para depois: a ata registra que a opção poderia ser revista “se houver app ou front mais rico”.
- Sem API desde o início, o app do paciente exigiu criá-la em 2021. Foi o que Beatriz apontou ao começar: “vou precisar de uma API. hoje tudo é Blade, né?” ([2021-02-17 10:02]).

## Divergência entre as fontes

`docs/ARQUITETURA.md` lista como próximo passo separar a agenda num microsserviço em 2020. Isso nunca aconteceu: nenhum commit extrai serviço, e a agenda está em `app/Agenda/Disponibilidade.php`, dentro do monólito. O documento registra uma intenção; vale o código.

> **Needs Input:** por que a separação da agenda foi abandonada, ou se chegou a ser discutida? Nenhuma fonte volta ao assunto.

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Commit | c5c258b (2019-04-01) | projeto Laravel 5.8 |
| Commit | 92b00f0 (2019-04-01) | remoção de Vue, Sass e do build de front-end |
| Arquivo | `composer.json`, `routes/web.php` | Laravel 10 e rotas do painel no HEAD |
| Rastro | `contexto/atas/2019-04-02-kickoff-tecnico.md`, seções 1 e 2 | decisão, motivos e alternativa |
| Rastro | `docs/ARQUITETURA.md` | descrição de 2019 e o plano não realizado |
