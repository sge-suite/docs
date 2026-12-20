---
id: enum-emailmessagepurpose
title: Enum — EmailMessagePurpose
description: Finalidades estáveis para mensagens de e-mail do SGE.
type: enum-reference
status: implemented
visibility: public
tags: sge/enums, sge/email
related: e-mails-notificacoes-e-entregas, migration-06-email-messages, enum-emaildeliveryattemptstatus
source_refs: https://github.com/sge-suite/sge/blob/master/app/Enums/EmailMessagePurpose.php
---
> [!success] Estado
> A classe, o cast em `EmailMessage`, a migration e o backend de envio em fila existem. Não há testes unitários dedicados para este enum; a suíte atual fica em `tests/Feature/`.

## Contrato implementado

Classifica a finalidade da mensagem de notificação ou da tentativa de envio. Não substitui `notifications.type`, que identifica o tipo específico do aviso operacional.

| Case                    | Valor persistido       | Rótulo                         |
| ----------------------- | ---------------------- | ------------------------------ |
| `DocumentSignature` | `document_signature` | Documento disponível para assinatura |
| `InternshipRequestSubmitted` | `internship_request_submitted` | Comprovante de envio da solicitação de estágio |
| `Notification`          | `notification`         | Notificação operacional        |
| `AccountCreated`        | `account_created`      | Conta criada                   |
| `NewAffiliation`        | `new_affiliation`      | Novo vínculo                   |
| `AccountEmailChanged`   | `account_email_changed` | Alteração de e-mail da conta   |
| `AdministrativeChange`  | `administrative_change` | Alteração administrativa       |

As finalidades `AccountCreated`, `NewAffiliation`, `AccountEmailChanged`, `AdministrativeChange` e `InternshipRequestSubmitted` representam mensagens com conteúdo renderizado persistido em `email_messages` e tentativas associadas, sem `notification_id`. `AccountCreated` leva à solicitação de definição da senha sem guardar token ou URL assinada; `NewAffiliation` leva ao login. Registros antigos de conta criada ou novo vínculo podem não ter `email_message`. `AdministrativeChange` cobre avisos ligados a desativação/exclusão de vínculo ou exclusão de conta. `InternshipRequestSubmitted` registra o comprovante de envio da solicitação de estágio. `Notification` e `DocumentSignature` permitem associação opcional a uma notificação interna (`notification_id`). Recuperação de senha não usa esse enum porque não é registrada nessas tabelas.

## Decisões de segurança

- Recuperação de senha não pode persistir token, URL assinada ou corpo sensível.
- Mensagens operacionais guardam o conteúdo renderizado e imutável, sem cast criptografado.

O fluxo de recuperação de senha não inclui confirmação adicional de endereço de e-mail e não cria registros de mensagem ou tentativa.

## Checklist de implementação

- [x] Confirmar cases e nomes no enum atual.
- [x] Criar `App\Enums\EmailMessagePurpose` como enum string.
- [x] Implementar `label()`.
- [x] Adicionar cast em `EmailMessage`.
- [x] Persistir o conteúdo de novas mensagens das finalidades suportadas em [email_messages](doc:migration-06-email-messages), exceto recuperação de senha, que fica fora dessas tabelas.
- Criar testes unitários para cases e conversão (atualmente não há testes unitários dedicados).
- Testar que senhas, tokens de recuperação, identificadores internos de entrega e exceções brutas não sejam persistidos ou exibidos no histórico administrativo.

## Relacionamentos

- [E-mails, notificações e entregas](doc:e-mails-notificacoes-e-entregas)
- [Migration de email_messages](doc:migration-06-email-messages)
- [EmailDeliveryAttemptStatus](doc:enum-emaildeliveryattemptstatus)
- [Painel de desenvolvimento](doc:painel-de-desenvolvimento)
