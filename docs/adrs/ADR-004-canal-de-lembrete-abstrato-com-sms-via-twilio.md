# ADR-004: Interface `CanalLembrete` com SMS via Twilio (além do e-mail)

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado, Marcos Teixeira

## Contexto

Helena Duarte trouxe feedback de seis clínicas parceiras: pacientes não liam
o e-mail de lembrete. A Odonto Vila Mariana mediu a taxa de faltas subindo
para 22% em fevereiro de 2020. As clínicas pediam SMS, e várias também
WhatsApp.

## Opções consideradas

- **Manter só e-mail, ajustando horário/texto do envio** — não chegou a ser
  proposta como alternativa real: Helena descartou de imediato ("acho que não
  resolve. o paciente não abre o e-mail, não é questão de horário"), e Rafael
  concordou.
- **WhatsApp oficial imediatamente** — descartada por ora: "whatsapp oficial
  hoje é bem burocrático" (Juliana). Helena pediu que ficasse "preparado" para
  o futuro.
- **SMS via provedor externo (Twilio)** — escolhida. Rafael: "provedor
  externo, não vou inventar nada. olhei o Twilio, API simples e tem número
  brasileiro".

## Decisão

Criar a interface `CanalLembrete` (`enviar($paciente, $mensagem)`); o e-mail
vira uma implementação dela, e o SMS via Twilio é a segunda. O canal ativo é
único e configurado no `.env` para toda a base ("por enquanto simples"), não
por clínica ou paciente. A abstração foi desenhada já prevendo o WhatsApp como
uma terceira implementação futura ("quando vier whatsapp é só mais uma").

## Consequências

### Positivas

- A abstração se provou valiosa: o canal de WhatsApp, adicionado três anos
  depois, entrou "como mais uma implementação do `CanalLembrete`, com uma
  cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job"
  (Marcos Teixeira, 2023-09-12). Juliana Prado resumiu: "a interface de 2020
  se pagou". Ver [ADR-010](ADR-010-whatsapp-via-cloud-api-como-canal-principal.md).

### Negativas

- O canal era configurado globalmente via `.env`, não por clínica nem por
  paciente — limitação que só foi parcialmente resolvida em 2023, com o campo
  `aceita_whatsapp` por paciente.

## Evidências

- Commits: `850b301` (2020-03-10, "interface de canal pros lembretes"),
  `8aad430` (2020-03-12, "canal de sms (twilio)").
- Arquivo: `app/Lembretes/CanalLembrete.php`.
- Rastro: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16).

## Relacionamentos

- **Amended by** [ADR-010 — WhatsApp via Cloud API como canal principal](ADR-010-whatsapp-via-cloud-api-como-canal-principal.md)
  (reaproveita esta interface, mas muda o canal principal de SMS para WhatsApp, com SMS passando a fallback).
