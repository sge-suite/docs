---
id: fase-02-conta-e-contexto
title: Fase 02 — Conta e contexto
description: Checklist de autenticação, vínculos ativos e configurações próprias.
type: development-phase
status: in-progress
visibility: public
tags: sge/desenvolvimento, sge/autenticacao, sge/checklist
related: modelo-de-dados-acesso, e-mails-notificacoes-e-entregas, fluxos-principais, fase-03-activity-log, fase-05-administracao
source_refs: https://github.com/sge-suite/sge/blob/master/app/Support/ActiveAffiliationContext.php, https://github.com/sge-suite/sge/blob/master/app/Http/Middleware/RequireActiveAffiliation.php, https://github.com/sge-suite/sge/blob/master/app/Http/Controllers/AffiliationSelectionController.php, https://github.com/sge-suite/sge/blob/master/app/Console/Commands/CreateAdmin.php, https://github.com/sge-suite/sge/blob/master/resources/views/pages/settings/%E2%9A%A1security.blade.php, https://github.com/sge-suite/sge/blob/master/resources/views/pages/%E2%9A%A1dashboard.blade.php, https://github.com/sge-suite/sge/blob/master/resources/views/components/dashboard-header.blade.php, https://github.com/sge-suite/sge/blob/master/resources/views/components/dashboard-metric.blade.php, https://github.com/sge-suite/sge/blob/master/app/Actions/GetSupervisorDashboard.php, https://github.com/sge-suite/sge/blob/master/app/Actions/GetInternshipOfficeDashboard.php, https://github.com/sge-suite/sge/blob/master/app/Support/NotificationInbox.php, https://github.com/sge-suite/sge/blob/master/resources/views/components/notifications/%E2%9A%A1navigation.blade.php, https://github.com/sge-suite/sge/blob/master/resources/views/components/theme-toggle.blade.php, https://github.com/sge-suite/sge/blob/master/resources/views/partials/head.blade.php, https://github.com/sge-suite/sge/blob/master/routes/settings.php
updated: 2026-12-10
---
Referências: [modelo de acesso](doc:modelo-de-dados-acesso), [E-mails, notificações e entregas](doc:e-mails-notificacoes-e-entregas) e [fluxo de login](doc:fluxos-principais#1-acesso-e-vinculo).

O contexto de vínculo ativo, a proteção do painel, a seleção e troca de vínculo, `admin:create` e as configurações próprias de senha e e-mail estão implementados. O Administrador do Sistema também pode cadastrar contas e vínculos administrativos pela interface, na [Fase 05](doc:fase-05-administracao). As configurações próprias de Discente e Supervisor estão implementadas na aba **Dados pessoais**, com perfil único compartilhado pela conta.

## Login e recuperação de senha

- [x] Configurar Fortify para autenticar por `users.email`.
- [x] Disponibilizar “Esqueci minha senha” com link de uso único e expiração pelo broker do Fortify.
- [x] Não persistir o envio de recuperação de senha nas tabelas de mensagens e tentativas.
- [ ] Impedir token, URL e conteúdo sensível em logs.
- [x] Aplicar senha de 8–64 caracteres, maiúsculas/minúsculas, número, símbolo e verificação contra senhas comprometidas nos fluxos existentes.
- [ ] Testar solicitação, renderização e redefinição com link válido.
- [ ] Completar testes de link expirado, reutilizado e solicitação repetida.

## Criação de conta

- [x] Disponibilizar `php artisan admin:create` para criar uma conta com seu primeiro vínculo ativo de Administrador do Sistema ou adicionar esse vínculo a uma conta encontrada pelo CPF. O comando pode ser executado mesmo quando já existe outro Administrador do Sistema ativo.
- [x] Solicitar primeiro o CPF com 11 dígitos sem pontuação. Se a conta não existir, pedir nome, e-mail e registro institucional; o mesmo e-mail é salvo na conta e no primeiro vínculo. Se a conta já existir para o CPF, conservar seus dados e pedir somente o e-mail do novo vínculo e o registro institucional. O vínculo de Administrador do Sistema não recebe campus nem curso. O comando nunca pede senha: gera uma senha aleatória desconhecida e enfileira um convite para a pessoa solicitar o link de definição de senha.
- [x] Validar cada entrada antes de avançar no `admin:create`: validar CPF, barrar no campo CPF quando a conta já tem Administrador do Sistema ativo e verificar o registro institucional antes de pedir confirmação. Matrículas só podem se repetir entre vínculos da mesma pessoa, inclusive quando o vínculo existente está desativado. Para uma conta nova, exigir e-mail ainda não usado e compartilhá-lo com o primeiro vínculo. Ao adicionar vínculo a uma conta existente, preservar os dados da conta e enfileirar aviso para `users.email` e `affiliations.email`; se os endereços forem iguais, enviar apenas um aviso. O aviso leva ao login. As gravações são transacionais; o Activity Log identifica o ator como `terminal` e exclui senha/hash.
- [x] Não exigir confirmação ou código de verificação de e-mail para o bootstrap inicial.
- [x] Implementar a criação de contas e vínculos administrativos pela interface do Administrador do Sistema; consultar o CPF antes do envio, preservar a conta existente e reutilizar a Action transacional do `admin:create`. Ver [Fase 05](doc:fase-05-administracao).
- [x] No `admin:create`, salvar o conteúdo renderizado do convite e do aviso de novo vínculo junto às tentativas, sem incluir senha, token ou URL assinada. O convite informa o primeiro vínculo e leva à recuperação com o e-mail preenchido para solicitar a definição da senha; o aviso de vínculo novo leva ao login.


## Seleção de vínculo

- [x] Carregar vínculos ativos depois da autenticação.
- [x] Bloquear acesso funcional sem vínculo ativo.
- [x] Selecionar automaticamente um único vínculo e exibir escolha para vários.
- [x] Armazenar vínculo atual na sessão.
- [x] Permitir troca sem novo login. Com exatamente dois vínculos ativos, o menu troca diretamente para o outro por POST autenticado com CSRF e mostra toast Flux com o novo contexto no painel. Com mais de dois, mantém a tela de escolha. A quantidade e a posse são revalidadas no servidor; se o cenário mudar ou não houver seleção válida, retorna à tela de escolha.
- [x] Atualizar contexto de autorização, campus e `last_used_at`.
- [x] Registrar middleware/serviço único para resolver o vínculo ativo em cada requisição.
- [x] Registrar o vínculo usado em ações relevantes.

> [!info] Contexto implementado

### Identificação dos vínculos na navegação

A escolha apresenta papel, campus (ou escopo global), curso e matrícula quando informados, e-mail do próprio vínculo e seu número identificador no formato `#ID`, sem o texto “Vínculo”. A busca do seletor considera essa identificação completa, e a opção atualmente selecionada recebe a indicação **Em uso**. O número do vínculo distingue opções mesmo quando os demais dados coincidem; não é usado para ampliar o acesso. O e-mail da conta continua identificado separadamente no menu da pessoa.

Os dados da atuação ficam em **Contexto atual**, dentro do menu do usuário no computador e no celular. O menu tem largura limitada à tela e apresenta papel, campus, curso, matrícula e e-mail em linhas que podem quebrar; esses dados não ocupam o cabeçalho da página. Quando ainda é necessário escolher um vínculo, informa essa pendência sem apresentar uma opção como ativa. Com exatamente dois vínculos e uma seleção válida, o menu informa **Trocar para [papel]** e mostra a identificação completa do destino; o aviso após a troca também o identifica. Sem seleção válida ou com mais opções, o menu leva à escolha.

Os layouts recebem os vínculos ativos da própria conta por um View Composer, com campus e curso carregados antecipadamente e compartilhados entre os menus. A mudança é de apresentação: seleção, troca por POST com CSRF, revalidação no servidor, escopo das Policies, `last_used_at` e proteção de alterações não salvas permanecem nos fluxos existentes. Não há novas permissões, armazenamento no navegador ou alterações nos destinatários de e-mail.

No contexto Discente ativo, o menu inclui **Locais de estágio** junto de **Minhas solicitações** e **Meus estágios**. O item abre a [consulta de concedentes ativas do campus](doc:matriz-de-autorizacao#consulta-de-locais-de-estagio).

## Caixa de notificações do contexto

A navegação no computador e no celular inclui **Notificações** e o contador de não lidas somente quando o vínculo selecionado é um vínculo ativo e autorizado do Setor de Estágios. A central fixa esse contexto ao abrir e recusa ações de um componente antigo após troca de vínculo; a navegação monta um contador novo para o vínculo escolhido. Filtros, paginação e avisos não combinam outros vínculos da mesma conta nem destinatários `User`. Os demais vínculos, inclusive Administrador, não acessam a central nem seus avisos antigos. Campus desativado mantém a leitura da própria caixa conforme `AffiliationPolicy::viewNotifications`.

As ações explícitas de leitura preservam o histórico e a autoria pelo vínculo, sem afetar envio ou leitura de e-mail. A central mostra apenas links conhecidos com recurso e Policy autorizados; receber um aviso não concede acesso ao destino. Veja [Central de notificações internas](doc:e-mails-notificacoes-e-entregas#central-de-notificacoes-internas).

## Painel conforme o vínculo selecionado

Todos os painéis reutilizam `dashboard-header` e `dashboard-metric`: título “Painel”, contexto e atalhos no topo, indicadores com a mesma apresentação e seções de acompanhamento abaixo. As grades se adaptam à largura da tela e seguem o tema claro ou escuro. Os dados vêm somente do vínculo selecionado; possuir outro vínculo na mesma conta não combina os escopos.

| Vínculo | Informações e ações relevantes |
| --- | --- |
| Administrador do Sistema | Totais globais de contas, vínculos e campi; distribuições de vínculos, estágios e documentos; pendências globais; atalhos para usuários e campi. |
| Setor de Estágios | Indicadores do campus; filas de documentos aguardando assinatura, início previsto já passado sem liberação, solicitações para analisar e términos previstos; atalhos para solicitações, estágios e avaliações. |
| Discente | Correções e rascunhos antes das últimas atualizações, com próxima ação por registro; solicitações aguardando o Setor, estágios e conclusões do próprio vínculo. |
| Supervisor | Avaliações devolvidas, por preencher, enviadas e aceitas; tabelas das situações pendentes, com correções primeiro e acesso à avaliação conforme a Policy. |
| Orientador | Notas acadêmicas pendentes com acesso ao lançamento; totais e últimas atualizações dos estágios sob sua orientação. |
| Coordenador de Curso | Totais e últimas atualizações dos estágios dos cursos coordenados e das orientações já autorizadas pela Policy. |
| Direção de Ensino | Totais e últimas atualizações dos estágios do campus, para acompanhamento. |

Os painéis de acompanhamento reutilizam as tabelas já usadas nas listagens. O Discente não recebe os dados globais de administração, e o Supervisor não recebe acesso à página de detalhes do estágio: abre a avaliação autorizada. Sem uma consulta de domínio disponível, o painel explica essa condição sem criar contadores ou atalhos sem permissão. Indicadores resumem registros; não representam aprovação nem alteração automática de estado.

### Notas pendentes do Orientador

Antes das últimas atualizações, o painel apresenta até cinco estágios autorizados por `InternshipPolicy::updatableAdvisorGradesQuery`, a mesma consulta usada por `updateAdvisorGrades`: vínculo selecionado de Orientador exatamente associado ao estágio, campus e curso ativos, orientação ativa e estágio não cancelado. Coordenação e Direção não recebem essa fila, mesmo que a conta possua outro vínculo de Orientador. Estágios concluídos continuam elegíveis, pois a regra atual permite lançar suas notas.

Uma pendência exige relatório ou apresentação `null` com peso maior que zero no snapshot. Zero é nota válida; componentes de peso zero não exigem lançamento. Os três pesos precisam ser inteiros entre zero e dez e somar dez; snapshots sem essa configuração ficam fora da fila e continuam consultáveis na listagem geral. A consulta usa o JSON do PostgreSQL, sem recalcular notas.

A ordenação usa término previsto crescente e número do estágio crescente como desempate: não há prazo específico de lançamento acadêmico registrado. São exibidos discente, número, tipo, término previsto e componentes faltantes. **Lançar notas** abre `internships.show#grades-heading`. O total e a quantidade excedente informam se há mais resultados; **Ver todos os estágios** abre a listagem geral paginada existente, sem filtro novo. A seção fica oculta quando não há pendências; totais e acompanhamento geral permanecem.

### Filas do Setor

As duas filas consultam somente estágios de cursos do campus selecionado, limitam a cinco estágios cada e mostram total e excedente. Os links **Ver todos os estágios** abrem a listagem geral paginada existente, sem novo filtro. Número, discente, tipo, situação do estágio e data de referência identificam cada pendência. Campus desativado mantém consulta e aviso de somente leitura; nenhum botão dessas filas grava dados ou amplia as permissões das telas de destino.

- **Documentos aguardando assinatura:** inclui estágios com ao menos um documento em `AwaitingSignature`, inclusive aditivos. Documento apenas `Generated`, assinado ou cancelado não basta; o status `AwaitingSignatures` do estágio também não basta sem documento pendente. A linha diferencia a situação do documento da situação do estágio. O modelo registra conferência documental conjunta, sem assinatura individual por pessoa. A ordenação usa a menor `updated_at` entre os documentos pendentes, com desempate pelo número do estágio; essa atualização não é apresentada como data de disponibilização ou prazo. **Ver documentos** abre `internships.show#internship-documents`.
- **Início previsto já passou:** exige `planned_start_date` anterior a hoje no fuso `app.timezone`, `released_at` ausente e situação `PendingFormalization`, `AwaitingSignatures` ou `PendingCorrection`. Exclui início previsto para hoje e estágios já liberados, em execução, pausados, concluídos ou cancelados. Ordena pelo início previsto crescente e número crescente. **Consultar estágio** abre `internships.show`, onde permanecem os fluxos existentes de formalização, correção e liberação.

As filas não alteram situações por tempo, não enviam avisos e ficam ocultas quando vazias. O acompanhamento de solicitações e términos permanece. O antigo botão com a contagem de estágios em `AwaitingSignatures` foi substituído pela fila documental para evitar confundir as duas situações; o acesso aos liberados permanece.

### Próximas ações do Discente

Antes das últimas atualizações, **Suas próximas ações** apresenta até três solicitações do vínculo discente selecionado em `PendingCorrection` ou `Draft`. As devolvidas vêm primeiro; dentro de cada grupo, ordena por `updated_at` crescente e número crescente. O total do indicador e a mensagem de excedente mostram quando há outras solicitações; a listagem geral **Minhas solicitações** permanece paginada.

A tabela compartilhada apresenta situação e botão por registro: **Corrigir solicitação** ou **Continuar preenchimento**, com acesso a `internship-requests.show`. Os IDs editáveis são consultados em lote pela mesma `InternshipRequestPolicy::updatableQuery` usada por `update`, sem autorização genérica de criação como único critério e sem consulta por linha. Campus ou curso desativado mantém a consulta com **Consultar solicitação**, sem oferecer edição.

Os três registros destacados são excluídos da consulta das últimas atualizações; outras solicitações, inclusive pendências além do limite, podem aparecer ali pela atualização decrescente. Os três estágios mais recentes e os indicadores de espera pelo Setor e conclusão permanecem. Sem rascunhos ou correções, a seção de ações não é renderizada. Datas usam os helpers do SGE e nenhuma solicitação muda de situação ao abrir o painel.

## Configurações próprias

- [x] Exibir o e-mail da conta sem edição em Perfil, com link para Segurança. Em Segurança, exigir confirmação de senha para acessar a página e pedir a senha atual (com rate limiting de 5 tentativas/minuto via `ThrottledCurrentPassword`) e duas entradas iguais do novo e-mail no formulário de troca; na alteração de senha, regenerar o ID da sessão (`session()->regenerate()`). Validar formato e unicidade, normalizar o endereço e exigir vínculo ativo da própria conta. A atualização de `users.email` e a reserva de dois avisos na fila ocorrem na mesma transação: um para o endereço anterior e outro para o novo. O novo e-mail passa a ser usado no login e na recuperação de senha; `affiliations.email` permanece igual. O fluxo não exige confirmação pelo novo endereço antes da troca.
- [x] Impedir alteração do nome na configuração atual.
- [x] Permitir ao Administrador do Sistema corrigir o CPF na edição administrativa da conta, validando formato e unicidade; a pessoa não o altera na configuração própria.
- [x] Permitir ao Discente alterar RG, órgão emissor, data de emissão, nascimento, telefone e endereço atual.
- [x] Usar `SupervisorQualificationType` e `EducationLevel` para manter várias formações e experiências do supervisor, separadas do perfil pessoal.
- [x] Permitir ao Supervisor alterar cargo/função, qualificações múltiplas e telefone compartilhado.
- [x] Impedir edição de campos fora do tipo de vínculo ativo selecionado e de dados de outra pessoa.
- [x] Revalidar identidade, vínculo, tipo e posse na gravação transacional; recusar formulários de um vínculo que deixou de ser o selecionado.
- [x] Preservar campos omitidos, permitir limpeza explícita dos opcionais e validar o conjunto do RG, datas sem futuro, telefone e endereço.
- [x] Manter endereço próprio com cidade do catálogo e CEP validado por PT-BR Validator; preservar referências históricas e snapshots ao substituir ou remover o endereço atual.
- [x] Reutilizar a busca por CEP e o modal de revisão de Campus e Concedente, sem salvar antes da confirmação do formulário.
- [x] Substituir a página **Aparência** das configurações pelo alternador global de tema (`<x-theme-toggle>`); ver [Tema claro, escuro e do sistema](doc:fase-02-conta-e-contexto#tema-claro-escuro-e-do-sistema).

Os campos continuam opcionais nesta configuração; RG, órgão emissor e emissão são exigidos em conjunto quando preenchidos. A abertura exige os dados pessoais completos no envio, mas permite salvar rascunhos incompletos; salvar dados pessoais pelo formulário da abertura atualiza este perfil compartilhado. Desmarcar **Informar endereço atual** remove explicitamente a associação atual, sem apagar endereços históricos. Campus inativo não bloqueia estas configurações pessoais.

A interface reutiliza o layout de configurações, os campos de endereço, o seletor de cidade e a busca por CEP com revisão. `InteractsWithAddressLookup` compartilha a lógica com Campus e Concedente: consulta BrasilAPI, resolve cidade no catálogo, preserva número e campos não retornados, permite cancelar e invalida a proposta se o CEP mudar. Consulta e aplicação não gravam nem auditam; falhas mantêm o preenchimento manual. Form Request, Policy e Action não aceitam edição de nome, CPF, login, senha ou emancipação. A auditoria usa os eventos normais dos Models com o vínculo responsável; salvar sem mudanças não cria atividade nem evento genérico de perfil. A entrega foi verificada sem Pest, com 171 checagens temporárias em SQLite em memória, incluindo renderização completa em sete cenários de criação e edição de usuários/vínculos nos contextos do Setor e do Administrador do Sistema. Também passaram análise estática do backend alterado, sintaxe dos templates compilados, Pint, compilação Blade e build. A extração dos SFCs existentes de Campus e Concedente mantém oito diagnósticos estáticos anteriores, reproduzidos nas versões originais. Validação de concorrência em PostgreSQL e navegação real continuam pendentes.

## Tema claro, escuro e do sistema

Não existe mais a página de aparência: a rota `appearance.edit` (`settings/appearance`), o item **Aparência** do layout de configurações e a entrada **Aparência** da paleta de comandos do Setor foram removidos. O menu **Configurações** mantém **Perfil**, **Dados pessoais** (quando autorizado) e **Segurança**. A preferência passa a ser alternada pelo componente global `<x-theme-toggle>` (`resources/views/components/theme-toggle.blade.php`), presente no cabeçalho da sidebar e, em telas pequenas, no cabeçalho móvel ao lado do menu do usuário, além do canto superior direito das telas de autenticação (`auth/simple` e `auth/split`), inclusive antes do login. O layout `auth/simple` não força mais o tema escuro.

Cada clique avança o ciclo **Claro → Escuro → Sistema**, com tooltip e `aria-label` indicando o tema atual e o ícone correspondente ao tema aplicado. A escolha é gravada por `$flux.appearance` na chave `flux.appearance` do armazenamento local do navegador: não persiste no servidor, na conta ou no vínculo, e vale por navegador/dispositivo. Um script inline em `resources/views/partials/head.blade.php`, logo após `@fluxAppearance`, aplica o valor gravado em `data-theme` no `<html>` (ou `system` quando ausente) antes dos assets, evitando o flash do tema errado; valor gravado fora do ciclo Claro/Escuro/Sistema é tratado como `system` pelo alternador.

Os favicons (`favicon.svg`, `favicon.ico`, `favicon-96x96.png` e `apple-touch-icon.png`), os ícones do manifesto web e o `app-logo-icon` foram atualizados para a marca atual; `public/site.webmanifest` usa `#004a45` em `theme_color` e `background_color`.

## Fase seguinte na sequência

O contexto e as configurações de acesso implementados dão suporte às próximas fases. A gestão administrativa de contas e vínculos está disponível; as configurações pessoais próprias estão disponíveis e seguem em aberto as jornadas de domínio.
