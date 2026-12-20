---
id: fase-03-activity-log
title: Fase 03 — Activity Log
description: Auditoria de alterações Eloquent nas tabelas de negócio, com autoria pelo vínculo ativo.
type: development-phase
status: completed
visibility: public
tags: sge/desenvolvimento, sge/auditoria, sge/checklist
related: migration-base-04-activity-log, modelo-de-dados-historico, e-mails-notificacoes-e-entregas, fase-04-integracao-de-email
source_refs: https://github.com/sge-suite/sge/blob/master/app/Http/Middleware/SetAuditActor.php, https://github.com/sge-suite/sge/blob/master/app/Support/AuditInfrastructureModel.php, https://github.com/sge-suite/sge/blob/master/app/Support/ActivityAccess.php, https://github.com/sge-suite/sge/blob/master/app/Support/AdministrativeActivityScope.php, https://github.com/sge-suite/sge/blob/master/app/Policies/ActivityPolicy.php, https://github.com/sge-suite/sge/blob/master/app/Providers/AppServiceProvider.php, https://github.com/sge-suite/sge/blob/master/app/Models/UserPersonalData.php, https://github.com/sge-suite/sge/blob/master/app/Support/CampusActivityScope.php, https://github.com/sge-suite/sge/blob/master/app/Support/AdministrativeActivityPresenter.php
---

A aplicação usa o **Spatie Activity Log** e a tabela `activity_log` criada pela migration base `2026_08_06_201115_create_activity_log_table.php`. O escopo decidido é registrar mutações feitas por Models Eloquent. Não há gatilho PostgreSQL de auditoria.

## Contrato de registro

Cada evento coberto guarda entidade, ação, data, valores anteriores e novos, e autoria. `SetAuditActor` resolve o vínculo validado em cada requisição. A seleção explícita pode atualizar `last_used_at`, mas essa memória operacional é excluída do Activity Log. O `CauserResolver` do Spatie grava `App\Models\Affiliation` como `causer`; `properties.user_id` e `properties.affiliation_id` guardam os dois identificadores. Ações de conta sem vínculo usam `App\Models\User`. `admin:create` registra `properties.actor=terminal`, sem `causer`; Jobs, seeders e comandos sem pessoa autenticada usam `properties.actor=system`.

CPF, CNPJ, e-mail, endereços e os demais campos de negócio configurados nos Models entram nos valores anteriores e novos, incluindo RG, nascimento, telefone e dados profissionais de `UserPersonalData`. Esse Model registra seus atributos fillable e também `emancipation_verified_at`, campo não fillable incluído explicitamente na auditoria por ser uma mudança de estado relevante. `id`, `created_at` e `updated_at` ficam fora do log. Senhas, tokens, chaves de idempotência, URLs assinadas e corpos de notificação não entram no Activity Log. A alteração de senha gera `password_changed`, sem senha ou hash. O conteúdo dos e-mails fica no histórico técnico separado em `email_messages` e `email_delivery_attempts`, não no Activity Log.

## Inventário de tabelas e mecanismos

| Tabelas | Mecanismo e caminhos cobertos |
| --- | --- |
| `users`, `user_personal_data`, `affiliations`, `addresses` | `LogsActivity` nos Models; criação, edição e exclusão Eloquent. `UserPersonalData` registra os campos fillable (`user_id`, dados pessoais, telefone, cargo/função e `address_id`); `SupervisorQualification` registra qualificações em tabela própria e também `emancipation_verified_at`, explicitamente incluído no log embora não seja fillable. `id` e timestamps não são registrados. `User::delete()` remove os dados pessoais pelo Model, na mesma transação, para registrar a exclusão antes da cascata do banco. |
| `cities` | `LogsActivity` no Model; `CitySeeder` compara cada lote e salva somente cidades criadas ou alteradas pelo Model `City`, na mesma transação; os eventos Eloquent registram o sistema como autor. |
| `holidays`, `campuses`, `courses`, `internship_types`, `granting_parties`, `supervisor_registration_requests`, `granting_party_registration_requests` | `LogsActivity`; comandos que salvam Models, inclusive `holidays:import`, passam pelos eventos Eloquent. |
| `document_templates`, `template_versions`, `internships`, `supervisor_evaluations`, `internship_requests`, `generated_documents`, `internship_pauses`, `emancipation_evidences`, `internship_request_corrections`, `internship_cancellation_requests`, `internship_calendar_overrides`, `internship_work_schedules` | `LogsActivity`; transições, criação, edição, exclusão e restauração Eloquent. |
| `email_messages`, `email_delivery_attempts` | Histórico técnico próprio, sem `LogsActivity`: conteúdo imutável quando a finalidade o exige e tentativas com destinatário, vínculo solicitante, contexto do registro afetado e transições `queued → sent/failed`. Detalhes em [E-mails, notificações e entregas](doc:e-mails-notificacoes-e-entregas). Recuperação de senha não cria linhas nessas tabelas. Atualização de mensagem, alteração de tentativa concluída e exclusões via Model são bloqueadas. SQL direto está fora do escopo da auditoria da aplicação. |
| `media` | Observer `AuditInfrastructureModel` nos eventos Eloquent do Media Library; registra dono, coleção, nome, arquivo, tipo e tamanho. Exclui metadados estruturados que podem carregar URL ou credencial. |
| `notifications` | Mesmo observer no Model nativo do Laravel; registra tipo, destinatário e leitura, sem copiar `data` que pode conter link assinado. Como a chave é UUID e `activity_log.subject_id` é `bigint`, o UUID fica em `properties.record_id`. |
| `activity_log` | O próprio log não é registrado recursivamente. Atualização e exclusão via Model são bloqueadas; `activitylog:clean` é desabilitado. O bloqueio implementado vale para operações via Model; alterações SQL diretas estão fora do escopo. |
| `migrations`, `cache`, `cache_locks`, `jobs`, `job_batches`, `failed_jobs`, `sessions`, `password_reset_tokens` | Tabelas técnicas excluídas do Activity Log por decisão de produto. São administradas pelos mecanismos e retenção do Laravel/PostgreSQL. |

