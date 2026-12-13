# Rascunho — mapeamento inicial de decisões (não é ADR)

> Artefato intermediário (permitido pelo enunciado: "Artefatos intermediários, como
> mapeamentos e rascunhos, podem ficar dentro de `docs/adrs/`"). Não segue o padrão
> `ADR-NNN-titulo-em-kebab-case.md`, portanto não é avaliado como ADR. Serve de
> ponto de partida para escrever as ADRs de verdade.

Levantamento feito em 2026-12-10, cruzando `contexto/`, `docs/ARQUITETURA.md`,
`docs/postmortems/` e `git log` do fork completo.

## Candidatas a ADR (ordem cronológica)

| # | Decisão | Rastro | Commit(s) a citar | Observação |
|---|---|---|---|---|
| 1 | Monólito PHP/Laravel + Blade (vs. Node + SPA React) | `contexto/atas/2019-04-02-kickoff-tecnico.md` | `c5c258b` | — |
| 2 | Isolamento por **schema por clínica** (vs. coluna `clinica_id`) | `contexto/atas/2019-04-02-kickoff-tecnico.md` | `7a4da6a`, `797ec44` | **Superseded by #10** |
| 3 | Lembretes em **fila** (Redis + worker dedicado), descartando driver `database` e SQS | `contexto/slack/arquitetura.md` (2020-02-11/12) | `e4cf1d5`, `8142e75` | — |
| 4 | Interface `CanalLembrete` + **SMS** (Twilio) em vez de só e-mail | `contexto/slack/arquitetura.md` (2020-03-10) | `850b301`, `8aad430` | **depends on / relates to #12** (WhatsApp reaproveita a interface) |
| 5 | API REST **versionada na URL** (`/api/v1`) para o app do paciente | `contexto/slack/arquitetura.md` (2021-02-17) | `4381c6b` | Pode ficar junto com #6 ou separada — decidir ao escrever |
| 6 | **Sanctum** (token opaco) em vez de JWT (tymon/jwt-auth) para auth do app | `contexto/slack/arquitetura.md` (2021-02-17) | `4381c6b`, `e75f608` | — |
| 7 | Anexos para **S3** + sessão para **Redis** (2ª instância expôs storage/sessão local) | `contexto/slack/arquitetura.md` (2021-08-10 a 19) | `72295a3`, `1eec607`, `220dd2e`, `4e96d46` | Avaliar se vira 1 ADR (mesmo incidente) ou 2 (tecnologias diferentes) |
| 8 | Migração **VPS → AWS** (RDS, ElastiCache, 2ª instância + balanceador) | `contexto/slack/arquitetura.md` (2021-06-07) — só menção factual, sem discussão registrada | `69b2887` (prep, 2021-05-11), `cad4e26` (cutover/cleanup, 2021-06-08), `d93c79b` (2021-06-15), `3f8c39d` (2021-06-22) | Evidência de commit **resolvida** (ver verificação abaixo); ainda **`Needs Input`** no motivo/alternativas — nenhuma fonte registra a discussão que levou à decisão |
| 9 | **Criptografia de campo** (`cpf`, `notas_clinicas`) + `cpf_hash` para busca | `contexto/emails/2022-05-03-dpo-criptografia.md` + `contexto/atas/2022-05-20-reuniao-tenancy.md` | `1be1d22`, `98ff77d`, `1896d92` | **depends on** — precondição para #10 |
| 10 | **Schema único + `tenant_id`** (substitui #2) | `docs/postmortems/2022-04-12-deploy-travado.md` + `contexto/atas/2022-05-20-reuniao-tenancy.md` | `08fab1a`, `396964c`, `827b1b7` | **Supersedes #2**; tem **divergência de fonte registrada** (ver abaixo) |
| 11 | Busca com Scout + Meilisearch — testada e **revertida** | `contexto/slack/geral.md` (2023-05-09 a 06-06) | `a08461f`, `0494bd3`, `8629f57` (feature, em 3 commits) revertidos por `a9de541`, `307e564`, `c99efbb` | Status **Rejected** — bom exemplo concreto desse status; confirmados os "três reverts na main" citados no Slack |
| 12 | **WhatsApp** (Cloud API direta da Meta) como canal principal, SMS fallback | `contexto/slack/geral.md` (2023-09-12) | `174d1ba`, `e1dc55f`, `16d93d2` | **depends on / relates to #4** |

12 candidatas — dentro da faixa 8-16 pedida, com folga para fundir ou descartar
alguma no momento de escrever (ex.: decidir se #5/#6 e #7 ficam cada uma como uma
ADR ou se alguma junta duas decisões correlatas).

## Proposta, decisão e implementação (detalhe por decisão)

> Preparação pra escrever "Opções consideradas"/"Decisão" de cada ADR com autoria
> correta. "Implementado por" é resumo de prep, não citação formal — a ADR de
> verdade cita hash+arquivo, não nome de pessoa como evidência.

1. **Monólito PHP/Laravel+Blade** — proposta de Rafael e Juliana (dominavam a stack);
   alternativa Node+React nem teve proponente formal, só foi descartada no mesmo
   encontro. Decisão formalizada na reunião com Helena (CEO) presidindo. Implementado
   por Rafael (projeto inicial, `c5c258b`).
2. **Schema por clínica** — origem é a orientação do Dr. Otávio (advogado) repassada
   por Helena; desenho técnico (schema + middleware + `tenants:migrate`) é de Rafael.
   Implementado por Rafael (`7a4da6a`, `797ec44`).
3. **Fila para lembretes** — Marcos levanta o problema (duplicidade) e as opções
   (database/redis/sqs); Rafael descarta database (lock no Postgres) e SQS (não
   estavam na AWS); Juliana concorda com Redis. Decisão de Rafael. Implementado por
   Marcos (`e4cf1d5`, `8142e75`).
4. **`CanalLembrete` + SMS (Twilio)** — demanda trazida por Helena (feedback das
   clínicas); abstração + escolha do Twilio propostas por Rafael. Decisão de Rafael.
   Implementado por Rafael (interface) e Marcos (Twilio) — `850b301`, `8aad430`.
5. **API REST versionada na URL** — proposta de Beatriz (vs. versão no header,
   sugerida por Marcos). Decisão de Rafael. Implementado por Beatriz.
6. **Sanctum em vez de JWT** — Beatriz propôs JWT inicialmente; Juliana aponta o
   problema de revogação; Rafael propõe Sanctum; Beatriz concorda. Decisão conjunta
   Rafael/Beatriz. Implementado por Beatriz (`4381c6b`, `e75f608`).
7. **Anexos→S3 + sessão→Redis** — bug reportado por Marcos (anexo sumindo, usuário
   deslogado), diagnosticado por Juliana (storage/sessão local não compartilhados
   entre instâncias). Solução proposta por Rafael. Implementado por Thiago
   (bucket/role/disco S3) e Juliana (código de upload/download) — `72295a3`,
   `1eec607`, `220dd2e`, `4e96d46`.
8. **Migração VPS→AWS** — sem proposta/decisão registrada em nenhum rastro; só a
   confirmação factual do Thiago em 2021-06-07 de que "terminou na sexta". Quem
   decidiu e por quê fica **Needs Input**.
9. **Criptografia de campo + hash de CPF** — especificação técnica vem da Paula
   Mendes (DPO externa) por e-mail; Rafael aceita formalmente na resposta. Implementado
   por Juliana (`1be1d22`, `98ff77d`, `1896d92`).
10. **Schema único + `tenant_id`** — quatro opções propostas na reunião: Juliana
    (paralelizar migrations, descartada), Thiago (banco por clínica, descartada),
    Beatriz (RLS, descartada), Rafael+Marcos (`tenant_id` + escopo global, **escolhida**).
    Decisão do grupo todo, registrada por Marcos. Implementado por Rafael (trait +
    middleware), Marcos (migrations) e Beatriz (API/jobs) — `396964c`, `08fab1a`,
    `827b1b7`.
11. **Scout+Meilisearch (revertida)** — proposta de Marcos e Thiago; Rafael autoriza
    teste de 2 semanas; decisão de reverter é coletiva, com base nos números trazidos
    por Marcos. Implementado e depois revertido por Marcos — `a08461f` ... `c99efbb`.
12. **WhatsApp (Cloud API direta) principal, SMS fallback** — decisão anunciada por
    Rafael já fechada (Cloud API direta vs. 2 BSPs avaliados e descartados por custo +
    mais um intermediário de dados — justificativa dada depois, a pergunta de Thiago).
    Implementado por Marcos — `174d1ba`, `e1dc55f`, `16d93d2`.

## Divergência de fonte já identificada (decisão #10)

- **Ata 2022-05-20**: Thiago cita, como efeito colateral bem-vindo, que a base
  única provavelmente permitiria uma instância de RDS menor — mas a ata registra
  explicitamente: *"**Não foi motivo da escolha**; Rafael pediu para não vender a
  mudança internamente como economia, porque o motivo é o deploy."*
- **`contexto/slack/geral.md`, 2023-10-17**: Helena afirma para o conselho que
  *"a unificação do banco foi pra economizar no RDS"*, e Thiago confirma.
- A ADR #10 deve registrar essa divergência e justificar que a ata (fonte
  primária, contemporânea à decisão) prevalece sobre a fala posterior da Helena
  (reconstrução de memória para uma apresentação, não registrada como motivo no
  momento da decisão).

## Candidatas a "não pediu ADR" (preciso de ≥4 no índice)

- Troca de formatador `php-cs-fixer` → **Pint** (2023-01-10, `#geral`) — ferramenta de
  estilo, não afeta construção/integração do sistema. Falha o "E" de **estrutural**.
- Hotfix do **bug de timezone UTC** nos lembretes (2022-11-08, `#geral`) — correção
  de bug, explicitamente fora de escopo do desafio, não decisão arquitetural.
- Os **5 upgrades sucessivos de versão do Laravel** (5→6→8→9→10: `5f57d55`,
  `2069974`, `9cae2ef`, `40d1dc9`) — manutenção de dependência rotineira, sem
  mudança de contrato ("a api não mudou nada pra fora"). Falha o "E" de **evidente**
  (ninguém vai precisar entender "por que" no sentido arquitetural — é só manter
  atualizado).
- Convenção de nome de branch (`feat/`/`fix/`, 2021-07-14) — nunca foi de fato
  seguida ("mas ninguém segue muito"). Falha o "E" de **estável**.

## Exploração do HEAD já feita (2026-12-12)

- `app/` (Agenda, Anexos, Criptografia, Lembretes, Tenancy, Http/Controllers,
  Http/Middleware, Models, Jobs, Console/Commands), `routes/web.php` e
  `routes/api.php`, `docker-compose.yml`, `.env.example`, `config/filesystems.php`,
  `config/lembretes.php`, todas as migrations e todos os models — lidos e
  confirmados batendo com os rastros (tenancy, lembretes/canais, criptografia,
  S3/Redis).
- Dois achados sem rastro em `contexto/`: `link_teleconsulta` (migration
  2020-03-24, campo simples, sem decisão arquitetural por trás) e `lista_espera`
  (feature inteira, migration 2023-08-08, orientada a evento — `AvisarListaEspera`
  ouve `AgendamentoStatusAlterado`, mas só loga, não dispara `CanalLembrete` de
  verdade — observação pro HLD, não ADR).
- Confirmado: `users.tenant_id` existe desde a migration de criação (não é
  retrofit de 2022) porque `users` sempre viveu no schema `public` (compartilhado),
  conforme `docs/ARQUITETURA.md` de 2019 — só o *scoping* (trait/global scope) é
  novo de 2022.

## Verificação de hashes/datas (2026-12-13)

Rodado `git show --stat --date=short` em todos os commits citados acima. Tudo
bateu (autor, data, arquivos coerentes com a decisão) — nenhuma correção de
hash necessária. Dois achados relevantes saíram dessa checagem:

- **#5 e #6 nascem no mesmo commit** (`4381c6b`, 2021-03-02, "feat(api): instala
  sanctum" — já inclui o `Route::prefix('v1')->group(...)` em `routes/api.php`).
  Reforça a ideia de fundir as duas em **uma ADR só**: na prática foram decididas
  e implementadas como uma coisa única, não duas decisões independentes. A
  discussão no Slack é de 2021-02-17, ~2 semanas antes do commit — gap normal
  entre decisão e implementação, não é divergência.
- **#10 tem uma ordem de commits intrigante**: `396964c` (escopo global de
  tenant nos models) é de **2022-06-07**, dois dias **antes** de `08fab1a`
  (migração que move as tabelas para o schema `public` com `tenant_id`), de
  **2022-06-09**. Isso é o inverso do que se esperaria (migração antes do código
  que depende dela) — vale citar como observação de risco na ADR (ou no HLD),
  não necessariamente como problema a resolver agora; pode ter sido code
  deployado atrás de feature flag ou simplesmente First até a migration rodar
  em produção. Não vou especular o motivo sem fonte — fica como nota, não como
  afirmação.
