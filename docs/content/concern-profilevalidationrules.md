---
id: concern-profilevalidationrules
title: Concern — ProfileValidationRules
description: Trait para validar nome e e-mail de perfil, reutilizado pela tela de Segurança.
type: technical-reference
status: implemented
visibility: public
tags: sge/concerns, sge/validacao, sge/autorizacao
related: model-user, fase-02-conta-e-contexto
source_refs: https://github.com/sge-suite/sge/blob/master/app/Concerns/ProfileValidationRules.php
---
## Contrato

Trait que compõe regras para nome e e-mail do `User`. A tela de Perfil atual somente exibe o e-mail; a troca é implementada em `resources/views/pages/settings/⚡security.blade.php`, que já reutiliza `ProfileValidationRules` (`emailRules($user->id)`), com confirmação do endereço, senha atual, vínculo ativo e avisos para os dois endereços.

| Método                       | Regras                                                                                     |
| ---------------------------- | ------------------------------------------------------------------------------------------ |
| `profileRules(?int $userId)` | Combina `nameRules()` e `emailRules($userId)`.                                             |
| `nameRules()`                | obrigatório, string, máximo 255.                                                           |
| `emailRules($userId)`        | obrigatório, string, e-mail, máximo 255 e único em `users`; ignora o próprio ID na edição. |

## Checklist

- [x] Centralizar regras de nome e e-mail.
- [x] Integrar o trait à tela de Segurança (`resources/views/pages/settings/⚡security.blade.php` usa `emailRules($user->id)`).
- Criar testes diretos do trait para formato, duplicidade e normalização.
- [x] Separar regras de dados pessoais em `OwnPersonalDataValidationRules` e `UserPersonalDataValidationRules`.

## Relacionamentos

- [Model User](doc:model-user)
- [Conta e contexto](doc:fase-02-conta-e-contexto)