## Consulta administrativa

A tela **Auditoria** tem índice e detalhes compartilhados por Administrador do Sistema e Setor de Estágio e exige, em cada requisição, um desses vínculos ativo e selecionado. O Administrador consulta alterações em campi e seus endereços, contas com vínculo administrativo e vínculos dos tipos Administrador do Sistema e Setor de Estágio. O Setor consulta somente o próprio campus, cursos, tipos de estágio, partes concedentes e endereços desses cadastros locais, contas com vínculos locais atuais e vínculos locais de qualquer tipo exceto Administrador do Sistema; os dados de acesso de outros administradores ficam protegidos, com exceção para a própria conta. Por meio de `ActivityAccess` e `CampusActivityScope`, a auditoria do Setor também inclui o histórico operacional de solicitações, estágios, documentos, templates, versões, avaliações, pausas, exceções, vigências e cancelamentos do próprio campus; ficam fora dessa consulta apenas `user_personal_data` e `supervisor_qualifications`. O campus e o tipo registrados no histórico permitem consultar cursos e vínculos excluídos, inclusive alterações que omitiram campos de escopo não modificados. A autoria não amplia a permissão. A Policy aplica o mesmo escopo ao índice e ao detalhe; não há bypass global. A seleção do vínculo não é registrada como atividade.

O índice identifica registro, ação, autoria e data. O detalhe apresenta apenas os valores efetivamente registrados, sem inferir alterações ausentes; em criações, não exibe valor anterior. Referências a campus, curso, usuário, coordenadores e endereço mostram nome ou descrição atual junto do ID, nos valores anterior e novo; a interface distingue essa identificação atual do valor histórico. Referências inexistentes ou fora do campus autorizado conservam o ID com identificação indisponível. Valores nulos e ausentes permanecem distintos. O histórico relacionado aparece ao final das telas de detalhes que cada perfil pode consultar: campi e contas para o Administrador do Sistema; Meu campus, cursos, tipos de estágio, partes concedentes e contas locais para o Setor de Estágio. O Setor vê somente atividades do campus selecionado, e a tela reaproveita as mesmas regras de autorização da consulta administrativa. As listas de histórico são paginadas. Senhas, hashes, tokens e outros segredos não são exibidos.

Eventos de endereço exibem o cadastro proprietário, com tipo, ID e nome registrado, e os campos anteriores e novos em cards. Nas telas de detalhe de campus e parte concedente, a linha do tempo também inclui as alterações dos endereços que pertenceram àquele cadastro; assim, a edição do endereço fica identificada como evento do endereço associado, sem parecer uma alteração direta dos campos do proprietário. A associação é registrada antes da gravação do evento com `beforeActivityLogged`, conforme a API instalada do Activity Log. Quando esse contexto não existe em registros antigos ou na criação anterior ao proprietário, a consulta usa evidências imutáveis das associações de Campus e Concedente; ausência de evidência ou escopo compartilhado entre campi impede acesso. Alterações em endereço residencial e dados de outros processos não são incluídas nos catálogos da auditoria. A identificação e os eventos continuam disponíveis após substituir ou excluir o cadastro. A consulta não modifica eventos antigos.

Importações CSV de usuários/vínculos e partes concedentes registram somente as mutações normais dos Models envolvidos. A conclusão da importação não gera atividade própria nem evento associado ao campus.

## Limites

`LogsActivity` observa eventos dos Models. O `CitySeeder` usa `save()` por Model, e `User::delete()` exclui os dados pessoais pelo Model antes da conta, preservando os eventos Eloquent na mesma transação. Operações com Query Builder, SQL direto, `upsert`, exclusões exclusivamente por cascata no banco e escrita em tabelas técnicas não geram eventos Eloquent por Model. O bloqueio de edição de `activity_log` se aplica ao Model e ao comando de limpeza do pacote; acesso SQL direto ao banco não é protegido por esse mecanismo. A cobertura automatizada está documentada em [Testes automatizados](doc:testes-existentes).



## Próxima etapa

[Fase 04 — Integração de e-mail](doc:fase-04-integracao-de-email)

## Auditoria do calendário

Inclui as alterações efetivas de ocorrências e recorrências. `holiday_import_runs` e `holiday_sources` guardam controle técnico da sincronização e revisão, sem `LogsActivity` e sem participação nos filtros ou históricos da auditoria. Ao resolver um item importado, somente as mutações efetivas de feriados geram Activity Log. O Administrador consulta todos esses eventos; a manutenção do calendário é central e sua auditoria é exclusiva do Administrador. O Setor consulta apenas o calendário e as recorrências. Payloads externos permanecem nas tabelas técnicas, não são duplicados no Activity Log. Exclusões e restaurações de ocorrências preservam correspondências de origem.

## Ciclo e assinaturas

Pedidos e decisões de cancelamento integram a consulta do campus e o histórico do estágio, com links autorizados, motivo, data efetiva e estados anteriores/novos. Assinaturas exibem local de disponibilização, categorias e quantidade de avisos; endereços e complementos personalizados ficam somente no pipeline de entrega. Liberação exibe instante/vínculo e conclusão/cancelamento registram o motivo da operação.
