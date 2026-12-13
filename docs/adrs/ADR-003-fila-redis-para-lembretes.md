# ADR-003: Fila Redis dedicada para lembretes (vs. driver `database` / SQS)

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado

## Contexto

Pacientes passaram a receber o lembrete de consulta duas ou três vezes. O
comando síncrono `lembretes:enviar`, agendado no cron a cada 10 minutos,
passou a levar 14 minutos para rodar (o envio de e-mail era síncrono, uma
conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde) — como o
intervalo de execução era menor que o tempo de execução, duas rodadas do
comando chegavam a pegar os mesmos agendamentos. Juliana Prado: "quando eu
escrevi isso eram 3 clínicas e rodava em 20 segundos".

## Opções consideradas

- **Driver `database`** — descartada. Rafael Lima: "o worker fica fazendo
  polling e lock na tabela `jobs` o tempo todo, isso pesaria no Postgres, que
  já fica apertado na VPS de tarde"; havia ainda dúvida sobre em qual schema
  essa tabela ficaria, dado o isolamento por schema então vigente
  ([ADR-002](ADR-002-isolamento-multi-tenant-por-schema-por-clinica.md)).
- **SQS** — descartada. Juliana: "sqs seria legal mas a gente nem tá na aws".
  Rafael: "não vou abrir conta na aws só pra ter fila. se um dia a gente for
  pra lá a gente revê" (o que viria a acontecer em 2021, ver
  [ADR-006](ADR-006-migracao-de-infraestrutura-vps-para-aws.md)).
- **Redis + worker dedicado** — escolhida. "sobe um container de redis na VPS
  e roda o worker num container separado."

## Decisão

Fila Redis com worker dedicado em container próprio. O comando antes síncrono
vira `lembretes:enfileirar`: só seleciona o que precisa sair e despacha um job
`EnviarLembreteAgendamento` por lembrete, numa fila `notificacoes` separada da
`default`. Um lock no cache por agendamento evita despachar o mesmo lembrete
duas vezes se o worker atrasar.

## Consequências

### Positivas

- Duplicidade resolvida — confirmado no canal em 2020-02-18: "nenhuma
  reclamação de duplicado desde ontem".
- O comando de enfileirar passou a rodar em segundos (Juliana: "o enfileirar
  tá rodando em 3 segundos agora"), independente do tempo de envio real.

### Negativas

- Nova peça de infraestrutura a operar (container Redis + worker +
  supervisor), e um ponto de falha adicional se o Redis ou o worker caírem —
  problema que voltaria a aparecer anos depois com timeouts do provedor de
  SMS (ver `app/Jobs/EnviarLembreteAgendamento.php`, ajustado em 2024-03-12).

## Evidências

- Commits: `e4cf1d5` (2020-02-12, "redis e worker no docker-compose"),
  `8142e75` (2020-02-27, "evita lembrete duplicado na fila").
- Arquivo: `app/Console/Commands/EnfileirarLembretes.php`.
- Rastro: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18).
