# ADR-005: API REST versionada na URL, com autenticação via Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado, Marcos Teixeira

> Esta ADR trata duas decisões de design (estratégia de versionamento da API e
> mecanismo de autenticação) como uma única entrada porque foram discutidas na
> mesma conversa, decididas no mesmo dia e entregues no mesmo commit — ver
> Evidências. Não são independentes: a estratégia de versionamento define o
> contrato que a autenticação precisa respeitar desde o primeiro request.

## Contexto

O Horalis ia ganhar um app para o paciente (ver horários livres, marcar,
visualizar agendamentos, cancelar). Até então a única interface do sistema
era o painel em Blade; era preciso expor uma API dentro do mesmo monólito
(ver [ADR-001](ADR-001-monolito-php-laravel-com-blade.md)), em
`routes/api.php`.

## Opções consideradas

**Versionamento:**

- **Versão no header HTTP** — sugerida por Marcos Teixeira ("versão no header
  não seria mais 'correto'?").
- **Versão na URL (`/api/v1/...`)** — proposta por Beatriz Nogueira, escolhida.
  Justificativa: "mais fácil de enxergar no log e de rotear. e no app é só a
  base url". Motivo de fundo: o app é distribuído em loja e não pode ser
  forçado a atualizar — pacientes ficariam meses com versões antigas
  instaladas, então a API não pode quebrar contrato; uma mudança incompatível
  viraria `/api/v2`, com a `v1` continuando viva até a base de usuários
  atualizar.

**Autenticação:**

- **JWT (`tymon/jwt-auth`)** — proposta inicial de Beatriz Nogueira, de
  experiência em emprego anterior. Descartada: Juliana Prado aponta o
  problema de revogação ("jwt stateless é chato de revogar. paciente perde o
  celular, clínica bloqueia o paciente, como derruba o token?"); a mitigação
  discutida (blacklist em cache, ou token curto com refresh) foi descartada
  por, na prática, reintroduzir o conceito de sessão em cima do JWT.
- **Sanctum (nativo do Laravel)** — proposta por Rafael Lima: "token opaco
  guardado no banco, revogar é apagar a linha". Escolhida; Beatriz concorda:
  "é oficial do laravel, menos uma dependência de terceiro".

## Decisão

API REST em `routes/api.php`, sob o prefixo `/api/v1`, autenticada via
Sanctum com um token opaco por dispositivo. À época, a tabela
`personal_access_tokens` ficava no schema da própria clínica (sob o modelo de
isolamento então vigente,
[ADR-002](ADR-002-isolamento-multi-tenant-por-schema-por-clinica.md)): o app
envia o slug da clínica e o header `X-Clinica` no login, e o middleware ajusta
o `search_path` antes do Sanctum atuar.

## Consequências

### Positivas

- Nenhuma mudança de contrato exigiu `/api/v2` até pelo menos agosto de 2023
  ("o app 3.0 continua usando /api/v1, não precisou de v2" — Slack,
  2023-08-01).
- Revogação de token é trivial (apagar a linha no banco), sem infraestrutura
  adicional de blacklist.

### Negativas

- Acoplamento inicial entre autenticação e o schema-por-clínica então
  vigente (mecanismo de `X-Clinica` + ajuste de `search_path` antes do
  Sanctum) — precisou ser revisitado quando
  [ADR-009](ADR-009-schema-unico-com-tenant-id-e-escopo-global.md) unificou o
  schema em 2022.

## Evidências

- Commits: `4381c6b` (2021-03-02, "feat(api): instala sanctum" — já inclui o
  `Route::prefix('v1')->group(...)` em `routes/api.php`), `e75f608`
  (2021-03-04, "feat(api): login do paciente por token").
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AuthController.php`.
- Rastro: `contexto/slack/arquitetura.md` (2021-02-17 a 2021-03-24).
