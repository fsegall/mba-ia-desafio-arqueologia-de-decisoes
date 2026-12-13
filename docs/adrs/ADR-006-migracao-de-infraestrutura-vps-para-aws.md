# ADR-006: Migração de infraestrutura — VPS para AWS

- **Status:** Accepted
- **Data:** 2021-05-11
- **Decisores:** Needs Input — nenhuma fonte registra quem tomou a decisão

## Contexto

Desde o kickoff de 2019, o Horalis rodava numa única VPS (nginx, PHP-FPM,
Postgres e o cron, tudo no mesmo servidor, contratada por Rafael Lima). A
única fonte narrativa disponível sobre a migração é um anúncio factual de
Rafael no canal `#arquitetura`, já com a migração concluída: "pessoal... pra
registrar aqui: a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache,
aplicação e worker rodando lá. a VPS desliga dia 30" (2021-06-07). Não há
registro de quando a decisão foi tomada, por quem, nem por quê.

## Opções consideradas

**Needs Input** — nenhuma fonte registra alternativas avaliadas (outro
provedor cloud, continuar expandindo a capacidade da VPS, etc.) nem a
discussão que levou à escolha da AWS especificamente.

## Decisão

Migrar a infraestrutura de produção da VPS única para a AWS: RDS (Postgres
gerenciado), ElastiCache (Redis gerenciado), aplicação e worker rodando na
AWS, atrás de um balanceador de carga, com suporte a mais de uma instância da
aplicação.

## Consequências

### Positivas

- Passou a ser possível rodar múltiplas instâncias da aplicação atrás de um
  balanceador — pré-condição direta para o incidente e a correção registrados
  em [ADR-007](ADR-007-anexos-em-s3-e-sessao-em-redis.md).
- Serviços gerenciados (RDS, ElastiCache) retiram backup e patch de banco/cache
  da operação manual que a VPS exigia.

(Estas consequências são inferidas do que a infraestrutura resultante
permitiu, não do que as fontes registram como motivação da escolha.)

### Negativas

**Needs Input** — nenhuma fonte discute custo, trade-offs avaliados, ou se
algum problema concreto na VPS motivou a migração além do crescimento do
negócio.

## Evidências

- Commits: `69b2887` (2021-05-11, "chore: configuração para rodar atrás do
  load balancer"), `cad4e26` (2021-06-08, "chore: remove script de deploy da
  vps" — um dia após o anúncio no Slack).
- Arquivo: `docker-compose.yml`.
- Rastro: `contexto/slack/arquitetura.md` (2021-06-07) — menção factual
  posterior à conclusão da migração, sem registro da decisão em si.

## Needs Input

- **Motivo da escolha da AWS** (vs. outro provedor cloud, ou simplesmente
  mais capacidade na VPS) — nenhuma fonte registra essa discussão.
- **Quem decidiu e quando** — a única fonte é um anúncio posterior à migração
  já concluída.
- **Alternativas avaliadas** — não há registro de nenhuma.

## Relacionamentos

- **Relates to** [ADR-007 — Anexos em S3 e sessão em Redis](ADR-007-anexos-em-s3-e-sessao-em-redis.md)
  (a 2ª instância habilitada por esta migração é o gatilho direto daquela
  decisão).
