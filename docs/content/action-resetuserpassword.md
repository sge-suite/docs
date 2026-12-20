---
id: action-resetuserpassword
title: Action — ResetUserPassword
description: Implementação do contrato Fortify para validar e salvar a nova senha.
type: technical-reference
status: implemented
visibility: public
tags: sge/actions, sge/autenticacao, sge/seguranca
related: concern-passwordvalidationrules, e-mails-notificacoes-e-entregas, providers, model-user
source_refs: https://github.com/sge-suite/sge/blob/master/app/Actions/Fortify/ResetUserPassword.php
---
## Fluxo

Implementa `Laravel\Fortify\Contracts\ResetsUserPasswords`:

1. Recebe `User $user` e o array de entrada.
2. Valida `password` usando [`PasswordValidationRules`](doc:concern-passwordvalidationrules).
3. Usa `forceFill()` para atribuir a senha.
4. Usa `save()`; o cast `hashed` do Model transforma o valor antes da persistência.

Não cria token, não envia e-mail e não registra conteúdo sensível; o fluxo de solicitação do token fica no Fortify/broker. O registro do evento `password_changed` (sem senha nem hash) já está implementado em `User::booted()`.

## Checklist

- [x] Registrar Action no `FortifyServiceProvider`.
- [x] Reutilizar regras de senha.
- [x] Persistir senha via cast `hashed` do `User`.
- [x] Registrar evento `password_changed` sem senha/hash no Activity Log via `User::booted()`.
- [x] Manter tokens/URLs fora do Activity Log e das tabelas `email_messages` e `email_delivery_attempts`; a Notification de reset é enfileirada e criptografada.
- Cobrir `ResetUserPassword` com testes dedicados de redefinição bem-sucedida e evento `password_changed` (lacuna de teste atual).
- Ampliar testes de token expirado/reutilizado e respostas para solicitação repetida (lacuna de teste atual).

## Relacionamentos

- [Providers](doc:providers)
- [Model User](doc:model-user)
- [PasswordValidationRules](doc:concern-passwordvalidationrules)
