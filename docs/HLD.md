# HLD — Horalis (estado atual)

> Retrato do sistema no HEAD do repositório, conferido no código. Decisões
> que já foram substituídas (ex.: schema por clínica, busca com Scout) não
> aparecem aqui como vigentes — ver [docs/adrs/README.md](adrs/README.md)
> para o histórico completo, incluindo o que foi descartado e por quê.

## 1. Objetivo técnico

O Horalis é um SaaS de agendamento para clínicas, em produção desde 2019,
hoje com centenas de clínicas ativas (o Slack `#geral` registra 900 clínicas
em 2025-02-03). Atende três públicos: a recepção e os profissionais das
clínicas, pelo painel web; o paciente, por um app mobile que consome a API
(o app em si não está neste repositório); e todos os pacientes, por
lembretes automáticos de consulta via WhatsApp/SMS.

## 2. Arquitetura geral

Monólito em PHP 8.2 com Laravel 10
([ADR-001](adrs/ADR-001-monolito-php-laravel-com-blade.md)), com dois pontos
de entrada HTTP sobre a mesma base de código:

- **Painel** (`routes/web.php`): Blade, autenticação por sessão.
- **API REST** (`routes/api.php`, prefixo `/api/v1`): autenticação via
  Sanctum, consumida pelo app do paciente
  ([ADR-005](adrs/ADR-005-api-rest-versionada-na-url-com-sanctum.md)).

Infraestrutura em AWS
([ADR-006](adrs/ADR-006-migracao-de-infraestrutura-vps-para-aws.md)): RDS
(Postgres gerenciado), ElastiCache (Redis gerenciado), múltiplas instâncias
da aplicação atrás de um load balancer, um container de worker dedicado para
filas e um container de scheduler dedicado para o cron (`schedule:work`).

```
Navegador (painel) --\
                       --> Load Balancer --> nginx --> PHP-FPM (N instâncias) --> Postgres (RDS)
App do paciente (API)-/                                      |        |
                                                               |        +--> Redis (ElastiCache): sessão, filas
                                                               +--> S3: anexos

scheduler (schedule:work) --> enfileira jobs --> Redis (fila "notificacoes") --> worker --> WhatsApp Cloud API / Twilio SMS
```

No ambiente de desenvolvimento (`docker-compose.yml`), os mesmos papéis
existem como containers separados: `app`, `worker`, `scheduler`, `nginx`,
`postgres`, `redis` e `s3` (mock local via `adobe/s3mock`).

## 3. Componentes

- **`app/Http/Controllers`** — dois grupos: controllers do painel (Blade) e
  `Api/V1/*` (JSON). Ambos compartilham os models e a camada de domínio.
- **`app/Models`** — `Agendamento`, `Paciente`, `Profissional`, `Servico`,
  `Disponibilidade`, `Bloqueio`, `Anexo`, `ListaEspera`, `User` e `Tenant`.
  Todos exceto `Tenant` usam a trait `BelongsToTenant`.
- **`app/Tenancy`** — `TenantContext` (guarda o tenant da requisição atual),
  `BelongsToTenant` + `TenantScope` (escopo global de `tenant_id`),
  middleware `IdentificarTenant`
  ([ADR-009](adrs/ADR-009-schema-unico-com-tenant-id-e-escopo-global.md)).
- **`app/Agenda`** — `Disponibilidade`, serviço de domínio que calcula
  horários livres e impede sobreposição de agendamentos do mesmo
  profissional.
- **`app/Anexos`** — `ArmazenamentoAnexos`, upload/download via S3 com URL
  pré-assinada temporária
  ([ADR-007](adrs/ADR-007-anexos-em-s3-e-sessao-em-redis.md)).
- **`app/Criptografia`** — `HashCpf` (HMAC-SHA256), usado junto com os casts
  `encrypted` de `cpf` e `notas_clinicas` em `Paciente` e `Agendamento`
  ([ADR-008](adrs/ADR-008-criptografia-de-campo-para-cpf-e-notas-clinicas.md)).
- **`app/Lembretes`** — interface `CanalLembrete`, implementações
  `WhatsAppCloud` (canal principal) e `SmsTwilio` (fallback), mais
  `LogCanal` (usado em dev/teste); `CanalComFallback` encadeia WhatsApp→SMS;
  `FabricaDeCanais` resolve a implementação pela configuração
  ([ADR-004](adrs/ADR-004-canal-de-lembrete-abstrato-com-sms-via-twilio.md),
  [ADR-010](adrs/ADR-010-whatsapp-via-cloud-api-como-canal-principal.md)).
