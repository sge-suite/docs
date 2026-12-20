---
id: actions
title: Actions
description: Índice das Actions de aplicação que encapsulam operações de negócio.
type: technical-hub
status: maintained
visibility: public
tags: sge/desenvolvimento, sge/actions, sge/checklist
related: action-resetuserpassword, migration-01-addresses, concerns, componentes-tecnicos, fase-02-conta-e-contexto
source_refs:
---
## Inventário

58 Actions em `app/Actions/`, agrupadas por domínio:

### Autenticação e segurança
- [`ResetUserPassword`](doc:action-resetuserpassword) (`Fortify/ResetUserPassword.php`) — valida e grava a nova senha no fluxo Fortify.

### Usuários, vínculos e dados pessoais
- `AdministrativeAffiliationTransaction` — encapsula operações transacionais de vínculo administrativo.
- `CreateAdministrativeAffiliation` — cria vínculo administrativo.
- `UpdateAdministrativeAffiliation` — atualiza vínculo administrativo.
- `CreateCampusAffiliation` — cria vínculo de campus.
- `ManageAdministrativeUser` — gerencia cadastro e status de usuário administrativo.
- `UpdateOwnPersonalData` — atualiza dados pessoais do próprio usuário.
- `SyncSupervisorQualifications` — sincroniza qualificações profissionais do supervisor.
- `PrepareUserImport` — valida e prepara importação CSV de usuários.
- `ProcessUserImport` — processa importação CSV de usuários.

### Endereços, cursos, tipos de estágio e concedentes
- [`CopyAddress`](doc:migration-01-addresses) — relê um endereço persistido em transação e cria uma linha independente, sem modificar a origem ou copiar alterações ainda não salvas.
- `ManageCourse` — gerencia cursos.
- `ManageInternshipType` — gerencia tipos de estágio.
- `ManageGrantingParty` — gerencia concedentes.
- `PrepareGrantingPartyImport` — valida e prepara importação CSV de concedentes.
- `ProcessGrantingPartyImport` — processa importação CSV de concedentes.

### Feriados e território
- `ManageHoliday` — gerencia feriados.
- `ManageHolidayRecurrence` — gerencia recorrências de feriados.
- `ManageHolidayRegistrationRequest` — gerencia solicitações de cadastro de feriado.
- `GenerateMunicipalHolidays` — gera feriados municipais a partir de recorrências.
- `ImportHolidayTerritory` — importa dados territoriais de feriados.
- `ResolveHolidaySource` — resolve a fonte de feriados para cálculo de calendário.

### Estágios, solicitações, calendário e emancipação
- `ManageInternship` — gerencia operações principais de estágio.
- `ManageInternshipLifecycle` — controla transições do ciclo de vida do estágio.
- `UpdateInternshipData` — atualiza dados do estágio.
- `ApplyInternshipWorkSchedule` — aplica jornada de trabalho ao estágio.
- `PreviewInternshipCalendar` — gera prévia do calendário de estágio.
- `ProjectInternshipEndDate` — projeta data de término do estágio.
- `ProjectInternshipRequestEndDate` — projeta data de término da solicitação de estágio.
- `SyncInternshipExecutionStatus` — sincroniza situação de execução do estágio.
- `ManageStudentInternshipRequest` — gerencia solicitações de estágio do estudante.
- `ReviewInternshipRequest` — analisa solicitação de estágio.
- `ReviewInternshipRegistration` — analisa matrícula/registro de estágio.
- `StoreEmancipationEvidence` — armazena comprovante de emancipação.
- `ReviewEmancipationEvidence` — analisa comprovante de emancipação.
- `UnifyCancellationReasons` — unifica motivos de cancelamento.

### Avaliações e notas
- `ManageSupervisorEvaluation` — gerencia avaliações do supervisor.
- `PrepareSupervisorEvaluationReference` — prepara referência para avaliação do supervisor.
- `UpdateAdvisorGrades` — atualiza notas do orientador.

### Documentos, templates e assinaturas
- `ManageDocumentTemplate` — gerencia templates de documentos.
- `ManageTemplateVersion` — gerencia versões de templates.
- `DeleteUnusedTemplateVersion` — remove versão de template sem uso.
- `GenerateInternshipDocument` — gera documento de estágio.
- `RebuildGeneratedDocument` — reconstrói documento gerado.
- `CancelGeneratedDocument` — cancela documento gerado.
- `ManageDocumentSignature` — gerencia assinaturas de documentos.
- `RegisterExternalInternshipDocument` — registra documento externo de estágio.
- `RequestExpiredDocumentCorrection` — solicita correção de documento expirado.

### Notificações, e-mail e painéis
- `RequestEmailDelivery` — solicita entrega assíncrona de e-mail.
- `UpdateNotificationReadState` — atualiza estado de leitura de notificações.
- `NotifyInternshipLifecycle` — notifica eventos do ciclo de vida do estágio.
- `NotifyInternshipExecutionStatus` — notifica mudanças na situação de execução.
- `NotifyInternshipProjectedEndDate` — notifica previsão de término do estágio.
- `NotifyInternshipRequestDecision` — notifica decisão sobre solicitação de estágio.
- `NotifyInternshipEvaluationResults` — notifica resultados de avaliações.
- `GetAdministrativeDashboardMetrics` — calcula métricas do painel administrativo.
- `GetInternshipOfficeDashboard` — monta dados do painel do Setor de Estágio.
- `GetSupervisorDashboard` — monta dados do painel do supervisor.

## Checklist comum

Guia para criação e manutenção de novas Actions (não representa pendência das existentes):

- Documentar entrada, saída, exceções, transação e efeitos colaterais.
- Manter autorização no fluxo/Policy apropriado, sem confiar apenas na Action.
- Usar os [concerns](doc:concerns) compartilhados para validações comuns.
- Manter testes de feature do fluxo completo (há cobertura em `tests/Feature/`, como `CreateCampusAffiliationTest.php` e `SyncSupervisorQualificationsTest.php`).
- Avaliar Activity Log, notificações, Jobs e idempotência.

## Navegação

- [Componentes técnicos](doc:componentes-tecnicos)
- [Fase de conta e contexto](doc:fase-02-conta-e-contexto)
