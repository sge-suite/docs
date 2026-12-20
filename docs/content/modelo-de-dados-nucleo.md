---
id: modelo-de-dados-nucleo
title: Modelo de dados — Núcleo
description: Relações centrais entre cadastros, solicitações, estágios, documentos e avaliações.
type: data-model
status: observed
visibility: public
tags: sge/modelagem, sge/mermaid
related: modelo-de-dados-acesso, modelo-de-dados-historico, ciclos-de-status
source_refs:
diagram: modelo-nucleo-identidade
---
> [!info] Nível deste diagrama
> Este é um recorte do modelo lógico relacional publicado. Ele mostra tabelas, colunas-chave e relações; o contrato completo de campos, índices e nulabilidade fica em uma única fonte técnica, evitando duplicação no diagrama.

## Identidade, cidades, endereços e cadastros

{{diagram:modelo-nucleo-identidade}}

| Entidade | Responsabilidade |
| --- | --- |
| `users` | identidade autenticada e credenciais |
| `user_personal_data` | Dados pessoais atuais, telefone e cargo/função compartilhados por usuário; CPF permanece em `users` |
| `supervisor_qualifications` | várias formações acadêmicas e experiências profissionais por pessoa supervisora |
| `cities` | catálogo local de municípios por código IBGE e UF |
| `addresses` | endereços atuais e cópias históricas usadas por estágios |
| `affiliations` | função institucional, campus e e-mail contextual; a Migration 10 adiciona `course_id` obrigatório para vínculos de discente |
| `campuses` e `courses` | escopo acadêmico e administrativo |
| `internship_types` | regras de carga e notas, além dos anos/semestres de acesso permitidos para o curso |
| `granting_parties` | cadastro atual da concedente, vinculado a um campus; CPF/CNPJ podem se repetir e os dados locais não são compartilhados |

Uma pessoa possui uma conta e quantos vínculos forem necessários. O vínculo ativo, e não a conta isolada, define o contexto usado por Gates e Policies.

## Da solicitação ao estágio

{{diagram:modelo-nucleo-solicitacao}}

- Existe uma solicitação por processo iniciado pelo discente; devoluções editam o mesmo registro. O envio exige todos os campos obrigatórios; rascunhos incompletos podem ser salvos e retomados.
- Evidências de emancipação são registros privados, analisados manualmente pelo Setor.
- O estágio nasce apenas após o aceite da solicitação e preserva FKs e snapshots dos dados aprovados. O Discente escolhe o orientador no formulário; o Setor pode confirmar ou alterar a associação no aceite.
- Correções posteriores atualizam somente os campos autorizados e não apagam documentos ou estados anteriores.

## Execução, formalização e conclusão

{{diagram:modelo-nucleo-execucao}}

| Conjunto | Regra central |
| --- | --- |
| jornada inicial, vigências por aditivo, pausas, calendário e exceções | determinam a previsão atualizada; vigências por aditivo assinado e histórico reproduzível dos cálculos estão integrados |
| templates e versões | preservam o modelo usado em cada geração |
| documentos | mantêm origem, versão, estado e snapshot; o arquivo final é temporário |
| avaliação do supervisor | reutiliza o mesmo formulário em `Draft` ou `Returned` |
| notas | supervisor é calculada; relatório e apresentação são lançadas pelo orientador |
| cancelamento | exige pedido e decisão do Setor, preservando o histórico |

## Regras de integridade

- Dados atuais relacionam-se por FK; valores usados em um processo histórico são congelados em snapshots.
- A jornada inicial é pactuada na abertura e pode ser ajustada pelo Setor antes da liberação; depois dela, não é reescrita pela edição atual. Novas vigências de jornada após aditivo assinado são aplicadas preservando dias já cumpridos e mantendo o histórico reproduzível dos cálculos.
- Templates usados não são alterados; uma mudança cria nova versão.
- `Submitted` e `Approved` bloqueiam a avaliação; `Returned` reabre o mesmo registro.
- O Activity Log registra alterações relevantes, mas não substitui tabelas de domínio.

## Leituras relacionadas

- [Conta, vínculos e autorização](doc:modelo-de-dados-acesso).
- [Snapshots, logs e mensagens](doc:modelo-de-dados-historico).
- [Estados e transições](doc:ciclos-de-status).
- [Modelagem de dados](doc:modelagem-de-dados).
