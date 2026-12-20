---
id: concern-passwordvalidationrules
title: Concern — PasswordValidationRules
description: Regras compartilhadas para criação/alteração e confirmação de senha.
type: technical-reference
status: implemented
visibility: public
tags: sge/concerns, sge/autenticacao, sge/seguranca
related: fase-02-conta-e-contexto, actions, action-resetuserpassword
source_refs: https://github.com/sge-suite/sge/blob/master/app/Concerns/PasswordValidationRules.php, https://github.com/sge-suite/sge/blob/master/app/Rules/ThrottledCurrentPassword.php
---
## Contrato

Trait usado por Actions/fluxos que precisam validar senha. Não salva senha e não implementa recuperação; apenas retorna regras do Validator.

| Método                   | Regras                                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `passwordRules()`        | `required`, `string`, `confirmed`, `Password::min(8)->max(64)->numbers()->letters()->mixedCase()->symbols()->uncompromised()`. |
| `currentPasswordRules()` | `required`, `string`, `new ThrottledCurrentPassword` (até 5 tentativas falhas por minuto por usuário/IP).                      |

## Checklist

- [x] Centralizar os requisitos de senha.
- [x] Exigir confirmação e senha não comprometida.
- [x] Usar `ThrottledCurrentPassword` com rate limiting para senha atual.
- [x] Cobertura parcial existente em `tests/Feature/Rules/ThrottledCurrentPasswordTest.php` e `tests/Feature/Livewire/Settings/SecurityTest.php` (ampliar se necessário para cada regra isolada de complexidade).
- Confirmar política institucional antes de alterar tamanho/requisitos.
- Atualizar [fase de conta](doc:fase-02-conta-e-contexto) e [Actions](doc:actions) ao mudar o contrato.

## Relacionamentos

- [ResetUserPassword](doc:action-resetuserpassword)
- [Conta e contexto](doc:fase-02-conta-e-contexto)
