# ADR-008: Criptografia de campo para `cpf` e `notas_clinicas`

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima (decisão formal, aceitando a recomendação); Paula Mendes (DPO externa, especificação técnica); Helena Duarte (em cópia)

## Contexto

O time avaliava unificar a base de dados das clínicas (ver
[ADR-009](ADR-009-schema-unico-com-tenant-id-e-escopo-global.md)) e consultou
a DPO externa sobre os riscos de LGPD de abandonar a separação física por
schema. Paula Mendes respondeu por e-mail em 2022-05-03 com orientação
técnica específica, após uma call do dia anterior.

## Opções consideradas

**Needs Input** — nenhuma alternativa de abordagem técnica foi avaliada pelo
próprio time nas fontes disponíveis. A especificação (criptografia de campo
via cast `encrypted` do Laravel em `cpf` e `notas_clinicas`, mais um
`cpf_hash` HMAC-SHA256 com chave própria para busca) veio pronta da DPO;
Rafael aceitou integralmente, sem contrapor alternativas registradas: "Vamos
fazer a criptografia de CPF e notas clínicas antes de qualquer unificação,
com o hash para a busca por CPF do jeito que você descreveu."

## Decisão

Criptografar `cpf` e `notas_clinicas` a nível de campo, antes de qualquer
unificação de base. Manter um `cpf_hash` separado, calculado com chave própria
(distinta da chave de criptografia), para viabilizar a busca por CPF sem
decriptar. Migrar os dados existentes só depois disso estar em produção, e só
então iniciar a unificação de base.

## Consequências

### Positivas

- Cobre os dois riscos que a criptografia de disco do RDS não cobre, segundo
  a própria DPO: acesso direto ao banco por pessoa ou rotina, e consultas mal
  escritas que vazem dados de outra clínica após a unificação.
- Manteve a busca por CPF funcional via hash, sem expor o valor em claro para
  indexação.

### Negativas

- **Needs Input** — alternativas técnicas (por exemplo, tokenização, ou outro
  esquema de busca que não um hash determinístico) não foram avaliadas nas
  fontes; o time não discutiu nem contrapôs a recomendação da DPO.

## Evidências

- Commits: `1be1d22` (2022-05-10, "feat: criptografia de cpf e notas
  clínicas"), `98ff77d` (2022-05-12, "feat: busca de paciente por cpf com
  hash"), `1896d92` (2022-05-17, "chore: comando para criptografar dados
  existentes").
- Arquivos: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`,
  `contexto/atas/2022-05-20-reuniao-tenancy.md`.

## Needs Input

- Alternativas técnicas à criptografia de campo e ao hash determinístico de
  CPF não foram avaliadas nas fontes — a especificação veio integralmente da
  DPO, sem debate interno registrado sobre outras abordagens.

## Relacionamentos

- **Relates to** [ADR-009 — Schema único com `tenant_id` e escopo global](ADR-009-schema-unico-com-tenant-id-e-escopo-global.md)
  (pré-condição explícita: "a unificação só começa depois que estiver em
  produção a criptografia de campos pedida pela DPO" — ata de 2022-05-20).