- **`app/Jobs`** — `EnviarLembreteAgendamento`, despachado na fila
  `notificacoes`
  ([ADR-003](adrs/ADR-003-fila-redis-para-lembretes.md)).
- **`app/Events` / `app/Listeners`** — `AgendamentoStatusAlterado` dispara
  `RegistrarMudancaDeStatus` e `AvisarListaEspera`.
- **`app/Console/Commands`** — `EnfileirarLembretes` (lido pelo scheduler),
  `CriptografarDadosPacientes`, `RelatorioFaltas`.

Observação: a implementação de e-mail como canal de lembrete, introduzida
pela [ADR-004](adrs/ADR-004-canal-de-lembrete-abstrato-com-sms-via-twilio.md)
em 2020, não existe mais no código atual —
`config/lembretes.php` define `canais => ['whatsapp', 'sms']`, sem e-mail.
Nenhuma fonte registra quando ou por que o canal de e-mail foi retirado;
sem ADR própria por não ter rastro associado — ver riscos.

## 4. Fluxo de requisição

**Painel (exemplo: criar agendamento).** Navegador → `nginx` → PHP-FPM →
middleware `auth` (sessão) → middleware `tenant` (`IdentificarTenant`, que
resolve o tenant do usuário logado e popula `TenantContext`) →
`AgendamentoController::store` → `DB::transaction` com `lockForUpdate` sobre
os agendamentos do profissional/horário (evita sobreposição) → grava via
Eloquent (escopo global aplica `tenant_id` automaticamente) → dispara
`AgendamentoStatusAlterado` se aplicável → resposta Blade/redirect.

**API (exemplo: login do paciente).** App → `POST /api/v1/auth/token` →
`AuthController::store` identifica a clínica pelo slug informado, define o
`TenantContext` manualmente (antes de existir usuário autenticado) → valida
e-mail/senha do paciente → `Sanctum::createToken` → token opaco retornado.
Requisições seguintes enviam `Authorization: Bearer <token>`; o middleware
`auth:sanctum` resolve o paciente dono do token, e `tenant` popula o
`TenantContext` a partir dele.

**Lembretes.** `scheduler` roda `lembretes:enfileirar` periodicamente →
seleciona agendamentos nas próximas 24h sem lembrete enviado → despacha um
job `EnviarLembreteAgendamento` por lembrete na fila `notificacoes` → o
`worker` consome o job → `CanalComFallback` tenta WhatsApp Cloud API, cai
para SMS (Twilio) se falhar ou se o paciente não tiver aceitado WhatsApp.

## 5. Modelo de dados

Um único schema Postgres (`public`)
([ADR-009](adrs/ADR-009-schema-unico-com-tenant-id-e-escopo-global.md)).
Tabelas de domínio (`profissionais`, `servicos`, `disponibilidades`,
`bloqueios`, `pacientes`, `agendamentos`, `anexos`, `lista_espera`, `users`)
têm todas uma coluna `tenant_id`, filtrada automaticamente pelo escopo global
da trait `BelongsToTenant`. A tabela `tenants` guarda as clínicas (`nome`,
`slug`, `timezone` — usado para calcular "agora" no fuso de cada clínica).

Campos sensíveis: `pacientes.cpf` e `agendamentos.notas_clinicas` são
criptografados a nível de campo (cast `encrypted`); `pacientes.cpf_hash`
guarda um HMAC-SHA256 do CPF para permitir busca sem decriptar
([ADR-008](adrs/ADR-008-criptografia-de-campo-para-cpf-e-notas-clinicas.md)).

