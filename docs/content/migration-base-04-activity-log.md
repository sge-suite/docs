---
id: migration-base-04-activity-log
title: Migration base 04 — activity_log
description: Estado atual da auditoria baseada no Spatie Activity Log.
type: migration-reference
status: implemented
visibility: public
tags: sge/migrations, sge/auditoria, sge/banco-de-dados
related: fase-03-activity-log, perfis-e-responsabilidades-por-vinculo
source_refs: https://github.com/sge-suite/sge/blob/master/database/migrations/2026_08_06_201115_create_activity_log_table.php, https://github.com/sge-suite/sge/blob/master/app/Http/Middleware/SetAuditActor.php, https://github.com/sge-suite/sge/blob/master/app/Support/ActivityAccess.php, https://github.com/sge-suite/sge/blob/master/app/Support/AdministrativeActivityScope.php, https://github.com/sge-suite/sge/blob/master/app/Policies/ActivityPolicy.php, https://github.com/sge-suite/sge/blob/master/app/Support/CampusActivityScope.php
---
> [!success] Estado
> Implementada no arquivo `2026_08_06_201115_create_activity_log_table.php` e usada pelo pacote Spatie Activity Log.

## Contrato atual

| Campo                         | Regra                                          |
| ----------------------------- | ---------------------------------------------- |
| `id`                          | bigint, chave primária.                        |
| `log_name`                    | nullable e indexado.                           |
| `description`                 | texto obrigatório.                             |
| `subject_type` / `subject_id` | morph nullable/indexado para entidade afetada; também compõe `activity_log_subject_id_order_idx` em `(subject_type, subject_id, id)` para subqueries históricas ordenadas por `id`. |
| `event`                       | nullable; compõe o índice composto `activity_log_subject_event_id_idx` em `(subject_type, event, subject_id)`. |
| `causer_type` / `causer_id`   | morph nullable/indexado para autor.            |
| `attribute_changes`           | JSON nullable; alterações de atributos.        |
| `properties`                  | JSON nullable; contexto adicional.             |
| timestamps                    | auditoria temporal; compõe `activity_log_created_at_id_idx` em `(created_at, id)` para ordenação recente na tela de auditoria. |

## Cuidados

Não guardar senhas, tokens, URLs assinadas, códigos de verificação, credenciais SMTP ou conteúdo sensível de e-mail em `properties`/`attribute_changes`.

## Consulta e autorização

A tela de auditoria usa Policy e revalida o vínculo ativo selecionado a cada requisição. Administrador do Sistema e Setor de Estágio compartilham as telas com escopos distintos, definidos em `ActivityAccess::entityOptionsForCurrentContext()`:

- **Administrador do Sistema**: campi (`campus`), endereços de campi (`address`), contas de usuários (`user`), vínculos administrativos (`affiliation`), feriados (`holiday`) e recorrências municipais (`holiday_recurrence`).
- **Setor de Estágio**: pedidos de cancelamento (`internship_cancellation_request`), avaliações do supervisor (`supervisor_evaluation`), documentos dos estágios (`generated_document`), templates DOCX (`document_template`), versões de template (`template_version`), estágios (`internship`), pausas de estágio (`internship_pause`), exceções do calendário de estágio (`internship_calendar_override`), solicitações de estágio (`internship_request`), correções de solicitações (`internship_request_correction`), pedidos de supervisor (`supervisor_registration_request`), pedidos de concedente (`granting_party_registration_request`), análises de emancipação (`emancipation_evidence`), meu campus (`campus`), cursos (`course`), tipos de estágio (`internship_type`), partes concedentes (`granting_party`), endereços de cadastros (`address`), contas de usuários (`user`) e vínculos no campus (`affiliation`), sem vínculos de Administrador do Sistema nem dados de acesso de outros administradores.

A própria conta mantém a exceção da gestão de usuários. Cursos e vínculos excluídos usam os campos registrados na auditoria para determinar o escopo. Referências nos campos alterados mostram identificação atual e ID quando disponíveis e autorizados. O histórico de e-mails usa tabelas próprias e autorização separada. Detalhes em [Fase 03](doc:fase-03-activity-log) e [Fase 05](doc:fase-05-administracao).

## Rollback atual

O arquivo não define `down()`. Isso deve ser tratado como limitação/documentação explícita: rollback automático não está disponível para esta migration.

## Checklist

- [x] Criar tabela e morphs de sujeito/causador.
- [x] Criar JSON de alterações/propriedades.
- Decidir se a migration deve ganhar `down()` antes de ser usada em produção.
- [x] Definir e implementar eventos Eloquent para entidades de negócio, incluindo campos cadastrais de e-mail; tabelas de entrega mantêm histórico técnico próprio.
- [x] Implementar consulta do histórico administrativo com Policy e vínculo ativo selecionado.
- Definir limites de consulta para os demais perfis e retenção institucional.
- Testar a exclusão de senhas, hashes, tokens e outros dados protegidos dos valores registrados.
- [x] Relacionar ações humanas ao vínculo ativo; identificar `admin:create` como `terminal` e Jobs/seeders/comandos sem pessoa autenticada como `system`.
- Completar registro de todos os campos de negócio de `UserPersonalData`; hoje somente `emancipation_verified_at` é incluído.
