# ADR-007: Anexos em S3 e sessão em Redis (eliminar estado local do servidor)

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado, Marcos Teixeira

> Esta ADR trata anexos→S3 e sessão→Redis como uma única decisão porque
> compartilham a mesma causa raiz, foram diagnosticadas na mesma conversa e
> resolvidas no mesmo movimento, como duas faces do mesmo problema: estado
> que vivia apenas no disco local de uma instância específica.

## Contexto

Thiago Fonseca subiu uma segunda instância da aplicação atrás do balanceador
(habilitado pela migração para AWS, ver
[ADR-006](ADR-006-migracao-de-infraestrutura-vps-para-aws.md)). No mesmo dia,
dois bugs apareceram: um exame enviado pela recepção de manhã dava 404 ao ser
aberto ("o anexo sumiu"), e pacientes/usuários eram deslogados sem motivo
aparente. Juliana Prado diagnosticou a causa raiz comum: anexos ficavam em
disco local (`storage/app/anexos`) e sessão em arquivo
(`storage/framework/sessions`) — ambos por instância. Upload numa instância e
requisição seguinte servida pela outra não encontravam o arquivo nem a
sessão.

## Opções consideradas

**Needs Input** — nenhuma fonte registra alternativa de tecnologia discutida
abertamente como opção concorrente a S3 (outro armazenamento de objeto) ou a
Redis (outro backend de sessão); Rafael propôs a solução já resolvendo as
duas pontas de uma vez, como resposta direta ao diagnóstico de Juliana, sem
contrapor opções registradas. A única alternativa de fato registrada foi
continuar com as duas instâncias sem corrigir, descartada de imediato: a
segunda instância foi removida do balanceador ("tira a segunda instância por
enquanto") até a correção ficar pronta — mas isso é uma medida provisória de
contenção, não uma alternativa de arquitetura concorrente à escolha final.

## Decisão

Anexos migram para S3: download por URL pré-assinada (`temporaryUrl`),
expirando em poucos minutos — o arquivo nunca fica público. Sessão migra para
Redis (`SESSION_DRIVER=redis`), reaproveitando a conexão já existente do
ElastiCache. As duas mudanças compartilham o mesmo motivo: eliminar todo
estado que vive apenas no disco local de uma instância específica, pré-
condição para voltar a rodar mais de uma instância da aplicação.

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador em 2021-08-18 sem o bug
  recorrer, confirmado por teste manual alternando instâncias no upload e
  download.
- Download de anexo não expõe mais uma URL pública permanente.

### Negativas

- Nova dependência de disponibilidade do S3/bucket para qualquer operação com
  anexo (antes bastava o disco local).
- A migração dos arquivos existentes (cerca de 41 mil) exigiu um comando
  dedicado e conferência manual de contagem antes de apagar os originais do
  disco local.

## Evidências

- Commits: `72295a3` (2021-08-10, "feat: disco s3 e serviço s3 local no
  compose"), `1eec607` (2021-08-11, "feat: anexos no s3 com url temporária"),
  `220dd2e` (2021-08-12, "chore: comando para migrar anexos locais para o
  s3"), `4e96d46` (2021-08-17, "feat: sessões no redis").
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `config/session.php`.
- Rastro: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).

## Needs Input

- **Alternativas de armazenamento de anexo** — se outro armazenamento além do
  S3 chegou a ser considerado (ex.: outro provedor de object storage, ou
  mesmo um NFS/volume compartilhado entre instâncias) não há registro nas
  fontes disponíveis.
- **Alternativas de backend de sessão** — se outro backend além do Redis foi
  cogitado (ex.: Memcached, ou sessão no próprio Postgres) também não consta
  em nenhuma fonte; Redis pode ter sido escolhido só por já existir a conexão
  do ElastiCache, mas essa justificativa não está registrada explicitamente,
  é inferência.

## Relacionamentos

- **Depends on** [ADR-006 — Migração de infraestrutura: VPS para AWS](ADR-006-migracao-de-infraestrutura-vps-para-aws.md)
  (o problema só existe porque essa migração habilitou rodar múltiplas
  instâncias atrás de um balanceador).
