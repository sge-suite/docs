---
id: painel-de-desenvolvimento
title: Painel de desenvolvimento
description: Índice estático das fases, enums, migrations, componentes, integrações e decisões do desenvolvimento do SGE.
type: reference-hub
status: maintained
visibility: public
tags: sge/desenvolvimento, sge/planejamento, sge/navegacao
related: fases-de-desenvolvimento, enums, migrations, componentes-tecnicos, backlog-e-decisoes
source_refs:
---

## Como ler

Este índice é uma fotografia editorial da documentação publicada. Os documentos vinculados continuam sendo a fonte de verdade; os status servem para navegação e acompanhamento, não substituem o contrato técnico.

**Como interpretar os status:** `implemented` indica que o artefato já existe no código; a integração com o domínio, as migrations e as Policies podem continuar pendentes. A suíte de testes atual cobre as fronteiras de segurança (`tests/Feature/`), conforme [Testes automatizados](doc:testes-existentes). `defined` indica contrato aprovado ainda não implementado; `planned` indica trabalho ainda não iniciado.

## Fases

Para a sequência e o andamento atuais, consulte [Fases de desenvolvimento](doc:fases-de-desenvolvimento).

- [Fase 00 — Preparação](doc:fase-00-preparacao) — **completed** — Checklist do ambiente, qualidade e fluxo de trabalho do projeto novo.
- [Fase 01 — Fundação de dados](doc:fase-01-fundacao-de-dados) — **in-progress** — Schema, Models, relações e factories implementados; validação de produção permanece pendente.
- [Fase 02 — Conta e contexto](doc:fase-02-conta-e-contexto) — **in-progress** — Contexto, `admin:create`, administração de contas/vínculos administrativos, troca própria de senha/e-mail e avisos implementados; configuração própria de dados pessoais de Discente e Supervisor implementada, incluindo endereço com busca por CEP; validações restantes da fase seguem pendentes.
- [Fase 03 — Activity Log](doc:fase-03-activity-log) — **completed** — Eventos Eloquent, autoria por vínculo e auditoria dos campos pessoais e profissionais implementados.
- [Fase 04 — Integração de e-mail](doc:fase-04-integracao-de-email) — **in-progress** — Pipeline em fila e avisos de abertura, avaliação, assinatura, execução, cancelamento e conclusão implementados; validação operacional, escopos de consulta adicionais e retenção institucional pendentes.
- [Fase 05 — Administração hierárquica](doc:fase-05-administracao) — **in-progress** — Administração global e gestão local de campi, cursos, tipos, usuários, vínculos e cadastros implementadas; validação automatizada pendente.
- [Fase 06 — Documentos](doc:fase-06-documentos) — **in-progress** — Templates, emissão/reprodução DOCX/PDF, assinatura e avisos implementados; registro operacional de documentos externos implementado.
- [Fase 07 — Abertura do estágio](doc:fase-07-abertura-do-estagio) — **in-progress** — Rascunho, envio, análise, correção, cadastros pendentes, aceite e integração documental implementados; base reproduzível dos novos cálculos implementada; validação operacional pendente.
- [Fase 08 — Estágio em andamento](doc:fase-08-estagio-em-andamento) — **in-progress** — Pausas, calendário, liberação, sincronização, cancelamento, atualização da previsão e aviso de término implementados. Vigências formais de jornada e base reproduzível dos novos cálculos implementadas. Resumo temporal do Setor pendente.
- [Fase 09 — Avaliação e conclusão](doc:fase-09-avaliacao-e-conclusao) — **in-progress** — Avaliação, notas e conclusão implementadas; validação funcional e operacional pendente.
- [Fases de desenvolvimento](doc:fases-de-desenvolvimento) — **in-progress** — Índice das fases executáveis do desenvolvimento do SGE.

## Filtros, exportações e relatórios

