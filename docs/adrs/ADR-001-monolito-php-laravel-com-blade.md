# ADR-001: Monólito PHP/Laravel com Blade (vs. Node + SPA React)

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte (CEO), Rafael Lima (CTO), Juliana Prado (desenvolvedora)

## Contexto

O Horalis nasceu como MVP para três clínicas parceiras (Clínica Movimento,
Odonto Vila Mariana, Clínica Integrar), com prazo de três meses — inegociável,
porque a primeira mensalidade das parceiras começa a contar em julho de 2019.
A equipe técnica tinha duas pessoas (Rafael Lima e Juliana Prado). O escopo do
MVP era agenda por profissional, cadastro de pacientes, marcação/remarcação/
cancelamento pela recepção, lembrete por e-mail e um relatório simples —
telas de formulário e listagem, sem necessidade de interface rica ou dinâmica.

## Opções consideradas

- **Monólito em PHP com Laravel, telas em Blade, sem front-end separado**
  (escolhida). Motivos registrados na ata: o time já dominava PHP/Laravel e
  tinha entregado projetos assim antes; com três meses de prazo não havia
  espaço para aprender uma stack nova nem para manter dois projetos (API +
  front) em paralelo; as telas do MVP não precisavam de interface dinâmica.
- **Back-end em Node com uma SPA em React.** Descartada: "ninguém do time tem
  experiência real com essa combinação e o prazo do MVP não comporta a curva
  de aprendizado". Rafael observou que poderia fazer sentido revisitar no
  futuro, se surgisse a necessidade de um app ou de um front mais rico — o que
  viria a acontecer em 2021 (ver [ADR-005](ADR-005-api-rest-versionada-na-url-com-sanctum.md)).

## Decisão

Construir o Horalis como um monólito Laravel, com as telas do painel
renderizadas no servidor via Blade, sem front-end separado nem build de
JavaScript.

## Consequências

### Positivas

- Equipe de duas pessoas produtiva desde o primeiro dia, sem curva de
  aprendizado de stack nova.
- Um único deploy, um único repositório, sem necessidade de contrato de API
  entre front e back no MVP.

### Negativas

- Acoplamento entre UI (Blade) e lógica de aplicação, que exigiu desenho
  cuidadoso quando a API para o app do paciente precisou conviver no mesmo
  monólito dois anos depois (ver [ADR-005](ADR-005-api-rest-versionada-na-url-com-sanctum.md)).

## Evidências

- Commit: `c5c258b` — "projeto inicial (laravel 5.8)" (2019-04-01).
- Arquivo: `routes/web.php` (rotas do painel Blade, sem front separado).
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`.

**Nota de evidência:** o commit inicial (`c5c258b`) é datado de 2019-04-01, um
dia antes da ata do kickoff (2019-04-02) que registra a decisão. Nenhuma fonte
explica essa ordem (código antes da reunião que a decidiu); registrado aqui
como está, sem corrigir ou especular um motivo.