- **#8 (VPS→AWS) ganhou evidência de commit**, que antes não tinha nenhuma: `git
  log --all -i --grep` por termos de infra (aws/rds/elasticache/balanceador)
  achou `69b2887` (2021-05-11, "configuração para rodar atrás do load balancer"
  — prep), `cad4e26` (2021-06-08, "remove script de deploy da vps" — um dia
  depois da menção no Slack de 2021-06-07, forte candidato a marcar o cutover),
  `d93c79b` (2021-06-15, scheduler em container próprio) e `3f8c39d` (2021-06-22,
  rota de health check — provável para o balanceador). Resolve a lacuna de
  evidência de commit; o motivo/alternativas avaliadas continua **sem fonte
  nenhuma** (nem ata, nem Slack, nem e-mail) — mantém-se `Needs Input` nesse
  aspecto.
- **#11 tinha uma faixa resumida** (`a08461f ... c99efbb`); o log completo
  mostra 3 commits de feature (`a08461f`, `0494bd3`, `8629f57`) cada um revertido
  por outro (`a9de541`, `307e564`, `c99efbb`) — bate exatamente com "três
  reverts na main" do Slack.

## Ainda não feito (fica para a próxima sessão)

- Decidir o particionamento exato de #5/#6 (evidência de commit único aponta
  para fundir em uma ADR) e #7 (uma ADR ou duas).
- Ler os Controllers restantes do painel Blade (`PacienteController`,
  `ProfissionalController`, `ListaEsperaController`, `Auth/LoginController`) —
  opcional, só se precisar de mais contexto pro HLD/C4.
- Escrever as ADRs de verdade (`docs/adrs/ADR-NNN-*.md`), o índice com Mermaid
  e timeline, `docs/HLD.md`, os `.puml` do C4 e o `README.md` final.
