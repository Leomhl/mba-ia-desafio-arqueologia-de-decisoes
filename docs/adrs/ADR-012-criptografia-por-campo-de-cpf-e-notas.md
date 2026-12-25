# ADR-012: Criptografia por campo de CPF e notas clínicas, com hash para busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, por orientação de Paula Mendes (DPO)

## Contexto e problema

Depois do incidente de abril de 2022, o time avaliava juntar os dados de todas as clínicas numa base única e consultou a DPO. Ela respondeu que isso não é proibido pela LGPD, mas reduz a proteção que vinha da separação. Uma consulta mal escrita ou um acesso direto ao banco mostraria dados de saúde em texto claro (`contexto/emails/2022-05-03-dpo-criptografia.md`).

Havia uma restrição prática: a recepção busca paciente por CPF o tempo todo, e um CPF criptografado não pode ser pesquisado diretamente.

## Opções consideradas

1. **Criptografar CPF e notas clínicas na aplicação, com um hash com chave ao lado do CPF para a busca** (escolhida).
2. **Contar só com a criptografia de disco do RDS**, já ativa. A DPO a considerou insuficiente: “protege contra outro tipo de risco (alguém levar o disco ou um backup)”, e não contra acesso pela aplicação nem contra consultas.
3. **Criptografar depois ou junto com a unificação.** Desaconselhada: “Não recomendo fazer as duas coisas ao mesmo tempo nem "criptografar depois".”

## Decisão

Gravar `cpf` e `notas_clinicas` criptografados pela aplicação e guardar em `cpf_hash` um HMAC-SHA256 do CPF, com chave própria, para a busca. Fazer isso antes de qualquer unificação da base. Rafael confirmou em 2022-05-04: “Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação”.

A ata de 2022-05-20 transformou isso em condição para a [ADR-013](./ADR-013-schema-unico-com-tenant-id.md).

A decisão continua valendo: o cast `encrypted` está em `app/Models/Paciente.php` e `app/Models/Agendamento.php`, e o hash em `app/Criptografia/HashCpf.php`.

## Consequências

### Positivas

- Quem lê a tabela diretamente não vê CPF nem notas clínicas.
- A busca por CPF continua funcionando, por comparação de hash (`app/Http/Controllers/PacienteController.php`).
- A chave do hash é separada da chave de criptografia, como a DPO pediu (`config/app.php`).

### Negativas

- A busca por CPF só funciona com o número completo, porque compara o hash inteiro.
- Os dados existentes precisaram de um comando de conversão (1896d92), que ainda está no código.
- A coluna `cpf` teve de virar `text` para caber o valor criptografado (1be1d22).

## Lacunas

> **Needs Input:** a conversão dos dados antigos foi confirmada em todos os schemas antes da migração? A ata a deixou como pendência de Juliana, com prazo em 2022-05-27, e nenhuma fonte registra a conclusão.

> **Needs Input:** por que só esses dois campos? O e-mail trata de CPF e notas clínicas e não comenta os demais. Nome, telefone, e-mail, data de nascimento e convênio seguem em texto claro no HEAD.

## Evidências

| Tipo | Fonte | O que prova |
|---|---|---|
| Rastro | `contexto/emails/2022-05-03-dpo-criptografia.md` | orientação de 2022-05-03 e aceite de 2022-05-04 |
| Rastro | `contexto/atas/2022-05-20-reuniao-tenancy.md`, "Condição para a migração" | condição para unificar e desenho final |
| Commit | 1be1d22 (2022-05-10) | casts de criptografia |
| Commit | 98ff77d (2022-05-12) | `cpf_hash` e busca |
| Commit | 1896d92 (2022-05-17) | conversão dos dados existentes |
| Commit | 0b019de (2022-05-24) | testes |
| Arquivo | `app/Criptografia/HashCpf.php` | HMAC-SHA256 no HEAD |