- **Etapa 1 · Estágios** — **implemented** — Intervalo inclusivo e ordenação por término previsto, combinados com busca e filtros do vínculo. [Consulta por término previsto](doc:fase-08-estagio-em-andamento#consulta-por-termino-previsto-e-exportacao-csv-de-estagios-e-concedentes).
- **Etapa 2 · Exportações CSV (Estágios e Concedentes)** — **implemented** — Exportação de 14 colunas em Estágios para Setor, Coordenação (incluindo orientandos) e Orientador, e exportação de 4 colunas de contatos em Partes concedentes para o Setor. [Consulta e exportação CSV](doc:fase-08-estagio-em-andamento#consulta-por-termino-previsto-e-exportacao-csv-de-estagios-e-concedentes).
- **Etapa 3 · Filtros complementares** — **implemented** — Carga horária informada em Avaliações do Supervisor e busca de destino em E-mails. [Comparação das listagens](doc:fase-08-estagio-em-andamento#filtros-complementares-comparados-com-o-legado).
- **Etapa 4 · Curso e Desempenho** — **implemented** — Indicadores, detalhamento e CSV com escopo por vínculo. PDF depende de necessidade de impressão. [Relatórios de estágio](doc:fase-08-estagio-em-andamento#relatorios-de-estagio).
- **Etapa 5 · Fluxo documental e Acompanhamento** — **implemented** — Situação, aditivos, cancelamentos (com unificação de motivos), tramitação mensal, prazo de liberação (incluindo aditivos) e prazo de conclusão disponíveis para o Setor. [Prazo e cobertura histórica](doc:fase-08-estagio-em-andamento#prazo-da-liberacao-e-cobertura-historica).

## Enums

- [Enum — AffiliationType](doc:enum-affiliationtype) — **implemented** — Tipos funcionais permitidos para um vínculo institucional do SGE.
- [Enum — BrazilianState](doc:enum-brazilianstate) — **implemented** — Unidades federativas usadas em Models e validações de cidades, feriados e pedidos de cadastro.
- [Enum — HolidayScope](doc:enum-holidayscope) — **implemented** — Escopo nacional, estadual ou municipal de um feriado.
- [Enum — EmailDeliveryAttemptStatus](doc:enum-emaildeliveryattemptstatus) — **implemented** — Estados usados pelo Job de entrega e pela Action de reprocessamento.
- [Enum — EmailMessagePurpose](doc:enum-emailmessagepurpose) — **implemented** — Finalidades dos fluxos de notificação, conta criada, novo vínculo e alteração de e-mail já implementados.
- [Enum — EmancipationEvidenceStatus](doc:enum-emancipationevidencestatus) — **implemented** — Cast e validação do Model `EmancipationEvidence`; upload privado e análise pelo Setor implementados.
- [Enum — EducationLevel](doc:enum-educationlevel) — **implemented** — Cinco níveis acadêmicos, com “Graduação” como rótulo de `undergraduate`.
- [Enum — SupervisorQualificationType](doc:enum-supervisorqualificationtype) — **implemented** — Distingue formação acadêmica e experiência profissional do supervisor.
- [Enum — EvaluationStatus](doc:enum-evaluationstatus) — **implemented** — Cast e validação do Model `SupervisorEvaluation`; fluxo de solicitação, resposta e análise implementado.
- [Enum — GeneratedDocumentOrigin](doc:enum-generateddocumentorigin) — **implemented** — Origem do documento registrado no processo de estágio.
- [Enum — GeneratedDocumentStatus](doc:enum-generateddocumentstatus) — **implemented** — Ciclo de vida de cada documento gerado ou registrado no estágio.
- [Enum — GeneratedDocumentType](doc:enum-generateddocumenttype) — **implemented** — Tipos de documentos registrados no processo de estágio.
- [Enum — InternshipCancellationRequestStatus](doc:enum-internshipcancellationrequeststatus) — **implemented** — Ciclo do pedido de cancelamento de estágio formalizado; solicitação, retirada e decisão implementadas.
- [Enum — InternshipRequestCorrectionStatus](doc:enum-internshiprequestcorrectionstatus) — **implemented** — Ciclo das correções por seção; devolução, resposta e nova análise implementadas.
- [Enum — InternshipRequestStatus](doc:enum-internshiprequeststatus) — **implemented** — Ciclo de rascunho, envio, análise, aceite, recusa e correção da solicitação de estágio.
- [Enum — InternshipStatus](doc:enum-internshipstatus) — **implemented** — Cast e validação de status no Model `Internship`; transições de liberação, execução, pausa, cancelamento e conclusão implementadas.
- [Enum — LegalCapacityDeclaration](doc:enum-legalcapacitydeclaration) — **implemented** — Declaração aplicável a menores; maioridade inferida da data de nascimento e evidência de emancipação analisada pelo Setor.
- [Enum — PartyDocumentType](doc:enum-partydocumenttype) — **implemented** — Tipo de documento de identificação da parte concedente.
- [Enum — RegistrationRequestStatus](doc:enum-registrationrequeststatus) — **implemented** — Ciclo das solicitações de cadastro de supervisor e parte concedente.

## Migrations

Sequência física dos arquivos em `database/migrations`; os números permanecem como identificadores das notas.

- [Migration base 01 — users](doc:migration-base-01-users) — **implemented** — Estado atual das tabelas de autenticação, reset de senha e sessões.
- [Migration base 02 — cache](doc:migration-base-02-cache) — **implemented** — Estado atual das tabelas de cache e locks do Laravel.
- [Migration base 03 — jobs](doc:migration-base-03-jobs) — **implemented** — Estado atual das filas, lotes e falhas de Jobs do Laravel.
- [Migration base 04 — activity_log](doc:migration-base-04-activity-log) — **implemented** — Estado atual da auditoria baseada no Spatie Activity Log.
- [Migration base 05 — media](doc:migration-base-05-media) — **implemented** — Estado atual do armazenamento de mídia polimórfica do Spatie Media Library.
- [Migration 01A — cities](doc:migration-01a-cities) — **implemented** — Catálogo local de cidades identificado pelo código IBGE, carregado pelo `CitySeeder` antes dos endereços.
- [Migration 22 — holidays](doc:migration-22-holidays) — **implemented** — Base persistida de feriados nacional, estadual e municipal, com importação BrasilAPI para nacionais e estaduais.
- [Migration 01 — addresses](doc:migration-01-addresses) — **implemented** — Base backend com cidade local, validação dos campos obrigatórios, Activity Log e cópia histórica; CEP obrigatório validado com PT-BR Validator, armazenado sem máscara e consultado na BrasilAPI com revisão nos formulários de campus.
- [Migration 02 — user_personal_data](doc:migration-02-user-personal-data) — **implemented** — Perfil pessoal, cargo/função e qualificações múltiplas de supervisor; CPF permanece na conta.
- [Migration 03 — campuses](doc:migration-03-campuses) — **implemented** — Tabela de campi; representante legal e cargo permanecem textuais no próprio campus.
- [Migration 04 — affiliations](doc:migration-04-affiliations) — **implemented** — Schema, Model, validação, factory, relações e Activity Log; contexto de sessão e seleção de vínculo estão implementados na Fase 02.
- [Migration 05 — notifications](doc:migration-05-notifications) — **implemented** — Tabela nativa do Laravel para notificações internas.
- [Migration 06 — email_messages](doc:migration-06-email-messages) — **implemented** — Snapshot imutável da mensagem de e-mail preparada para envio.
- [Migration 07 — email_delivery_attempts](doc:migration-07-email-delivery-attempts) — **implemented** — Histórico append-only das tentativas de transporte de e-mails.
- [Migration 09 — courses](doc:migration-09-courses) — **implemented** — Cursos por campus e dois vínculos coordenadores opcionais no cadastro inicial.
- [Migration 10 — course_id em affiliations](doc:migration-10-course-id-em-affiliations) — **implemented** — Curso obrigatório para vínculo discente por validação do Model.
- [Migration 11 — internship_types](doc:migration-11-internship-types) — **implemented** — Contrato dos tipos de estágio e suas regras configuráveis.
- [Migration 12 — granting_parties](doc:migration-12-granting-parties) — **implemented** — Contrato das partes concedentes reutilizáveis e seu endereço atual.
- [Migration 12A — supervisor_registration_requests](doc:migration-12a-supervisor-registration-requests) — **implemented** — Solicitações tipadas de cadastro de supervisor feitas durante a abertura.
- [Migration 12B — granting_party_registration_requests](doc:migration-12b-granting-party-registration-requests) — **implemented** — Solicitações tipadas de cadastro de parte concedente feitas durante a abertura.
- [Migration 13 — document_templates](doc:migration-13-document-templates) — **implemented** — Contrato do catálogo de templates DOCX do SGE.
- [Migration 14 — template_versions](doc:migration-14-template-versions) — **in-progress** — Versões DOCX privadas, com preservação após uso; validação no upload e integração com emissão disponíveis.
- [Migration 15 — internships](doc:migration-15-internships) — **in-progress** — Contrato do processo de estágio, referências atuais e snapshots históricos.
- [Migration 18 — supervisor_evaluations](doc:migration-18-supervisor-evaluations) — **implemented** — Schema, Model, factory e fluxo de avaliação do supervisor implementados.
- [Migration 19 — internship_requests](doc:migration-19-internship-requests) — **implemented** — Contrato da solicitação única de abertura de estágio preenchida pelo discente.
- [Migration 16 — generated_documents](doc:migration-16-generated-documents) — **implemented** — Contrato dos documentos gerados ou registrados no estágio.
- [Migration 17 — internship_pauses](doc:migration-17-internship-pauses) — **implemented** — Contrato das pausas de estágio e sua validação temporal.
- [Migration 19A — emancipation_evidences](doc:migration-19a-emancipation-evidences) — **implemented** — Histórico privado das provas de emancipação e sua análise manual.
- [Migration 20 — internship_request_corrections](doc:migration-20-internship-request-corrections) — **implemented** — Pendências operacionais que direcionam a edição da solicitação de estágio.
- [Migration 21 — internship_cancellation_requests](doc:migration-21-internship-cancellation-requests) — **implemented** — Pedidos rastreáveis de cancelamento de estágio formalizado feitos pelo discente.
- [Migration 22A — internship_calendar_overrides](doc:migration-22-internship-calendar-overrides) — **implemented** — Exceções de expediente específicas de um estágio.
- [Migration 23 — internship_work_schedules](doc:migration-23-internship-work-schedules) — **implemented** — Jornada semanal pactuada, preservada por vigência somente quando um aditivo formalizado a alterar.

## Componentes técnicos

- [Action — ResetUserPassword](doc:action-resetuserpassword) — **implemented** — Implementação do contrato Fortify para validar e salvar a nova senha.
- [Actions](doc:actions) — **in-progress** — Índice das Actions de aplicação que encapsulam operações de negócio.
- [Cast — CpfCast](doc:cast-cpfcast) — **implemented** — Cast Eloquent que valida CPF e armazena o documento sem máscara.
- [Cast — PhoneCast](doc:cast-phonecast) — **implemented** — Cast Eloquent que valida telefone fixo/celular com DDD e persiste somente os dígitos.
- [Casts](doc:casts) — **in-progress** — Índice dos casts Eloquent que transformam dados entre entrada, domínio e banco.
- [Concern — PasswordValidationRules](doc:concern-passwordvalidationrules) — **implemented** — Regras compartilhadas para criação/alteração e confirmação de senha.
- [Concern — ProfileValidationRules](doc:concern-profilevalidationrules) — **in-progress** — Trait de validação existente; a tela de Segurança usa regras próprias e o trait ainda precisa ser integrado/testado.
- [Concern — CityValidationRules](doc:migration-01a-cities) — **implemented** — Regras compartilhadas para código IBGE, nome e UF do catálogo local.
- [Concern — HolidayValidationRules](doc:migration-22-holidays) — **implemented** — Regras compartilhadas para data, nome, escopo, UF e cidade dos feriados.
- [Concerns](doc:concerns) — **in-progress** — Índice dos traits que centralizam regras reutilizáveis de validação.
- [Configuração e bootstrap](doc:configuracao-e-bootstrap) — **in-progress** — Mapa dos arquivos que inicializam a aplicação e configuram autenticação, locale, filas, cache e rotas.
- [Helper — BrazilianAddressHelper](doc:helper-brazilianaddresshelper) — **implemented** — Formatação de CEP brasileiro para apresentação.
- [Helper — BrazilianContactHelper](doc:helper-braziliancontacthelper) — **implemented** — Formatação de telefones brasileiros locais, com DDD e com DDI 55.
- [Helper — BrazilianDocumentHelper](doc:helper-braziliandocumenthelper) — **implemented** — Formatação de CPF e CNPJ brasileiros a partir de valores normalizados.
- [Helper — CurrencyHelper](doc:helper-currencyhelper) — **implemented** — Formatação de valores monetários usando locale e moeda configurados.
- [Helper — DateHelper](doc:helper-datehelper) — **implemented** — Formatação de datas e horários com timezone configurado na aplicação.
- [Helper — DigitsHelper](doc:helper-digitshelper) — **implemented** — Normalização de valores para uma sequência de dígitos.
- [Helper — Funções globais](doc:helper-funcoes-globais) — **implemented** — Funções globais carregadas pelo Composer que delegam a helpers de domínio.
- [Helper — NumberToWordsHelper](doc:helper-numbertowordshelper) — **implemented** — Conversão determinística de números e valores em reais para texto por extenso.
- [Helpers](doc:helpers) — **in-progress** — Índice dos helpers de formatação, normalização e apresentação do SGE.
- [Model — User](doc:model-user) — **in-progress** — Conta autenticável, autoria no Activity Log, recuperação de senha enfileirada, relações e identificação editável pela administração; configuração própria do perfil pessoal implementada para Discente e Supervisor, com autorização por vínculo selecionado.
- [Provider — AppServiceProvider](doc:provider-appserviceprovider) — **implemented** — Auditoria, integridade de `activity_log`, proteção Eloquent, locale, timezone e moeda.
- [Provider — FortifyServiceProvider](doc:provider-fortifyserviceprovider) — **implemented** — Configuração atual de Actions, telas e rate limiting de autenticação do Fortify.
- [Providers](doc:providers) — **in-progress** — Índice dos Service Providers que configuram autenticação, locale, moeda e comportamento Eloquent.
- [Desenvolvimento — Checklist de funcionalidade](doc:desenvolvimento-checklist-de-funcionalidade) — **maintained** — Checklist reutilizável para implementar qualquer funcionalidade ou regra do SGE.
- [Schedules](doc:schedules) — **in-progress** — Limpeza temporária, sincronização da execução, preparação do calendário, resumo diário de solicitações e aviso de término implementados. Resumo temporal de estágios para o Setor pendente.
- [Service — InternshipEndDateCalculator](doc:service-internshipenddatecalculator) — **in-progress** — Cálculo e recálculo da previsão ao salvar alterações do estágio implementados; base reproduzível dos novos cálculos e vigência formal de jornada implementadas; validação operacional pendente.
- [Service — InternshipGradeCalculator](doc:service-internshipgradecalculator) — **implemented** — Cálculo das contribuições do supervisor e consolidação das notas.
- [Services](doc:services) — **in-progress** — Índice dos serviços de domínio existentes; funções ainda sem integração estão identificadas como pendentes.
- [Testes automatizados](doc:testes-existentes) — **maintained** — Suíte retomada em `tests/Feature/` (77 testes Pest cobrindo segurança e regressões de QA); expansão funcional segue pendente.

## Integrações

- [E-mails, notificações e entregas](doc:e-mails-notificacoes-e-entregas) — **in-progress** — Pipeline e avisos de abertura, avaliação, assinatura, execução, término previsto, cancelamento e conclusão implementados. Validação operacional, escopos adicionais e retenção pendentes.
- [Geração de documentos DOCX e variáveis](doc:geracao-de-documentos-docx-e-variaveis) — **implemented** — Emissão e reprodução histórica DOCX/PDF, versões imutáveis, autorização e catálogo de variáveis.

## Decisões

- [Backlog e decisões](doc:backlog-e-decisoes) — **in-progress** — Decisões aprovadas e assuntos ainda pendentes no planejamento do SGE.
- [Cadastros pendentes de supervisor e concedente](doc:cadastros-pendentes-de-supervisor-e-concedente) — **implemented** — Propostas e análise pelo Setor integradas à abertura; associação é exigida antes do aceite.

- [Calendário de feriados](doc:calendario-de-feriados) — **implemented** — Importação anual automática nacional/27 UFs, recorrências municipais fixas, cadastro manual, solicitação de cadastro de feriado/recorrência municipal pelo Setor de Estágio ao Administrador do Sistema, autorização, auditoria e busca por nome.
