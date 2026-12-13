# ADR-010: Busca de pacientes com Laravel Scout + Meilisearch (testada e revertida)

- **Status:** Rejected
- **Data:** 2023-05-09
- **Decisores:** Marcos Teixeira e Thiago Fonseca (proposta); Rafael Lima (autoriza o teste); decisão de reverter é coletiva

## Contexto

Clínicas grandes reclamavam que a busca de pacientes por nome não tolerava
erro de digitação nem falta de acentuação — a busca por "Joao Sauza" não
encontrava "João Souza". Marcos Teixeira e Thiago Fonseca propuseram testar
Laravel Scout com Meilisearch.

## Opções consideradas

Nenhuma alternativa foi proposta como concorrente formal — o time foi direto
para um experimento com prazo e critério de corte definidos de antemão por
Rafael Lima: "ok, mas é teste. duas semanas e a gente decide."

## Decisão

Testar Laravel Scout com Meilisearch (container próprio ao lado do worker)
por duas semanas, indexando a busca de pacientes por nome no painel.

Resultado do teste (2023-06-06, Marcos Teixeira): **"não compensou"** — o
Meilisearch é mais um serviço a manter (índice, reindexação quando falha,
backup, alerta — um problema real ocorreu em 2023-05-24, quando o índice de
uma clínica ficou desatualizado após o Meilisearch reiniciar de madrugada), e
no volume então atual (a maior clínica com cerca de 30 mil pacientes) a
diferença de qualidade de busca foi pequena frente à busca simples no banco.
Decisão final: reverter. Rafael Lima: "tranquilo, era pra isso que servia o
teste. pode reverter."

## Consequências

### Positivas

- O time evitou manter um serviço adicional sem ganho proporcional no volume
  de dados da época.
- O experimento com prazo e critério de corte definidos de antemão funcionou
  como pretendido — a decisão de reverter não foi uma surpresa nem um
  fracasso de processo.

### Negativas

- O problema original (busca sem tolerância a erro de digitação ou acento)
  não foi resolvido, apenas adiado: "se precisar dá pra melhorar o filtro por
  nome" (Thiago Fonseca, sem solução concreta proposta).

## Evidências

- Commits de feature: `a08461f` (2023-05-16, "feat: busca de pacientes com
  scout (poc)"), `0494bd3` ("chore: meilisearch no compose"), `8629f57`
  ("feat: indexa pacientes no meilisearch").
- Commits de reversão (2023-06-06): `a9de541`, `307e564`, `c99efbb`
  ("Revert ..." dos três commits acima).
- Arquivo: `config/scout.php` (existiu entre esses commits; removido no
  revert — path ainda presente no histórico da `main`).
- Rastro: `contexto/slack/geral.md` (2023-05-09 a 2023-06-07).
