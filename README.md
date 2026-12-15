# Arqueologia de Decisões: Horalis

Este repositório reconstrói as decisões arquiteturais da Horalis (2019-2023)
a partir do código, do histórico do git e dos rastros incompletos em
`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. Este README conta
como esse trabalho foi conduzido.

> O enunciado original deste desafio pode ser consultado em
> [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes)
> ou no histórico deste fork, no commit anterior a este README.

## Ferramentas de IA usadas

Só o **Claude Code** (Claude Sonnet 5), numa única sessão de trabalho
contínua. Papel dele ao longo da entrega:

- Ler e cruzar as fontes (`contexto/`, `docs/ARQUITETURA.md`,
  `docs/postmortems/`) contra o histórico do git, com acesso direto ao
  terminal (`git log`, `git show`, `git cat-file`) — nenhuma citação de
  commit ou caminho entrou numa ADR sem ter sido conferida por comando real,
  não por memória do modelo.
- Explorar o código do HEAD (models, migrations, controllers, config,
  `docker-compose.yml`) para o HLD e, na próxima etapa, o C4.
- Redigir o rascunho intermediário, as 10 ADRs, o índice e o HLD — sempre a
  partir de citação explícita de fonte, nunca de inferência apresentada como
  fato.

Quem decidiu o que investigar, em que ordem, e quem conferiu cada afirmação
contra a fonte antes de aceitá-la fui eu — o Claude não teve acesso a nada
que eu não tivesse pedido explicitamente para ler.

## Como organizei a investigação

1. `contexto/LEIA-ME.md` primeiro, como o enunciado recomenda — para calibrar
   que os rastros são fonte, não verdade absoluta.
2. `docs/ARQUITETURA.md` (2019) e `docs/postmortems/2022-04-12-deploy-travado.md`,
   para ter o retrato inicial e o incidente que motivou a maior mudança do
   histórico.
3. As duas atas (`contexto/atas/`) e o e-mail da DPO
   (`contexto/emails/2022-05-03-dpo-criptografia.md`) — as fontes mais ricas
   e mais confiáveis, por serem contemporâneas às decisões.
4. Os dois canais do Slack (`contexto/slack/`) na íntegra.
5. Para cada decisão narrada nas fontes, `git log --oneline --all -i --grep=<palavra-chave>`
   para achar os commits correspondentes — na prática, quase toda decisão
   narrada teve um commit batendo em data e conteúdo.
6. Exploração do código do HEAD — models, migrations, controllers, rotas,
   config, `docker-compose.yml` — para entender o que está vigente hoje
   (necessário pro HLD) e para confirmar ou contestar o que as fontes
   diziam.
7. Um rascunho de trabalho (`docs/adrs/mapeamento-decisoes-rascunho.md`,
   explicitamente não uma ADR) cruzando fontes, commits e autoria antes de
   redigir qualquer ADR de verdade.
8. Verificação de hashes e caminhos de cada citação (`git cat-file -e`,
   `git log main -- <caminho>`) **antes** de redigir — não depois.
9. Decisão de particionamento: quais decisões correlatas viram uma ADR só e
   quais ficam separadas (ver `docs/adrs/mapeamento-decisoes-rascunho.md`).
10. Redação das 10 ADRs, do índice (`docs/adrs/README.md`) e do HLD
    (`docs/HLD.md`), nessa ordem.

### Um exemplo de como a investigação aprofundou por causa de pergunta, não de plano

A investigação do modelo de multi-tenancy não seguiu um roteiro fechado
desde o início. Pedi uma explicação geral de `Tenant` para entender o
conceito; na resposta, o Claude generalizou a trait `BelongsToTenant` como
algo que "todas as entidades de clínica" usam. Perguntei especificamente
sobre essa afirmação — não porque eu já soubesse que estava errada, mas
porque queria confirmar antes de aceitar. Foi essa pergunta que levou à
releitura de `create_users_table` e `create_lista_espera_table` (ver
"Erros da IA" abaixo), e foi isso que deixou claro, por exemplo, por que
`users.tenant_id` existe desde a criação da tabela em vez de ter sido
adicionado no retrofit de 2022 — um detalhe que não estava explícito em
nenhuma fonte e só apareceu por conferência direta do código.

## Prompts usados

Dois exemplos representativos, escritos durante a sessão:

```
A dúvida era sobre esta afirmação: todas as entidades de clínica usam
BelongsToTenant
```

```
Confere os critérios de evidência em todas de uma vez por favor. Vou ler.
```

O primeiro gerou a correção descrita abaixo. O segundo gerou uma verificação
sistemática (todos os 30 hashes e 16 caminhos citados nas 11 ADRs, rodada de
uma vez com `git cat-file -e` e `git log main --oneline -- <caminho>`) que
só existiu porque foi pedida explicitamente — não era algo que o Claude
tivesse proposto fazer sozinho antes de ser instruído.

## Erros da IA que eu percebi

**1. Generalização imprecisa sobre `BelongsToTenant`.** Ao explicar o modelo
de tenancy, o Claude descreveu a trait como usada por "todas as entidades de
clínica", sem qualificar o caso do `User`. Ao questionar essa frase
especificamente, a releitura de
`database/migrations/..._create_users_table.php` e `docs/ARQUITETURA.md`
mostrou que a afirmação técnica se sustentava (`User` de fato usa
`BelongsToTenant`), mas a frase era imprecisa: `users` sempre viveu no
schema compartilhado (`public`), mesmo durante o período de schema por
clínica — é uma tabela de identidade de quem acessa o sistema, não "dado de
clínica" no mesmo sentido que `Agendamento` ou `Paciente`. Correção: a
explicação passou a distinguir a tabela de identidade das tabelas de domínio
da clínica, em vez de tratar as nove tabelas com a trait como uma categoria
homogênea.

**2. Citação de commit comprimida demais para a reversão do Scout +
Meilisearch.** No rascunho inicial, a evidência do caso Scout + Meilisearch
(então redigido como ADR-010; hoje nos candidatos descartados de
[`docs/adrs/README.md`](docs/adrs/README.md#candidatos-avaliados-que-não-pediram-adr)
— ver "Revisão pós-avaliação" abaixo) estava anotada como
`a08461f ... c99efbb (reverts)` — uma faixa abreviada
que sugeria um intervalo contínuo. Ao rodar a verificação sistemática de
hashes (ver prompt acima) e, antes disso, ao re-conferir a janela de datas
com `git log --oneline --since=2023-05-01 --until=2023-06-10 -i --grep="scout\|meilisearch\|busca" --all`,
apareceram seis commits distintos: três de feature (`a08461f`, `0494bd3`,
`8629f57`) e três reverts individuais correspondentes (`a9de541`,
`307e564`, `c99efbb`) — batendo exatamente com a frase do Slack "revertido:
três reverts na main", que a citação comprimida tinha deixado de refletir.
Correção: o rascunho e, na época, a ADR-010 passaram a citar os seis hashes
explicitamente, em vez da faixa abreviada.

## Revisão pós-avaliação (2026-12-15)

Feedback do avaliador: a ADR-010 (Scout + Meilisearch) registrava uma
decisão testada e revertida — não é matéria de ADR, já que a regra dos 3 Es
exige estabilidade, e o experimento foi desenhado desde o início como
reversível (prazo e critério de corte definidos antes de rodar) e de fato
revertido. Além disso, a relação entre a ADR-004 (SMS) e a então ADR-011
(WhatsApp) estava registrada como "Relates to" nos dois lados, quando na
prática a decisão do WhatsApp **emenda** a decisão do SMS (muda o canal
principal de SMS para WhatsApp, com SMS passando a fallback).

Ajustes feitos:
- ADR-010 (Scout + Meilisearch) removida; o caso passou para os candidatos
  descartados de `docs/adrs/README.md`, com a justificativa pelo "E" que
  falha (estável — foi um experimento com prazo e critério de corte
  definidos de antemão, testado e revertido).
- A ADR do WhatsApp foi renumerada de ADR-011 para ADR-010 (preenchendo a
  lacuna); o arquivo, o índice, o grafo de relações (Mermaid), o HLD e este
  README foram atualizados para refletir a nova numeração.
- A relação entre ADR-004 e a ADR-010 (WhatsApp) passou de "Relates to" (nos
  dois lados) para "Amends" (na ADR-010) / "Amended by" (na ADR-004).

## Onde está cada parte da entrega

Ordem sugerida de leitura:

1. **Este README** — o processo.
2. [`docs/adrs/README.md`](docs/adrs/README.md) — índice, linha do tempo,
   grafo de relações (Mermaid) e os 5 candidatos que não pediram ADR.
3. [`docs/adrs/ADR-001-...md`](docs/adrs/ADR-001-monolito-php-laravel-com-blade.md)
   a [`ADR-010`](docs/adrs/ADR-010-whatsapp-via-cloud-api-como-canal-principal.md)
   — as decisões em si, em ordem cronológica.
4. [`docs/adrs/mapeamento-decisoes-rascunho.md`](docs/adrs/mapeamento-decisoes-rascunho.md)
   — artefato intermediário (não é ADR); mostra o processo de cruzamento de
   fontes e verificação que antecedeu a redação final.
5. [`docs/HLD.md`](docs/HLD.md) — retrato do sistema hoje, com links para as
   ADRs vigentes e uma seção de riscos que separa o que vem de fonte do que
   foi achado só pela leitura do código durante esta análise.
6. `docs/c4/` — diagramas C4 dos níveis 1 a 3 do sistema atual.
