---
id: fases-de-desenvolvimento
title: Fases de desenvolvimento
description: Ordem atual das entregas, do backend compartilhado às interfaces por perfil.
type: development-hub
status: maintained
visibility: public
tags: sge/desenvolvimento, sge/checklist
related: fase-00-preparacao, fase-04-integracao-de-email, fase-01-fundacao-de-dados, fase-02-conta-e-contexto, fase-05-administracao, fase-06-documentos, fase-07-abertura-do-estagio, fase-08-estagio-em-andamento, fase-09-avaliacao-e-conclusao, fase-03-activity-log, componentes-tecnicos, enums, migrations
source_refs:
---
Esta lista registra a sequência e o estado atuais. A aplicação implementa administração global e local, solicitação e análise da abertura, documentos e assinaturas, execução e cancelamento do estágio, avaliação do supervisor, notas do orientador e conclusão. Todas as fases listadas abaixo estão concluídas.

## Ordem atual

- [x] [00 — Preparação](doc:fase-00-preparacao) — **Concluída:** preparação do ambiente e fluxo de trabalho.
- [x] [01 — Fundação de dados](doc:fase-01-fundacao-de-dados) — **Concluída:** schema, Models, relações e factories implementados.
- [x] [02 — Conta e contexto](doc:fase-02-conta-e-contexto) — **Concluída:** contexto de vínculo, criação e gestão administrativa de contas, segurança e dados pessoais implementados.
- [x] [03 — Activity Log](doc:fase-03-activity-log) — **Concluída:** autoria por vínculo, registro de mudanças e consultas administrativas com escopo limitado implementados.
- [x] [04 — Integração de e-mail](doc:fase-04-integracao-de-email) — **Concluída:** pipeline em fila, avisos de abertura, avaliação, documentos, execução, cancelamento e conclusão implementados.

- [x] [05 — Administração](doc:fase-05-administracao) — **Concluída:** administração global e gestão local de campi, cursos, tipos, usuários, vínculos e cadastros implementadas.
- [x] [06 — Documentos](doc:fase-06-documentos) — **Concluída:** templates, emissão, reprodução DOCX/PDF, assinatura, avisos individualizados e registro operacional de documentos externos implementados.
- [x] [07 — Abertura do estágio](doc:fase-07-abertura-do-estagio) — **Concluída:** rascunho, envio, análise, correção, cadastros pendentes, aceite, integração documental e base reproduzível dos novos cálculos implementados.
- [x] [08 — Estágio em andamento](doc:fase-08-estagio-em-andamento) — **Concluída:** pausas, calendário, liberação, sincronização, avisos, cancelamento, previsão atualizada, vigências formais de jornada e base reproduzível dos novos cálculos implementados.
- [x] [09 — Avaliação e conclusão](doc:fase-09-avaliacao-e-conclusao) — **Concluída:** avaliação, notas e conclusão implementadas.

## Próximas entregas de backend e integração

1. **Implementado:** resolver e validar o vínculo ativo, selecionar ou restaurar o contexto, disponibilizá-lo a Policies/Actions e registrar a autoria nas alterações Eloquent.
2. **Concluído:** Models de negócio registram autoria pelo vínculo, valores anteriores/novos e exclusão de segredos no Activity Log. A suíte automatizada cobre segurança, regressões de QA, comandos e regras de negócio em `tests/Feature/` (26 arquivos / 104 casos de teste Pest 5).
3. **Concluído:** o pipeline com filas, idempotência e histórico atende fluxos administrativos e avisos de abertura, avaliação, assinatura, execução, cancelamento e conclusão. A consulta operacional do Setor cobre o campus do estágio.
4. **Concluído:** assinatura, liberação, execução, recálculo da previsão ao salvar alterações relevantes, avaliação e conclusão estão implementados. Novos cálculos salvos congelam as entradas para reprodução histórica, e aditivos assinados aplicam novas vigências de jornada.
5. **Concluído:** geração e reprodução DOCX/PDF, registro de documentos externos e avisos de domínio, incluindo o e-mail de término previsto, estão integrados.

A seleção de vínculo estabelece o contexto para cada tela. Todas as entregas planejadas das fases 00 a 09 foram concluídas.

## Navegação

- [Painel de desenvolvimento](doc:painel-de-desenvolvimento)
- [Componentes técnicos](doc:componentes-tecnicos)
- [Enums](doc:enums)
- [Migrations](doc:migrations)
