# ADRs do Horalis — índice

Este diretório reconstrói, a partir do código, do histórico do git e dos
rastros disponíveis em `contexto/`, `docs/ARQUITETURA.md` e
`docs/postmortems/`, as decisões arquiteturais da Horalis entre 2019 e 2023.
Um rascunho de trabalho intermediário (levantamento inicial, cruzamento de
fontes, verificação de hashes) fica em `mapeamento-decisoes-rascunho.md`,
neste mesmo diretório — não é uma ADR e não segue o padrão de nome avaliado
como tal.

## Linha do tempo

| # | Título | Status | Data | Link |
|---|---|---|---|---|
| 001 | Monólito PHP/Laravel com Blade (vs. Node + SPA React) | Accepted | 2019-04-02 | [ADR-001](ADR-001-monolito-php-laravel-com-blade.md) |
| 002 | Isolamento multi-tenant por schema por clínica | Superseded | 2019-04-02 | [ADR-002](ADR-002-isolamento-multi-tenant-por-schema-por-clinica.md) |
| 003 | Fila Redis dedicada para lembretes | Accepted | 2020-02-12 | [ADR-003](ADR-003-fila-redis-para-lembretes.md) |
| 004 | Interface `CanalLembrete` com SMS via Twilio | Accepted | 2020-03-10 | [ADR-004](ADR-004-canal-de-lembrete-abstrato-com-sms-via-twilio.md) |
| 005 | API REST versionada na URL, com autenticação via Sanctum | Accepted | 2021-02-17 | [ADR-005](ADR-005-api-rest-versionada-na-url-com-sanctum.md) |
| 006 | Migração de infraestrutura: VPS para AWS | Accepted | 2021-05-11 | [ADR-006](ADR-006-migracao-de-infraestrutura-vps-para-aws.md) |
| 007 | Anexos em S3 e sessão em Redis | Accepted | 2021-08-10 | [ADR-007](ADR-007-anexos-em-s3-e-sessao-em-redis.md) |
| 008 | Criptografia de campo para `cpf` e `notas_clinicas` | Accepted | 2022-05-04 | [ADR-008](ADR-008-criptografia-de-campo-para-cpf-e-notas-clinicas.md) |
| 009 | Schema único com `tenant_id` e escopo global | Accepted | 2022-05-20 | [ADR-009](ADR-009-schema-unico-com-tenant-id-e-escopo-global.md) |
| 010 | WhatsApp via Cloud API como canal principal | Accepted | 2023-09-12 | [ADR-010](ADR-010-whatsapp-via-cloud-api-como-canal-principal.md) |

## Grafo de relações

```mermaid
flowchart TD
    ADR001["ADR-001<br/>Monólito PHP/Laravel"]
    ADR002["ADR-002<br/>Schema por clínica<br/>(Superseded)"]
    ADR003["ADR-003<br/>Fila Redis"]
    ADR004["ADR-004<br/>CanalLembrete + SMS"]
    ADR005["ADR-005<br/>API versionada + Sanctum"]
    ADR006["ADR-006<br/>VPS → AWS"]
    ADR007["ADR-007<br/>Anexos S3 + sessão Redis"]
    ADR008["ADR-008<br/>Criptografia de campo"]
    ADR009["ADR-009<br/>Schema único + tenant_id"]
    ADR010["ADR-010<br/>WhatsApp Cloud API"]

    ADR009 -- supersedes --> ADR002
    ADR009 -- depends on --> ADR008
    ADR007 -- depends on --> ADR006
    ADR010 -- amends --> ADR004
```

Cada seta corresponde a uma relação declarada nos metadados das duas ADRs do
par (`Relacionamentos`, na própria ADR). Nenhuma seta aqui deixa de existir
nos metadados, e nenhuma relação declarada nos metadados ficou de fora do
diagrama.

## Candidatos avaliados que não pediram ADR

Pela regra dos 3 Es (a decisão precisa ser **estrutural**, **evidente** e
**estável** para justificar uma ADR), os cinco casos abaixo foram
identificados no histórico e descartados como candidatos:

