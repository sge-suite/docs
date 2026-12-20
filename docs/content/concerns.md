---
id: concerns
title: Concerns
description: Índice dos traits que centralizam regras reutilizáveis de validação.
type: technical-hub
status: maintained
visibility: public
tags: sge/desenvolvimento, sge/validacao, sge/checklist
related: concern-passwordvalidationrules, concern-profilevalidationrules, migration-01a-cities, migration-01-addresses, migration-22-holidays, componentes-tecnicos, fase-02-conta-e-contexto
source_refs:
---
Concerns devem conter regras coesas e reutilizáveis, sem conhecer uma tela específica. Cada método precisa deixar claro quando é usado e quais mensagens/contratos produz.

## Inventário

22 traits em `app/Concerns/`:

- [`AddressValidationRules`](doc:migration-01-addresses) — cidade existente e campos textuais obrigatórios de endereço, aplicada ao salvar `Address`; CEP obrigatório validado com `FormatoCep` do PT-BR Validator.
- `AdministrativeAffiliationValidationRules` — regras de validação para vínculo administrativo.
- `AffiliationValidationRules` — regras compartilhadas de vínculo.
- `CampusAffiliationValidationRules` — regras de validação para vínculo de campus.
- `CampusValidationRules` — regras de validação para campus.
- [`CityValidationRules`](doc:migration-01a-cities) — código IBGE, nome e UF, aplicado ao model `City`, ao `CitySeeder` e à coleta do catálogo.
- `GrantingPartyValidationRules` — regras de validação para concedente.
- `HandlesSearchFailures` — tratamento padronizado de falhas em buscas.
- `HasOwnedAddresses` — comportamento compartilhado para models com endereços próprios.
- [`HolidayValidationRules`](doc:migration-22-holidays) — data, nome, escopo, UF e cidade, aplicado ao model `Holiday` e à importação da BrasilAPI.
- `InteractsWithAddressLookup` — integração de busca de endereço por CEP em componentes.
- `InteractsWithCsvImport` — comportamento compartilhado para upload e importação CSV.
- `InteractsWithSupervisorQualifications` — gerenciamento de qualificações profissionais do supervisor.
- `InternshipRequestValidationRules` — regras de validação para solicitações de estágio.
- `InternshipTypeManagementValidationRules` — regras de gestão para tipos de estágio.
- `InternshipTypeValidationRules` — regras de validação para tipo de estágio.
- `OwnPersonalDataValidationRules` — regras de validação para dados pessoais do próprio usuário.
- [`PasswordValidationRules`](doc:concern-passwordvalidationrules) — senha nova e senha atual.
- [`ProfileValidationRules`](doc:concern-profilevalidationrules) — nome e e-mail de perfil.
- `SearchesSelectOptions` — busca de opções para campos de seleção.
- `SupervisorProfessionalDataValidationRules` — regras para dados profissionais de supervisor.
- `UserPersonalDataValidationRules` — regras de validação para dados pessoais de usuário.

## Checklist comum

- Manter regras compartilhadas em um único lugar.
- Testar cada método do trait via a classe que o consome.
- Não colocar persistência, autorização ou efeitos colaterais no concern.
- Atualizar a documentação quando um campo ou requisito mudar.

## Navegação

- [Componentes técnicos](doc:componentes-tecnicos)
- [Fase de conta e contexto](doc:fase-02-conta-e-contexto)
