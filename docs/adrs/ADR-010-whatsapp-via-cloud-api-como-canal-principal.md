# ADR-010: WhatsApp via Cloud API direta como canal principal (SMS como fallback)

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (decisão anunciada), Marcos Teixeira (implementação), Juliana Prado, Beatriz Nogueira

## Contexto

Os lembretes por SMS e e-mail (ver
[ADR-004](ADR-004-canal-de-lembrete-abstrato-com-sms-via-twilio.md)) já
estavam em produção desde 2020. Um piloto de dois meses (julho e agosto de
2023, 40 clínicas) testou o WhatsApp como canal de lembrete.

## Opções consideradas

- **Continuar só com SMS** — descartada. Rafael Lima: "o SMS é o 18% do
  piloto [taxa de faltas]. é caro por mensagem e paciente lê muito menos que
  whatsapp".
- **Usar um BSP (Business Solution Provider) terceirizado para o WhatsApp** —
  avaliados dois BSPs, descartados. Juliana Prado: "cobram por mensagem em
  cima do que a meta já cobra, e seria mais um intermediário guardando dado
  de paciente".
- **Cloud API direta da Meta** — escolhida. Rafael Lima: "a Cloud API direta
  ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP
  por lembrete", sem intermediário adicional guardando dados do paciente.

## Decisão

WhatsApp via Cloud API direta como canal principal dos lembretes, com opt-in
por paciente (campo `aceita_whatsapp` no cadastro feito pelo painel). SMS
mantido como fallback automático quando o paciente não aceitou o WhatsApp ou
quando o envio falha. Implementado como mais uma implementação da interface
`CanalLembrete` (ver
[ADR-004](ADR-004-canal-de-lembrete-abstrato-com-sms-via-twilio.md)), dentro
de uma cadeia que tenta WhatsApp e cai para SMS.

## Consequências

### Positivas

- Números do piloto citados por Rafael Lima: faltas caíram de 18% para 11%
  nas clínicas participantes.
- A interface `CanalLembrete`, criada em 2020, absorveu o novo canal sem
  alterar o job que dispara os lembretes — "quase não mexemos no job"
  (Marcos Teixeira).

### Negativas

- Dependência de aprovação prévia de templates no gerenciador da Meta para
  qualquer mudança de texto de lembrete.
- O opt-in inicialmente só está disponível no cadastro feito pela recepção no
  painel; chegar ao app do paciente ficou para uma versão futura (Beatriz
  Nogueira, 2023-09-12).

## Evidências

- Commits: `174d1ba` (2023-09-05, "feat: canal de whatsapp pela cloud api"),
  `e1dc55f` (2023-09-06, "feat: opt-in de whatsapp no cadastro do paciente"),
  `16d93d2` (2023-09-12, "feat: whatsapp como canal principal com fallback
  para sms").
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`,
  `app/Lembretes/CanalComFallback.php`.
- Rastro: `contexto/slack/geral.md` (2023-09-12).

## Relacionamentos

- **Amends** [ADR-004 — Interface `CanalLembrete` com SMS via Twilio](ADR-004-canal-de-lembrete-abstrato-com-sms-via-twilio.md)
  (reaproveita a interface criada nessa decisão, mas muda o canal principal de SMS para WhatsApp, com SMS passando a fallback).