- **Busca de pacientes com Laravel Scout + Meilisearch — testada e
  revertida** (2023-05-09 a 2023-06-06). Evidência: commits de feature
  `a08461f` ("feat: busca de pacientes com scout (poc)"), `0494bd3` ("chore:
  meilisearch no compose"), `8629f57` ("feat: indexa pacientes no
  meilisearch"), revertidos individualmente por `a9de541`, `307e564`,
  `c99efbb` (2023-06-06); rastro `contexto/slack/geral.md` (2023-05-09 a
  2023-06-07, Rafael Lima define de antemão "ok, mas é teste. duas semanas e
  a gente decide.", e depois do teste, "não compensou" — Meilisearch exigia
  manutenção própria, inclusive um incidente real de índice desatualizado em
  2023-05-24, sem ganho proporcional de qualidade de busca no volume então
  atual). **Falha o "E" de estável**: foi um experimento com prazo e
  critério de corte definidos antes de começar, testado por duas semanas e
  revertido por decisão coletiva — não chegou a moldar de forma duradoura o
  sistema; o código atual não tem rastro de Scout/Meilisearch (ver
  [ADR-009](ADR-009-schema-unico-com-tenant-id-e-escopo-global.md) e
  `docs/HLD.md` para como a busca de pacientes é feita hoje, direto no
  banco).

- **Troca do formatador de código: `php-cs-fixer` → Pint** (2023-01-10).
  Evidência: commits `d179407` ("chore: troca php-cs-fixer pelo pint") e
  `97ab0bf` ("style: aplica o pint em todo o código", ~120 arquivos); rastro
  `contexto/slack/geral.md` (2023-01-10, Marcos Teixeira avisa o time e pede
  rebase coletivo por causa do commit de formatação). **Falha o "E" de
  estrutural**: é uma troca de ferramenta de estilo, não afeta a construção
  nem a integração do sistema — nenhum comportamento observável muda.

- **Hotfix do bug de timezone UTC nos lembretes** (2022-11-08). Evidência:
  commit `81c9949` ("fix: lembretes saindo 3h adiantados"); rastro
  `contexto/slack/geral.md` (2022-11-08, Juliana Prado diagnostica e corrige
  no mesmo dia). **Fora de escopo por ser correção de bug**, não decisão
  arquitetural — a comparação de horário em UTC nunca foi uma escolha
  deliberada, foi um defeito introduzido na reescrita do comando de lembretes
  durante a unificação de junho de 2022 ([ADR-009](ADR-009-schema-unico-com-tenant-id-e-escopo-global.md)).

- **Upgrades sucessivos de versão do Laravel** (5.8 → 6 → 8 → 9 → 10, pulando
  a versão 7). Evidência: commits `5f57d55` (2019-12-10, Laravel 6),
  `2069974` (2021-01-12, Laravel 8), `9cae2ef` (2022-09-13, Laravel 9),
  `40d1dc9` (2023-07-11, Laravel 10); rastro `contexto/slack/arquitetura.md`
  (2023-07-05, Beatriz Nogueira pergunta se a API mudou algo "pra fora",
  Rafael Lima confirma que não, "só dependência"). **Falha o "E" de
  evidente**: é manutenção rotineira de dependência, sem mudança de contrato
  observável para quem consome o sistema — ninguém vai precisar entender "por
  que" nesse sentido arquitetural, só que a versão foi mantida atualizada.

- **Convenção de nome de branch** (`feat/`/`fix/`, 2021-07-14). Evidência:
  rastro `contexto/slack/arquitetura.md` (2021-07-14, Thiago Fonseca pergunta
  a convenção, Marcos Teixeira responde "feat/ e fix/. mas ninguém segue
  muito kkk"). **Falha o "E" de estável**: a própria fonte admite que a
  convenção nunca foi seguida de fato pela maioria do time — não é uma
  decisão que moldou o sistema, é uma intenção que não pegou.
