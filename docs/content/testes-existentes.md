---
id: testes-existentes
title: Testes automatizados
description: Estado atual da suíte e decisão sobre validação automatizada antes da produção.
type: technical-reference
status: maintained
visibility: public
tags: sge/desenvolvimento, sge/testes, sge/checklist
related: desenvolvimento-checklist-de-funcionalidade, fases-de-desenvolvimento
---

## Estado atual

A suíte de testes cobre fronteiras de segurança, regressões de QA, comandos e regras de negócio em `tests/Feature/` usando **Pest 5** e `LazilyRefreshDatabase` (`tests/Pest.php`), totalizando **26 arquivos / 104 casos de teste Pest** (73 declarações `test()`/`it()`) executados com `./vendor/bin/sail artisan test --compact`.

### Cobertura implementada

- **Headers HTTP e proteção de sessão:** `SecurityHeadersTest` (headers globais, `HSTS` em produção HTTPS e preservação de headers restritos) e `Livewire/Settings/SecurityTest` (`session()->regenerate()` ao trocar senha e throttling de senha atual).
- **Rate limiting e confirmação de senha:** `ThrottledCurrentPasswordTest`, `SecurityRateLimitingTest` (`throttle:15,1` em CSVs, `throttle:20,1` em downloads de documentos, `throttle:10,1` em backups) e `Livewire/Users/FormFieldsTest` (`lookupCpf` com limite de 20 consultas/min e ocultação de PII cross-campus).
- **Autorização, isolamento cross-campus e Livewire:** `SectorCommandPaletteSearchTest` (exclusão de `draft`/`withdrawn` no índice e reautorização via `Gate` no PostgreSQL), `CreateCampusAffiliationTest` e `SyncSupervisorQualificationsTest` (preservação não destrutiva de dados/qualificações fora do escopo `UserPolicy::update`), e `Livewire/Backups/IndexTest` (`RequirePassword` persistente e `#[Locked]` em `$deletingFilename`).
- **Backups e exposição de dados:** `BackupManagerTest`, `RunSystemBackupTest` (exigência de `BACKUP_ARCHIVE_PASSWORD` em produção) e `SensitiveAttributesHiddenTest` (`#[Hidden]` em `Internship`, `GeneratedDocument`, `UserPersonalData` e `SupervisorRegistrationRequest`, além da allowlist `allowed_extensions` na Media Library).
- **Regras de negócio de estágio, avaliação e endereços:** `EvaluationZeroWeightTest` (peso zero em avaliação e conceitos zerados), `InternshipMinimumAgeTest` (idade mínima de 16 anos avaliada na data de início), `AddressComplementTest` (complemento opcional em endereços, cópia histórica e variáveis de documento), `InternshipStartLeadTimeTest` (prazo mínimo configurável e sobrescrita por campus), `InternshipEndDateRecalculationTest` (recálculo por mudança de jornada, data inicial, pausas, horas restantes e `calculationSnapshot`), `SupervisorEvaluationLiveGradeTest` (prévia ao vivo idêntica ao cálculo do servidor) e `SupervisorEvaluationIncompleteHoursTest` (aceite com prorrogação pelo saldo faltante, auditoria, `calculationSnapshot` e devolução sem alterar datas).
- **Regressões de QA, acesso direto e conformidade:** `DirectUrlAuthorizationTest` (`403 Forbidden` em 15 rotas administrativas/setor acessadas por Discente), `Livewire/DeletionUpdatesListingTest` (exclusão com senha, redirecionamento completo e listagem atualizada em cursos, tipos de estágio e concedentes), `QaRegressionsTest` (calendário sem `rules` no snapshot, início de análise sem `birth_date`, aviso de coordenador sem curso, data passada em feriados, limite de 150 caracteres em cursos e validação em rodada única de tipos de estágio) e `NoEmojisInApplicationTest` (proibição de emojis Unicode em todo o código).
- **Comandos, rotas e middleware:** `Console/FetchCitiesTest.php` (importação de cidades), `HomeRedirectTest.php` (redirecionamento da página inicial) e `Http/Middleware/RejectEmojiInputTest.php` (rejeição de emojis em entradas HTTP).

## Conferências complementares

Manter formatação com `./vendor/bin/sail composer run lint:check` (Pint), compilação de views Blade (`php artisan view:cache`), `composer audit` / `npm audit` e build do frontend (`npm run build`). Esse conjunto fecha o escopo atual da suíte automatizada em `tests/Feature/`.
