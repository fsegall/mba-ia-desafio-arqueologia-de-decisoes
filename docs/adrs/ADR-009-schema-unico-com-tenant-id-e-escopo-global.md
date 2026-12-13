# ADR-009: Schema único com `tenant_id` e escopo global (substitui o schema por clínica)

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira (decisão coletiva, registrada por Marcos Teixeira)

## Contexto

O postmortem do incidente de 2022-04-12 (`docs/postmortems/2022-04-12-deploy-travado.md`)
registrou um deploy travado por 5h30 enquanto `tenants:migrate` rodava a
mesma migration em 380 schemas, um a um; todas as 380 clínicas ficaram com
erro 500 em algum momento. A ação de acompanhamento — "avaliar o modelo de
multi-tenancy", responsável Rafael Lima, prazo 2022-05-20 — é a reunião desta
ADR. Rafael abriu a reunião lembrando os dois problemas que qualquer opção
precisava resolver: (1) o tempo de migration cresce com o número de clínicas
(380 então, previsão comercial de passar de 600 até o fim de 2023); (2)
durante o deploy existe um estado misto, com parte das clínicas no schema
novo e parte no antigo.

## Opções consideradas

- **(a) Manter schema por clínica, paralelizar as migrations.** Protótipo de
  Juliana Prado: 8 processos em paralelo reduziriam o tempo de 5h30 para
  cerca de 50 minutos. Descartada — "só reduz o tempo; não muda a natureza do
  problema": o tempo continua crescendo com o número de clínicas, o estado
  misto continua existindo (por menos tempo), e o paralelismo é limitado pela
  carga que o banco aguenta durante o horário de uso. Thiago alertou que
  índices em tabelas grandes em paralelo podem derrubar o desempenho para
  todos.
- **(b) Um banco por clínica.** Levantada por Thiago Fonseca "por
  completude". Descartada: piora a migração (380 bancos a migrar, com conexão
  separada cada) e agrava a gestão de conexões — o limite de conexões do RDS
  já era uma preocupação.
- **(c) Schema único com Row Level Security (RLS) do Postgres.** Trazida por
  Beatriz Nogueira. Descartada por dois motivos: conflito com o pool de
  conexões (seria preciso setar e limpar uma variável de sessão por request,
  com risco de uma conexão reaproveitada herdar a variável da anterior e
  expor dados de outra clínica — exatamente o problema que se queria evitar);
  e o time não dominava RLS ("ninguém do time domina RLS... não se sentiu
  seguro em operar isso em produção agora"). Rafael registrou que a ideia
  poderia ser revisitada com mais experiência do time, mas não como base da
  mudança agora.
- **(d) Schema único com coluna `tenant_id` e escopo global na aplicação.**
  Proposta de Rafael Lima e Marcos Teixeira. **Escolhida.**

## Decisão

Todas as tabelas de clínica passam a ter `tenant_id`. Uma trait
(`BelongsToTenant`) aplicada aos models implementa um escopo global que
filtra por `tenant_id` e o preenche na criação. Um middleware identifica a
clínica do usuário logado (ou do token, na API) e guarda o tenant atual da
requisição; jobs carregam o `tenant_id` no payload. O comando
`tenants:migrate` deixa de existir — migrations voltam a ser o
`php artisan migrate` padrão. A migração dos dados só começa depois da
criptografia de campo pedida pela DPO estar em produção (ver
[ADR-008](ADR-008-criptografia-de-campo-para-cpf-e-notas-clinicas.md)).

## Consequências

### Positivas

- A migration passa a rodar uma única vez, independente do número de
  clínicas; o deploy deixa de ter estado misto — ou a coluna/tabela existe
  para todo mundo, ou não existe para ninguém.
- Efeito colateral citado por Thiago Fonseca: menos conexões e menos volume
  de metadados no Postgres, possibilitando depois uma instância de RDS menor
  (ver Divergência de fontes abaixo).

### Negativas

- Risco discutido explicitamente na ata: uma consulta que fuja do escopo
  global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de
  outra clínica. Mitigação definida: testes de isolamento entre clínicas na
  suíte de testes e revisão obrigatória de qualquer uso desses mecanismos.
- A separação física deixa de existir, aumentando o peso dos dados sensíveis
  gravados em texto claro — mitigado pela criptografia de campo do
  [ADR-008](ADR-008-criptografia-de-campo-para-cpf-e-notas-clinicas.md).
- Observação sem fonte que a explique: a ordem dos commits mostra o escopo
  global (`396964c`, 2022-06-07) entrando dois dias **antes** da migration
  que move as tabelas da clínica para o schema público (`08fab1a`,
  2022-06-09) — a ordem inversa da intuitiva (migration antes do código que
  depende dela). Nenhuma fonte comenta essa sequência; registrado aqui como
  está.

## Evidências

- Commits: `396964c` (2022-06-07, "feat: escopo global de tenant nos
  models"), `08fab1a` (2022-06-09, "feat: tabelas da clínica no schema public
  com tenant_id"), `827b1b7` (2022-06-28, "refactor: remove schema por
  clínica").
- Arquivos: `app/Tenancy/BelongsToTenant.php`,
  `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`.
- Rastros: `docs/postmortems/2022-04-12-deploy-travado.md`,
  `contexto/atas/2022-05-20-reuniao-tenancy.md`.

## Divergência de fontes

A ata de 2022-05-20 registra, como "efeito colateral bem-vindo" citado por
Thiago Fonseca, que a base única provavelmente permitiria depois uma
instância de RDS menor — mas a própria ata deixa explícito: **"Não foi
motivo da escolha; Rafael pediu para não vender a mudança internamente como
economia, porque o motivo é o deploy."**

Em contraste, no Slack `#geral`, em 2023-10-17 — mais de um ano depois —,
Helena Duarte afirma, ao preparar uma apresentação para o conselho: "o custo
de infra caiu bem desde o ano passado, né? a unificação do banco foi pra
economizar no RDS", e Thiago Fonseca confirma: "sim, a conta caiu bastante
depois disso".

Esta ADR adota a motivação registrada na ata de 2022-05-20 (o deploy, não o
custo) como o motivo da decisão, por ser fonte primária e contemporânea à
própria decisão, escrita por quem a tomou. A fala de Helena é posterior
(17 meses depois), dirigida a uma audiência externa (o conselho), e tem a
marca de uma reconstrução de memória simplificada para fins de apresentação —
não foi registrada como motivo no momento da escolha, e a própria ata
antecipa e rejeita explicitamente essa leitura.

## Relacionamentos

- **Supersedes** [ADR-002 — Isolamento multi-tenant por schema por clínica](ADR-002-isolamento-multi-tenant-por-schema-por-clinica.md).
- **Depends on** [ADR-008 — Criptografia de campo para `cpf` e `notas_clinicas`](ADR-008-criptografia-de-campo-para-cpf-e-notas-clinicas.md).
