---
id: migration-24-holiday-registration-requests
title: Migration 24 — holiday_registration_requests
description: Pedidos enviados pelo Setor de Estágios ao Administrador do Sistema para cadastro de feriados ou recorrências municipais.
type: migration-reference
status: implemented
visibility: public
tags: sge/migrations, sge/feriados, sge/operacao
related: migration-22-holidays, migration-01a-cities, migration-03-campuses, migration-04-affiliations, enum-registrationrequeststatus, calendario-de-feriados
source_refs: https://github.com/sge-suite/sge/blob/master/database/migrations/2026_11_23_150738_create_holiday_registration_requests_table.php, https://github.com/sge-suite/sge/blob/master/app/Models/HolidayRegistrationRequest.php, https://github.com/sge-suite/sge/blob/master/app/Actions/ManageHolidayRegistrationRequest.php
updated: 2026-12-08
---
> [!success] Estado
> Migration, Model, factory, interface (`holiday-requests.index`) e Action transacional (`ManageHolidayRegistrationRequest`) implementados.

## Contrato

| Campo | Regra |
| --- | --- |
| `id` | bigint, chave primária. |
| `campus_id` | FK obrigatória para `campuses` (`RESTRICT`). |
| `requested_by_affiliation_id` | FK obrigatória para `affiliations` (`RESTRICT`), vínculo do Setor de Estágios solicitante. |
| `reviewed_by_affiliation_id` | FK nullable para `affiliations` (`SET NULL`), vínculo de Administrador do Sistema que decidiu. |
| `city_id` | FK obrigatória para `cities` (`RESTRICT`), município do feriado solicitado. |
| `kind` | `varchar(24)` obrigatório: `holiday` (data específica) ou `recurrence` (recorrência anual). |
| `name` | `varchar(255)` obrigatório com o nome do feriado municipal. |
| `date` | `date` nullable; obrigatório quando `kind = holiday` e não pode estar no passado (`after_or_equal:today`). |
| `month` / `day` | `unsignedSmallInteger` nullable; obrigatórios quando `kind = recurrence`. |
| `notes` | `text` nullable com observações do solicitante. |
| `status` | `varchar(32)` com default `submitted` ([`RegistrationRequestStatus`](doc:enum-registrationrequeststatus)), indexado. |
| `decision_notes` | `text` nullable com o motivo/observação da decisão. |
| `reviewed_at` | `timestamp(0)` nullable da análise. |
| `holiday_id` | FK nullable para `holidays` (`SET NULL`), preenchida quando a aprovação cria um feriado específico. |
| `holiday_recurrence_id` | FK nullable para `holiday_recurrences` (`SET NULL`), preenchida quando a aprovação cria uma recorrência. |
| timestamps | `created_at` e `updated_at` (`timestamp(0)`, nullable). |

Há índice composto em `(campus_id, status)`. Na aprovação ou recusa, o solicitante do Setor recebe notificação interna (`DatabaseNotification`), sem envio de e-mail externo.

## Dependências

- [holidays](doc:migration-22-holidays)
- [cities](doc:migration-01a-cities)
- [campuses](doc:migration-03-campuses)
- [affiliations](doc:migration-04-affiliations)
- [Calendário de feriados](doc:calendario-de-feriados)
