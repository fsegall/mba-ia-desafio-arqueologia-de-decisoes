# ADR-002: Isolamento multi-tenant por schema por clínica (vs. coluna `clinica_id`)

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte (repassando orientação do advogado da empresa), Rafael Lima

## Contexto

O Horalis armazenaria dados de saúde de pacientes, tratados pela LGPD como
dados sensíveis. Helena trouxe ao kickoff técnico a orientação do advogado da
empresa (Dr. Otávio): os dados de cada clínica deveriam ficar isolados uns dos
outros "da forma mais forte que for viável, para que um erro de programação
não exponha pacientes de uma clínica para outra".

## Opções consideradas

- **Um schema por clínica** (`clinica_<slug>`), com as mesmas tabelas
  replicadas em cada schema (escolhida). A aplicação identifica a clínica pelo
  usuário logado e aponta para o schema certo em cada requisição.
- **Banco único com coluna `clinica_id`** em cada tabela, filtrando por ela
  nas consultas. Descartada pelo risco de vazamento entre clínicas: "basta uma
  consulta sem o filtro para mostrar dados de outra clínica. Com schemas
  separados, uma consulta esquecida não enxerga outra clínica."

## Decisão

Cada clínica ganha seu próprio schema Postgres. O middleware
`DefinirSchemaTenant` troca o `search_path` da conexão para
`clinica_<slug>, public` conforme o usuário logado; as migrations das tabelas
de clínica rodam em todos os schemas via `php artisan tenants:migrate`.

## Consequências

### Positivas

- Vazamento de dados por filtro esquecido torna-se estruturalmente difícil:
  é preciso trocar de conexão/schema, não apenas esquecer uma cláusula `WHERE`.

### Negativas

- O tempo de deploy cresce linearmente com o número de clínicas, porque
  `tenants:migrate` roda a migration schema a schema. Essa consequência não
  foi discutida em 2019 — ficou evidente só em 2022, com a base em 380
  clínicas, e motivou a revogação desta decisão (ver
  [ADR-009](ADR-009-schema-unico-com-tenant-id-e-escopo-global.md) e o
  postmortem `docs/postmortems/2022-04-12-deploy-travado.md`).

## Evidências

- Commits: `7a4da6a` (2019-05-08, "schema por clinica: migrations da clinica
  separadas e search_path no middleware"), `797ec44` (2019-05-10, "comando
  tenants:migrate").
- Arquivo: `app/Http/Middleware/DefinirSchemaTenant.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`.

## Relacionamentos

- **Superseded by** [ADR-009 — Schema único com `tenant_id` e escopo global](ADR-009-schema-unico-com-tenant-id-e-escopo-global.md).
