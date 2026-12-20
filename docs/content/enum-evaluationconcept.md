---
id: enum-evaluationconcept
title: Enum — EvaluationConcept
description: Conceitos qualitativos usados nas avaliações de estágio preenchidas pelo supervisor.
type: enum-reference
status: implemented
visibility: public
tags: sge/enums, sge/avaliacao, sge/supervisor
related: migration-11-internship-types, migration-18-supervisor-evaluations, enums
source_refs: https://github.com/sge-suite/sge/blob/master/app/Enums/EvaluationConcept.php
---
| Case | Valor persistido | Rótulo | Atributo de valor em `InternshipType` |
| --- | --- | --- | --- |
| `Excellent` | `excellent` | Ótimo | `null` |
| `VeryGood` | `very_good` | Muito bom | `very_good_value` |
| `Good` | `good` | Bom | `good_value` |
| `Satisfactory` | `satisfactory` | Satisfatório | `satisfactory_value` |
| `Unsatisfactory` | `unsatisfactory` | Insatisfatório | `unsatisfactory_value` |

O enum é string-backed e fornece `label()`, `internshipTypeValueAttribute()` e `values()`. `internshipTypeValueAttribute()` mapeia cada conceito para a coluna correspondente de pontuação no tipo de estágio (`InternshipType`), retornando `null` para `Excellent`.

## Navegação

- [Migration 11 — internship_types](doc:migration-11-internship-types)
- [Migration 18 — supervisor_evaluations](doc:migration-18-supervisor-evaluations)
- [Índice de enums](doc:enums)