A busca de pacientes por nome é feita diretamente no banco (sem motor de
busca dedicado) — um experimento com Laravel Scout + Meilisearch foi testado
e revertido em 2023 (não é matéria de ADR própria por ter sido revertido;
ver o caso nos candidatos descartados de
[`docs/adrs/README.md`](adrs/README.md#candidatos-avaliados-que-não-pediram-adr)).

## 6. Interfaces públicas

- **API REST** (`/api/v1`, Sanctum): autenticação, horários livres,
  agendamentos (listar, criar, cancelar) — consumida pelo app do paciente.
- **Painel web** (Blade, sessão): agenda, agendamentos, anexos, pacientes,
  profissionais, lista de espera — para recepção e profissionais da clínica.
- **`GET /health`**: retorna `{"status": "ok"}` sempre que o processo PHP
  responde, sem checar dependências (ver riscos).
- **Canais externos consumidos**: WhatsApp Cloud API (Meta) e Twilio (SMS),
  como provedores de saída de lembretes, não como interfaces do Horalis.

## 7. Escalabilidade

A aplicação roda em múltiplas instâncias sem estado local — sessão em Redis
e anexos em S3 são pré-condição direta disso
([ADR-007](adrs/ADR-007-anexos-em-s3-e-sessao-em-redis.md)). O processamento
de lembretes é assíncrono via fila dedicada, dimensionável independente da
aplicação web ([ADR-003](adrs/ADR-003-fila-redis-para-lembretes.md)). A
unificação do schema eliminou o gargalo de deploy que crescia linearmente
com o número de clínicas
([ADR-009](adrs/ADR-009-schema-unico-com-tenant-id-e-escopo-global.md)).

## 8. Segurança

- **Isolamento entre clínicas**: escopo global por `tenant_id`, aplicado a
  toda query Eloquent nos models com `BelongsToTenant`. Consultas que fujam
  desse escopo (SQL cru, `DB::table`, `withoutGlobalScopes`) não são
  protegidas pelo mecanismo — risco já identificado na própria decisão que
  criou esse modelo (ver riscos).
- **Dados sensíveis**: `cpf` e `notas_clinicas` criptografados a nível de
  campo; busca por CPF via hash HMAC, não pelo valor em claro.
- **Autenticação**: sessão padrão do Laravel para o painel; Sanctum (token
  opaco revogável) para a API.
- **Anexos**: nunca públicos — acesso só por URL pré-assinada de curta
  duração.

## 9. Observabilidade

- **Erros**: Sentry (`sentry/sentry-laravel`, `config/sentry.php`,
  integrado em `app/Exceptions/Handler.php`) — mencionado também no
  postmortem de 2022 como parte da infraestrutura de produção.
- **Health check**: `GET /health`, usado pelo load balancer/orquestrador.
- **Logs de job**: lembretes logam falhas de canal
  (`FalhaNoEnvioDoLembrete`); não há métricas ou dashboards além do Sentry
  visíveis no código.

## 10. Riscos

Os três primeiros itens abaixo são **achados de leitura de código durante
esta análise** — não vêm de nenhuma ata, e-mail, Slack ou commit explicativo
em `contexto/`. Estão marcados como tal porque este documento não corrige
nem preenche lacuna de fonte: registra o que o código faz hoje e deixa
explícito que ninguém documentou essa decisão (ou ausência dela) em lugar
nenhum.

- **`lista_espera` não notifica de fato — achado de análise, sem rastro.**
  O listener `AvisarListaEspera` (disparado quando um agendamento muda de
  status) hoje só grava um log ("horário liberado avisado") — não aciona
  `CanalLembrete`. Se a intenção da feature é avisar pacientes na lista de
  espera quando um horário abre, isso não está implementado. Nenhuma fonte
  em `contexto/` discute `lista_espera`; esse gap só apareceu ao ler
  `app/Listeners/AvisarListaEspera.php` durante esta análise.
- **Papel do usuário sem autorização correspondente — achado de análise,
  sem rastro.** `User::papel` distingue `admin`, `recepcao` e
  `profissional`, e existe um helper `ehAdmin()`, mas nenhum controller do
  painel usa esse campo para restringir ações — qualquer usuário autenticado
  de uma clínica tem acesso às mesmas rotas, independente do papel. Também
  não há nenhuma fonte que discuta controle de acesso por papel; encontrado
  ao ler os controllers do painel.
- **Health check superficial — achado de análise, sem rastro.**
  `GET /health` responde `200 ok` sempre que o processo PHP está de pé, sem
  checar conectividade com Postgres, Redis ou S3 — um load balancer pode
  considerar uma instância saudável mesmo com essas dependências
  indisponíveis. Encontrado ao ler `routes/web.php`; nenhuma fonte comenta o
  health check.
- **Canal de e-mail desativado sem rastro.** `config/lembretes.php` não
  inclui mais `email` entre os canais, mas nenhuma fonte (ata, Slack, commit
  com mensagem explicativa) registra essa remoção — apenas o estado atual do
  código. Não virou ADR por não ter nenhum rastro de decisão por trás.
- **Escopo global contornável.** Qualquer código futuro que use SQL cru,
  `DB::table` ou `withoutGlobalScopes` escapa do isolamento por `tenant_id` —
  risco nomeado explicitamente na ata que decidiu esse modelo (ver
  [ADR-009](adrs/ADR-009-schema-unico-com-tenant-id-e-escopo-global.md)),
  mitigado só por revisão de código, sem barreira estrutural.
- **`link_teleconsulta` sem decisão registrada.** O campo existe em
  `agendamentos` e é usado no texto do lembrete, mas não há nenhuma fonte
  (ata, Slack, e-mail) que explique quando ou por que a teleconsulta foi
  adicionada — provável lacuna de exportação do `contexto/`, não
  necessariamente ausência real de decisão.
