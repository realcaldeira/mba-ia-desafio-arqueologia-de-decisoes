# ADR-008: Anexos no S3 com URL temporária

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relates to:** [ADR-007](ADR-007-migracao-da-vps-para-aws.md) — a segunda instância (da migração para a AWS) expôs o problema do disco local; e [ADR-009](ADR-009-sessoes-no-redis.md) — decidida na mesma conversa, pelo mesmo motivo (estado no disco local × duas instâncias)

## Contexto e Problema

Em 2021-08-10, Thiago subiu a segunda instância da aplicação atrás do balanceador (ver [ADR-007](ADR-007-migracao-da-vps-para-aws.md)). No mesmo dia, a Clínica Movimento reclamou que "o anexo sumiu": o exame que a recepção subiu de manhã dava 404 ao abrir. Os anexos ficavam no disco local do servidor (o disco de anexos local de `config/filesystems.php`, como descreve `docs/ARQUITETURA.md`): o upload caía numa instância e o download era atendido pela outra. Rafael mandou tirar a segunda instância até resolver.

## Opções Consideradas

Não registradas nas fontes: a decisão aparece pronta na conversa ("anexos vão pro S3"). Alternativas como disco compartilhado entre instâncias não são mencionadas em nenhum rastro.

## Decisão

- Anexos passam para o S3, com download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos — o arquivo nunca fica público.
- Bucket com bloqueio de acesso público e criptografia; role da aplicação com permissão apenas de escrita e leitura nele.
- Comando `anexos:migrar-para-s3` copia arquivo por arquivo os anexos existentes (cerca de 41 mil) e atualiza o caminho no banco; os arquivos do disco local foram conferidos e apagados depois.

## Consequências

### Positivas

- Upload e download independem de qual instância atende a requisição; as duas instâncias voltaram ao balanceador em 2021-08-18.
- Anexos nunca públicos: acesso só por URL assinada e temporária (10 minutos no HEAD, `app/Anexos/ArmazenamentoAnexos.php`).

### Negativas

- Dependência do S3 para um fluxo usado pela recepção diariamente.
- URL de download expira — quem tentar abrir um anexo antigo precisa refazer o download pelo painel.

## Evidências

- Rastro `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19): diagnóstico do 404 intermitente e as decisões (S3, `temporaryUrl`, bucket privado, migração dos 41 mil arquivos).
- Commit `72295a38d27795c98bbb8ef6b4d4945ca217c90e` (2021-08-10): "feat: disco s3 e serviço s3 local no compose" — disco `s3` e serviço `s3` (MinIO) no `docker-compose.yml`.
- Commit `1eec607b7224b31120340e53d9a06d750b6213fa` (2021-08-11): "feat: anexos no s3 com url temporária" — cria `app/Anexos/ArmazenamentoAnexos.php`.
- Commit `220dd2ef651ee0203c975ffa143af1b53adb5748` (2021-08-12): "chore: comando para migrar anexos locais para o s3" — `app/Console/Commands/MigrarAnexosParaS3.php` (removido depois no commit `d7a7363703c26481dc6652e7f883da19e99aa850`, 2022-08-09).
- Arquivos no HEAD: `app/Anexos/ArmazenamentoAnexos.php` (disco `s3`, validade de 10 minutos), `config/filesystems.php` (disco `s3`), `.env.example` (variáveis `AWS_*`), `docker-compose.yml` (serviço `s3` = s3mock para desenvolvimento).

## Needs Input

- As alternativas consideradas (por exemplo, disco compartilhado/NFS entre instâncias) não estão nas fontes: a escolha do S3 aparece pronta, sem discussão registrada.
