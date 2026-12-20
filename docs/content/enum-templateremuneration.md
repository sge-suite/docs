---
id: enum-templateremuneration
title: Enum — TemplateRemuneration
description: Critério de remuneração suportado pelos modelos de documento do estágio.
type: enum-reference
status: implemented
visibility: public
tags: sge/enums, sge/documentos, sge/modelos
related: migration-13-document-templates, migration-14-template-versions, enums
source_refs: https://github.com/sge-suite/sge/blob/master/app/Enums/TemplateRemuneration.php
---
| Case | Valor persistido | Rótulo |
| --- | --- | --- |
| `Any` | `any` | Independente da remuneração |
| `Paid` | `paid` | Com remuneração |
| `Unpaid` | `unpaid` | Sem remuneração |

O enum é string-backed e fornece `label()` e `options()`. Ele é usado para indicar a qual condição de remuneração um modelo de documento se aplica.

## Navegação

- [Migration 13 — document_templates](doc:migration-13-document-templates)
- [Migration 14 — template_versions](doc:migration-14-template-versions)
- [Índice de enums](doc:enums)
