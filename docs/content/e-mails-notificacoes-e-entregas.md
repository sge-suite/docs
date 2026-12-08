---
id: e-mails-notificacoes-e-entregas
title: E-mails, notificações e entregas
description: Contrato atual das notificações internas, mensagens, tentativas e consulta administrativa de e-mails.
type: technical-reference
status: in-progress
visibility: public
tags: sge/planejamento, sge/email, sge/notificacoes, sge/auditoria
related: enums, migrations, dominio-e-modelo-de-dados, fluxos-principais
source_refs: https://github.com/sge-suite/sge/blob/master/app/Support/EmailRecipientIdentity.php, https://github.com/sge-suite/sge/blob/master/resources/views/components/email-message.blade.php, https://github.com/sge-suite/sge/blob/master/app/Actions/RequestEmailDelivery.php, https://github.com/sge-suite/sge/blob/master/app/Jobs/SendEmailDelivery.php, https://github.com/sge-suite/sge/blob/master/app/Mail/DeliveryMail.php, https://github.com/sge-suite/sge/blob/master/app/Models/EmailMessage.php, https://github.com/sge-suite/sge/blob/master/app/Models/EmailDeliveryAttempt.php, https://github.com/sge-suite/sge/blob/master/app/Policies/EmailDeliveryAttemptPolicy.php, https://github.com/sge-suite/sge/blob/master/app/Support/AdministrativeEmailLogScope.php, https://github.com/sge-suite/sge/blob/master/app/Support/EmailLogAccess.php, https://github.com/sge-suite/sge/blob/master/app/Support/InternshipRequestReceipt.php, https://github.com/sge-suite/sge/blob/master/resources/views/emails/internship-request-submitted.blade.php, https://github.com/sge-suite/sge/blob/master/app/Support/NotificationInbox.php, https://github.com/sge-suite/sge/blob/master/app/Support/NotificationDestinations.php, https://github.com/sge-suite/sge/blob/master/app/Actions/UpdateNotificationReadState.php, https://github.com/sge-suite/sge/blob/master/resources/views/pages/notifications/%E2%9A%A1index.blade.php
diagram: mensageria-fluxo
updated: 2026-10-29
---
> [!abstract] Estado atual
> As Migrations 05–07, o backend em fila e as telas administrativas estão implementados. Há avisos para decisões/correções da abertura, avaliação do supervisor, assinatura de documentos, liberação, início/pausa/retomada, cancelamento e conclusão. O Administrador do Sistema consulta mensagens ligadas a contas e vínculos administrativos; o Setor consulta mensagens administrativas e operacionais do campus. O detalhe permite solicitar outra tentativa de transporte para a última falha elegível, preservando o conteúdo salvo e o destinatário. Permanecem a validação operacional, escopos de consulta para outros vínculos e a definição institucional de retenção.

## Objetivo e limites

O SGE mantém trilhas separadas para notificações exibidas no sistema, mensagens de e-mail e tentativas de transporte. Assim, reenvios e falhas não sobrescrevem o histórico nem fazem uma notificação parecer enviada quando o provedor recusou a mensagem.

O termo **enviado** neste plano significa que o provedor SMTP aceitou a mensagem. Confirmação de abertura ou leitura do e-mail não faz parte do escopo inicial. A leitura da notificação interna continua independente, controlada exclusivamente por `read_at`.

{{diagram:mensageria-fluxo}}

## Estruturas de persistência

### `notifications`

Usa a tabela nativa plural do Laravel, com `data` em `jsonb`. Novas linhas são destinadas apenas aos vínculos do Setor de Estágios. Registros antigos são preservados.

| Campo                               | Tipo conceitual    | Finalidade                                                                 |
| ----------------------------------- | ------------------ | -------------------------------------------------------------------------- |
| `id`                                | uuid               | Identificador compatível com Notifications do Laravel.                     |
| `notifiable_type` / `notifiable_id` | morph              | `Affiliation` do Setor de Estágios para novos avisos internos. |
| `type`                              | string             | Classe/tipo estável da notificação.                                        |
| `data`                              | jsonb              | JSON convertido pelo cast nativo `array`, com título, texto interno, rota/entidade e metadados não sensíveis. |
| `read_at`                           | timestamp nullable | Leitura no SGE; não representa leitura do e-mail.                          |
| `created_at` / `updated_at`         | timestamp          | Auditoria temporal.                                                        |

A central guarda os resumos diários de solicitações de estágio e pedidos de cancelamento pendentes, o aviso de avaliação enviada pelo Supervisor e o retorno de solicitações de feriado municipal, sempre para vínculos ativos do Setor no campus do processo — **somente como notificação interna, sem disparo de e-mail para o Setor**. Os e-mails de decisão e correção, assinatura, liberação, execução, cancelamento, conclusão e resultados acadêmicos têm registro próprio de mensagem e tentativas, mesmo sem aviso interno.

O schema nativo não recebe coluna de deduplicação. Para evento reexecutável, a Action precisa persistir e consultar a fonte de idempotência do domínio. `email_messages.idempotency_key` cobre a mensagem de e-mail; um aviso somente interno que exigir deduplicação durável precisa de um registro operacional próprio antes de o fluxo ser ativado.

O aviso de documento disponível para assinatura é uma seleção humana: ao mover para `awaiting_signature`, o Setor informa o local e escolhe se avisará os interessados. Com aviso habilitado, ao menos um contato elegível deve ser selecionado; não há destinatário livre. Cada selecionado recebe nome, papel, estágio, documento e local, com complemento opcional próprio. Todos os contatos selecionados recebem e-mail, com registro no histórico de entregas. `EmailMessagePurpose::DocumentSignature` permite conteúdo imutável com ou sem notificação interna, preservando destinatário nas tentativas do pipeline após commit. O Activity Log registra somente categorias/quantidade e local, sem conteúdo personalizado ou endereços.

### `email_messages`

Guarda o conteúdo imutável já renderizado das finalidades que têm histórico próprio: notificações operacionais e avisos de conta criada, novo vínculo, alteração do e-mail da conta ou outra alteração administrativa. Inclui `notification_id` quando há notificação, finalidade, assunto, texto/HTML, identificadores opcionais do template e `idempotency_key`. O conteúdo é armazenado sem cast criptografado. Destinatário, solicitante e contexto do registro afetado ficam na tentativa. Recuperação de senha não cria mensagem nem tentativa.

### `email_delivery_attempts`

Cada linha representa uma tentativa de transporte. `recipient_email` registra o destinatário efetivo, que pode não pertencer a uma conta do SGE. `purpose` identifica a finalidade. Novos envios das finalidades administrativas têm `email_message_id` ligado ao conteúdo imutável; tentativas antigas de conta criada ou novo vínculo podem permanecer sem mensagem. `scope_context` guarda um snapshot de `user_id`, `affiliation_ids`, `affiliation_types` e `campus_ids` do registro afetado; não representa o último vínculo selecionado. `delivery_key` é uma chave UUID estável do envio; ela permite idempotência e até três tentativas com números únicos. `requested_by_affiliation_id` registra o vínculo solicitante, quando houver; para envio automático, fica nulo. A tentativa mantém número, estado `queued`, `sent` ou `failed`, provedor, identificador do provedor, marcos temporais e motivo técnico sanitizado de falha.

O Model bloqueia exclusão e mudança de uma tentativa finalizada. `RequestEmailDelivery` reserva a tentativa e despacha `SendEmailDelivery` depois do commit para a fila `mail` (`MAIL_QUEUE`) em envios individuais e manuais, ou `mail-bulk` (`MAIL_BULK_QUEUE`) para convites e vínculos gerados na importação em massa (`ProcessUserImport`). O Job consulta/trava o registro em transação curta, executa `Mail::send()` fora de `DB::transaction()` (evitando segurar locks e conexões durante a latência SMTP) e atualiza o estado em nova transação curta. Ambos `SendEmailDelivery` e `QueuedPasswordReset` aplicam o middleware `RateLimited('smtp-mail')` (configurável por minuto, hora e dia em `config/mail.php`), evitando throttling em provedores como Gmail/Google Workspace. Falhas transitórias de transporte SMTP (`4xx` ou queda/timeout de conexão) reagendam automaticamente com backoff progressivo (`30s`, `120s`, `300s`) até o limite de exceções (`MAIL_MAX_EXCEPTIONS`) ou da janela `MAIL_RETRY_UNTIL_HOURS`, mantendo a tentativa em `queued`; falhas permanentes (`5xx` ou erro de montagem) marcam `failed` imediatamente e registram `exception_class` e `error` no log. `DeliveryMail` valida a presença da mensagem e de assunto/HTML/texto preenchidos antes de montar o e-mail. O reprocessamento explícito usa a mesma Action (sempre na fila prioritária `mail`). Mensagens e tentativas não usam `LogsActivity`: são o histórico técnico de entrega. O acesso ao banco deve impedir alterações diretas que contornem essas regras. Para configuração dos workers em produção, consulte o [Guia de deploy em produção](doc:guia-de-deploy).

## Central de notificações internas

A página **Notificações** (`notifications.index`, `/notifications`), o menu e o contador de não lidas ficam disponíveis somente com um vínculo ativo e autorizado do Setor de Estágios selecionado. A caixa usa `Affiliation::notifications()` do vínculo selecionado. Outros vínculos, inclusive de uma mesma conta ou do Administrador, não podem acessar a central nem seus avisos antigos; o histórico permanece armazenado.

`NotificationInbox` aplica `AffiliationPolicy::viewNotifications` em cada consulta. A central e o contador fixam o ID do vínculo em propriedade Livewire bloqueada; requisições de componentes abertos antes de uma troca de vínculo são recusadas. A navegação monta um novo contador para o contexto selecionado. Campus desativado não impede consultar ou alterar a leitura da própria caixa quando a Policy permite, sem liberar operações de domínio.

A lista oferece **Todas**, **Não lidas** e **Lidas**, ordena por `created_at DESC, id DESC` e pagina com `PageSize::PER_PAGE`. A tabela apresenta título, data e situação de leitura; cada linha abre `notifications.show` (`/notifications/{notification}`), também por teclado. No celular, a data aparece junto ao título. A indicação textual **Não lida**, o ícone e o destaque visual identificam os avisos pendentes. Caixa vazia e filtro sem resultados têm mensagens distintas. Não há busca textual, exclusão de histórico, WebSockets ou polling.

O detalhe mostra o título, a mensagem completa como texto escapado, as datas, as ações individuais de leitura e o botão para o destino autorizado, quando disponível. Formatos antigos incompletos usam apresentação neutra sem mostrar a classe PHP de `type`. O parâmetro da rota é um UUID validado, buscado somente pela relação do vínculo ativo, sem binding global de `DatabaseNotification`. O vínculo e o UUID ficam bloqueados no componente; a Policy e o contexto são revalidados nas consultas e ações. Abrir o detalhe não marca leitura. O contador mantém o item de navegação ativo também no detalhe.

Abrir a central e acessar um destino não altera `read_at`. **Marcar como lida**, **Marcar como não lida** e **Marcar todas como lidas** são ações explícitas pelo Livewire autenticado. A confirmação de “todas” informa que inclui outras páginas: são processadas as não lidas recebidas até o início da operação. `UpdateNotificationReadState` revalida Policy e contexto, busca o UUID somente pela relação autorizada e usa transações com locks de registros. A ação coletiva percorre lotes de até 100 com cursor por UUID e transação por lote, sem carregar todo o histórico. Se houver falha entre lotes, os lotes já concluídos permanecem lidos; a operação pode ser repetida.

Os métodos nativos `markAsRead()` e `markAsUnread()` preservam UUID, destinatário, tipo, conteúdo e `created_at`. Repetir o mesmo estado não salva novamente nem altera o `read_at` existente. Os eventos individuais continuam passando por `AuditInfrastructureModel`, com autoria do vínculo ativo e sem copiar `data` para o Activity Log; não há atualização em massa nem trilha duplicada. Após as ações de leitura, a tela e o contador são atualizados; a paginação recua para a última página válida quando necessário. A navegação consulta os dados atuais, sem botão de atualização manual. Essas ações não criam mensagem, tentativa, reenvio ou leitura de e-mail.

### Destinos autorizados

`NotificationDestinations` aceita somente a lista abaixo. Os recursos da página são consultados em conjunto pelas consultas de leitura compartilhadas com as Policies, evitando consultas por aviso. As páginas de destino continuam aplicando sua própria autorização ao abrir o link.

| Rota persistida | Parâmetro aceito | Condição de acesso |
| --- | --- | --- |
| `supervisor-evaluations.show` | `supervisor_evaluation_id`, inteiro positivo | Avaliação existente e autorizada por `SupervisorEvaluationPolicy::viewableQuery`, também usada por `view`: liberação, supervisor responsável ou Setor do campus. |
| `internship-requests.show` | `internship_request_id`, inteiro positivo | Solicitação existente e autorizada por `InternshipRequestPolicy::viewableQuery`, também usada por `view`: vínculo discente proprietário. |
| `internship-review.index` | Nenhum | `InternshipRequestPolicy::viewReviewList`. |
| `internships.index` | Nenhum | `InternshipPolicy::viewAny`. |
| `holidays.index` | Nenhum | `HolidayPolicy::viewAny`. |
| `holiday-requests.index` | Nenhum | `HolidayPolicy::viewAny` / `HolidayPolicy::requestRegistration`. |
| `dashboard` | Nenhum | Vínculo ativo autorizado para sua caixa. |

Nenhuma URL, domínio ou rota livre do JSON é utilizado; somente o parâmetro conhecido entra em `route()`. `internship_id` não promove um aviso de `dashboard` para detalhes de estágio. Recurso removido, acesso perdido, rota desconhecida ou identificador ausente/inválido deixam o aviso legível com **Destino não disponível**, sem reescrever mensagens antigas.

### Limites de verificação desta entrega

A revisão estática cobre escopo por relação, troca de contexto, UUID alheio, idempotência de leitura, processamento limitado, paginação e destinos. A entrega usa verificações de sintaxe, Pint, PHPStan, compilação Blade e build pelo Sail, sem criar ou executar testes, popular notificações ou marcar avisos reais. A navegação autenticada e a concorrência real permanecem pendentes; compilação e análise estática não comprovam esses comportamentos.

## Regras por finalidade

| Finalidade | Persistência | Conteúdo |
| --- | --- | --- |
| Recuperação de senha | Nenhuma linha em `email_messages` ou `email_delivery_attempts`. | Token, URL, destinatário e corpo não são registrados nessas tabelas. |
| Conta criada com primeiro vínculo | Uma mensagem imutável e uma tentativa `account_created`. Registros antigos podem ter `email_message_id` nulo. | Envia um único convite ao e-mail de login, com tipo do primeiro vínculo, campus/escopo, matrícula, curso e e-mail do vínculo quando aplicáveis. Não envia aviso separado de novo vínculo para esse primeiro cadastro. Leva à solicitação de definição da senha sem guardar token ou URL assinada. |
| Novo vínculo em conta existente | Uma mensagem imutável e uma tentativa `new_affiliation` por endereço avisado. | Avisa o e-mail da conta e o do vínculo, deduplicando quando iguais, e leva ao login. |
| Alteração de e-mail da conta | Uma mensagem imutável e uma tentativa por endereço avisado. | A própria pessoa recebe um aviso que identifica a alteração como feita na própria conta e assina em nome do sistema. Quando outra pessoa solicita a alteração, o aviso identifica o nome e o tipo do vínculo solicitante. Os dois avisos, para os endereços anterior e novo, preservam o mesmo conteúdo em cada tentativa. |
| Alteração administrativa | Uma mensagem imutável e uma tentativa `administrative_change` por endereço avisado. | Registra conteúdo dos avisos de desativação/exclusão de vínculo e exclusão de conta; o contexto aponta para a conta ou vínculo afetado. |
| Decisão ou correção da solicitação de estágio | `email_messages` e tentativas. | A correção detalha cada etapa afetada, a mensagem específica e, quando informada, a orientação geral; o destinatário e o transporte ficam na tentativa. |
| Operação da avaliação do supervisor | `email_messages` e tentativas; `notifications` somente para o Setor. | Liberação e revisão ao vínculo supervisor responsável; envio da resposta aos vínculos ativos do Setor do campus. Link `supervisor-evaluations.show`, com autorização por vínculo/campus. |
| Avaliação do supervisor aceita e prática concluída | Reserva mensagem e tentativa na transação do aceite. | Somente o vínculo discente recebe a nota do supervisor e a confirmação de estágio concluído; não aguarda relatório/apresentação e não inclui nota final nem observações da avaliação. |
| Avaliação final disponível | Uma mensagem imutável e tentativas por estágio. | Somente o vínculo discente recebe as três notas e a nota final calculada, depois de todas estarem preenchidas e válidas. Alterações posteriores não disparam novo aviso automático. |
| Resumo interno do Setor | Apenas `notifications`. | Conteúdo interno pertinente ao vínculo. |

> [!warning] Segredos não entram no histórico
> Senhas, tokens, URLs assinadas e credenciais SMTP não devem ser persistidos em mensagens, tentativas, notificações ou Activity Log.

O e-mail de conta criada leva à tela de recuperação com o e-mail preenchido. A pessoa então solicita o link para definir a senha. Essa notificação do Fortify (`QueuedPasswordReset`) é enfileirada na fila prioritária `mail` com payload cifrado, middleware `RateLimited('smtp-mail')`, `$maxExceptions = 3`, `$backoff = [15, 60, 180]` e janela `retryUntil()` limitada à validade do token, pois a fila técnica precisa transportar temporariamente o token; ela não cria histórico nas tabelas de e-mail da aplicação.

## Fluxos de autenticação e avisos operacionais

### Recuperação de senha

{{diagram:recuperacao-de-senha-fluxo}}

### Notificação operacional por e-mail

{{diagram:notificacao-operacional-fluxo}}

## Implementação e pendências

As estruturas e o pipeline abaixo já existem; esta lista mostra o que está implementado e o que falta integrar. A migration de `notifications` não declara FKs porque `notifiable_type`/`notifiable_id` são polimórficos; a FK de `email_messages` depende de `notifications`; as referências de `email_delivery_attempts` dependem de `affiliations`.

1. [x] Implementar os enums de finalidade e status.
2. [x] Criar a migration nativa de `notifications` pelo gerador do Laravel e adaptar `data` para `jsonb`; adicionar `Notifiable` a `Affiliation`.
3. [x] Criar as migrations de mensagens e tentativas com suas FKs.
4. [x] Implementar Models, relações, validações e factories próprios de e-mail.
5. [x] Manter o envio de recuperação do Fortify fora das tabelas de mensagens e tentativas.
6. [x] Definir o convite inicial sem envio de senha; o link abre a tela de recuperação com o e-mail preenchido.
7. [x] Criar o backend comum de reserva e envio em fila, com conteúdo persistido apenas nas finalidades que o exigem.
8. [x] Configurar Jobs, timeout, reprocessamento explícito e motivo de falha sanitizado. A interface de confirmação usa a mesma Action e o mesmo Job de transporte.
9. [ ] Validar os fluxos implementados, idempotência, reenvio, renderização e proteção de segredos na preparação para produção, sem integração real com Meilisearch.
10. [x] Disponibilizar índice e detalhes de envios para o Administrador do Sistema, revalidando o vínculo ativo e selecionado pela Policy em cada requisição.
11. [x] Filtrar por registro afetado via `scope_context`, incluindo contas e vínculos administrativos sem inferir escopo pelo destinatário ou solicitante.
12. [x] Mostrar o conteúdo persistido e as tentativas em visualização isolada, sem expor segredos; permitir nova tentativa somente com autorização específica e mensagem histórica utilizável.
13. [ ] Definir escopos de consulta para outros tipos de vínculo e a política institucional de retenção.

## Nova tentativa de transporte — 29/10/2026

No detalhe do envio, **Tentar enviar novamente** abre uma confirmação com destinatário histórico, assunto/finalidade e próxima tentativa. A ability `EmailDeliveryAttemptPolicy::retry` é separada de `view`: exige conta autenticada e vínculo ativo selecionado. Administrador do Sistema atua somente no escopo de `AdministrativeEmailLogScope`; Setor de Estágio atua no escopo atual de `CampusEmailLogScope`, exigindo campus ativo. Outros tipos não recebem a operação. Campus desativado mantém a consulta histórica do Setor, mas bloqueia nova tentativa. Destinatário atual e autoria anterior não concedem autorização nem ampliam os escopos.

Somente a última tentativa `failed` da `delivery_key`, com número menor que três, pode originar outra. O limite é de **três tentativas no total**, incluindo a original; `queued`, `sent` e limite atingido bloqueiam a ação. É obrigatória uma `EmailMessage` da mesma finalidade, com assunto e texto ou HTML utilizáveis. Registros antigos sem esse conteúdo continuam consultáveis, com explicação de que não podem ser reproduzidos fielmente. Os fallbacks legados de conteúdo não são usados na repetição; mensagens com somente texto ou HTML reutilizam apenas as partes persistidas.

`RequestEmailDelivery::retry` recebe o ator, o vínculo que abriu o detalhe e o ID da última tentativa confirmada. Na transação, usa o lock compartilhado com a gestão de contas/vínculos, bloqueia o vínculo e seu campus e revalida a autorização. Bloqueia a primeira tentativa da sequência e a mais recente antes de decidir e reservar. Se outra confirmação já criou a próxima tentativa, devolve o estado existente, mesmo que o worker já tenha registrado outra falha. Uma confirmação antiga não avança novamente a sequência. As duas constraints únicas de chave/número e mensagem/número permanecem.

A reserva conserva exatamente `delivery_key`, `email_message_id`, finalidade, `recipient_email` e `scope_context`. O Model compara a identidade da nova tentativa com a primeira e a imediatamente anterior, exige a próxima numeração e falha elegível anterior. Somente nessa sequência verificável dispensa a comparação com o e-mail atual do notifiable; a validação dos envios originais permanece. Não há alteração de tentativas finalizadas nem redirecionamento para o novo endereço cadastrado. `CauserResolver` registra o vínculo humano na nova tentativa; solicitantes anteriores e assinatura do conteúdo congelado permanecem. Nenhum conteúdo, destinatário ou segredo é acrescentado ao Activity Log.

O formulário mantém os IDs de contexto e confirmação bloqueados no servidor. Trocar o vínculo exige reabrir o detalhe. A interface desabilita a confirmação durante a requisição, mantém erros no contexto e atualiza a situação e o histórico após a operação, identificando a tentativa solicitada. Enquanto a última estiver na fila, consulta a situação a cada dez segundos. Abrir uma tentativa antiga mantém sua autoria e seu conteúdo em exibição, mas a elegibilidade usa sempre a última da sequência.

O transporte permanece em `SendEmailDelivery`, despachado após commit na fila configurada; não reexecuta Jobs de domínio, avaliação, decisão, assinatura ou notificação interna. Repetir o aviso final não recalcula notas nem constitui retificação. Não cria outra mensagem, chave de entrega ou destinatário institucional, nem acrescenta tentativas automáticas. A interface informa **Tentativa solicitada** e **Na fila**, sem prometer entrega. O SMTP pode aceitar a mensagem antes de uma falha impedir o registro do resultado: a confirmação alerta que a nova tentativa pode gerar entrega duplicada. Não existe garantia absoluta de entrega única nesse cenário.

## Pendência de retenção

A duração de retenção de `email_messages`, tentativas e conteúdo precisa seguir a política institucional de auditoria e LGPD. Até essa decisão, o acesso deve ser mínimo, auditado e permitido apenas a perfis administrativos autorizados; limpeza automática não deve ser implementada sem a definição formal de prazo.

Veja também [Enums](doc:enums), [Migrations](doc:migrations), [Painel de desenvolvimento](doc:painel-de-desenvolvimento), [Domínio e modelo de dados](doc:dominio-e-modelo-de-dados) e [Fluxos principais](doc:fluxos-principais).

## Integração da abertura — 16/10/2026

Devolução, recusa e aceite da abertura enfileiram `DeliverInternshipRequestNotice` após commit. O job preserva uma UUID por decisão e usa `RequestEmailDelivery::operationalNotice` para reservar mensagem e tentativa para o e-mail do vínculo discente. Reexecução não duplica a reserva. O texto contém apenas número/situação e orientação de acesso; motivos detalhados, dados pessoais e comprovantes permanecem no sistema.

`internship-requests:notify-office`, agendado às 08h no fuso institucional, cria somente um resumo interno diário por vínculo ativo do Setor e campus, agrupando solicitações e pedidos de cancelamento em `Submitted` ou `UnderReview` em avisos separados. A identidade determinística por destinatário/data e a PK da notificação impedem duplicidade. Não envia e-mail ao Setor nem distribui a mesma pendência em mensagens individuais. O aviso de solicitações aponta para **Analisar solicitações**; o de cancelamentos, para **Estágios**. Os avisos documentais e a escolha dos interessados são feitos pelo Setor no fluxo de documentos, sem aviso automático ao Setor por e-mail.

## Aviso de término previsto ao Discente

`internships:notify-projected-end` reserva o e-mail somente para o vínculo Discente elegível do estágio. O assunto identifica o estágio e o conteúdo HTML/texto registra a previsão vigente no momento da reserva, com link para o detalhe acessível ao Discente. A janela e a elegibilidade estão descritas em [Schedules](doc:schedules).

`NotifyInternshipProjectedEndDate` usa uma chave determinística por estágio e data prevista. O pipeline guarda a mensagem em `email_messages` e cada tentativa em `email_delivery_attempts`, com o campus do estágio em `scope_context`. O job de transporte é despachado após commit. Uma tentativa que falhe permanece no histórico e pode ser tratada pelo reenvio normal, que usa o conteúdo e o destinatário originais. A reserva automática e o reenvio são exclusivos do canal e-mail.

## Integração da avaliação do supervisor

`ManageSupervisorEvaluation` despacha `DeliverSupervisorEvaluationNotice` somente após commit. Cada aviso leva uma UUID estável ao job, usada como chave da reserva de e-mail. No envio da resposta, o job também usa a UUID como ID do aviso interno para cada vínculo ativo do Setor do campus. A reexecução não duplica os registros. O job usa o e-mail do vínculo destinatário e o pipeline operacional existente. Leitura interna não confirma entrega SMTP. Avisos de avaliação integram os logs de e-mail do Setor no campus do estágio; o escopo global do Administrador continua restrito a mensagens administrativas. Se a mesma pessoa também for Coordenadora, avisos referentes à sua atuação como Orientador continuam endereçados ao vínculo de Orientador. Workers precisam carregar a nova versão; consumo da fila, Mailpit e concorrência permanecem pendentes de validação operacional.

### Recibo da solicitação de estágio

O aviso de envio ao vínculo discente usa `InternshipRequestReceipt` e o template `internship-request-submitted`, com tabelas e identificação do estágio solicitado. Na seção “Curso e estágio”, mostra curso, tipo, orientador e co-orientador efetivamente informados; campos vazios dessa seção são omitidos. Não expõe pesos, conceitos, carga obrigatória, limites diários/semanais, margem de segurança ou e-mail do orientador. A simplificação vale para novas reservas: destinatário e conteúdo de mensagens e tentativas históricas permanecem imutáveis.

## Aceite da avaliação do supervisor e conclusão da prática

O aceite pelo Setor seleciona a avaliação vigente, calcula a nota do supervisor e conclui o estágio na mesma transação, com carga horária integral confirmada. Para o Discente, `NotifyInternshipLifecycle` gera uma `idempotency_key` determinística (`Uuid::uuid5` por estágio e avaliação vigente) e `NotifyInternshipEvaluationResults::supervisorApproved` prepara o e-mail específico de aceite e conclusão. O Orientador recebe o e-mail de conclusão. Para o Supervisor, `DeliverSupervisorEvaluationNotice` comunica o aceite e a conclusão em um único e-mail. `DeliverInternshipRequestNotice` e `DeliverSupervisorEvaluationNotice` registram `exception_class` e `error` em `failed()`.

O destinatário acadêmico é o vínculo discente ativo do estágio, do mesmo campus e com e-mail válido, selecionado por `InternshipRecipients`. O legado (`SupervisorEvaluationController::associate`, `AvaliacaoEstagioConcluida` e `emails.estagios.avaliacao-concluida`) enviava ao e-mail do discente nome, curso, tipo, nota/peso do supervisor e confirmação de carga horária cumprida e conclusão. O SGE novo preserva esses elementos e acrescenta a identificação do estágio, concedente, campus e período previsto. Não envia as considerações nem os aspectos de rendimento que o template antigo podia incluir: as observações permanecem nas consultas autorizadas. O e-mail não contém nota final, mesmo quando as notas acadêmicas já existem, e não depende delas para ser preparado.

### Avaliação final disponível

O legado não possuía um e-mail de nota final: `InternshipViewController::updateAdvisorGrades` apenas persistia as notas e o resultado. Por decisão do responsável em 22/10/2026, o novo aviso é exclusivo do vínculo discente elegível, com nota do supervisor, relatório, apresentação e nota final calculada. Não são adicionados destinatários institucionais.

`NotifyInternshipEvaluationResults::finalGradeAvailable` é chamado tanto no aceite da avaliação quanto no lançamento das notas por `UpdateAdvisorGrades`, cobrindo qualquer ordem de preenchimento. Exige as três notas e a consolidada não nulas, avaliação vigente aprovada do próprio estágio com carga cumprida, estágio não cancelado e correspondência com o cálculo de `InternshipGradeCalculator`. Zero é uma nota válida; componentes com peso zero seguem a normalização do cálculo existente, mas os três campos precisam estar preenchidos. A mensagem usa `consolidated_grade`, sem fórmula paralela nem corte de aprovação.

A chave do e-mail é determinística por estágio e evento. A reserva e os corpos HTML/texto são criados dentro da transação de domínio com o estágio bloqueado; somente `SendEmailDelivery` é despachado após commit. Salvar novamente, limpar e preencher notas, alterar nota ou e-mail do vínculo depois da primeira reserva não cria outro aviso nem reescreve destinatário/conteúdo antigos. Sem destinatário elegível não há fallback institucional. Não há varredura ou disparo retroativo de estágios antigos nesta entrega.

Falhas de transporte continuam sujeitas ao reprocessamento explícito por `RequestEmailDelivery::retry`, preservando mensagem e endereço da reserva. Os Jobs de avisos de avaliação e de decisão da solicitação retornam quando a mensagem já existe, evitando reconstrução do conteúdo a partir de dados alterados. O limite de resultado incerto do SMTP continua válido. Uma política futura de aviso de retificação da nota final depende de decisão própria; até lá não há reenvio automático por alteração.

Os avisos novos apontam para o painel e não concedem acesso ao formulário ou aos comentários da avaliação. O acesso aos destinos depende das Policies e do vínculo selecionado. O assunto, as tabelas de identificação e resultados e os corpos em texto ficam preservados no histórico do pipeline. Os demais avisos operacionais de estágio também identificam o nome do tipo do snapshot; assinatura e recibo de abertura já o continham. Os e-mails de conta/vínculo não recebem dados de um estágio sem relação com seu evento.

## Identificação no aviso de assinatura

A versão atual de `document.signature-available` identifica o documento pelo nome, o estágio pelo discente/matrícula, curso, campus, concedente, tipo e período previsto. Usa valores congelados na emissão quando disponíveis, com referência ao estágio para os demais campos. Assunto e corpos HTML/texto não exibem IDs internos de estágio ou documento. Número de protocolo aparece somente quando cadastrado no documento. Complementos permanecem por destinatário; conteúdos/tentativas históricos não são reescritos.

## Contatos institucionais e destinatários

`campuses.internship_office_email` guarda o e-mail institucional do Setor de Estágio do campus, e `courses.coordination_email` guarda o e-mail institucional da Coordenação do curso. São campos obrigatórios, validados e normalizados e aparecem nos detalhes de campus/curso. O e-mail do Setor também é exibido nos formulários de abertura e avaliação do supervisor; nesses dois contatos, o botão copia o endereço e mostra confirmação por toast. Esses dois campos ainda não fazem parte do catálogo de variáveis dos documentos: `CAMPUS_EMAIL` continua sem origem, pois o sistema não tem um e-mail geral do campus.

Esses campos não mudam a seleção de destinatários das notificações atuais: avisos operacionais continuam vinculados ao papel/vínculo responsável, e avisos pessoais ou de segurança usam os endereços correspondentes à pessoa/conta. O endereço institucional da Coordenação não recebe atualmente um fluxo próprio de notificação. O endereço institucional do Setor é contato para dúvidas e não substitui os e-mails individuais dos vínculos do Setor nos avisos operacionais. Não há fallback silencioso do campo institucional para um endereço pessoal.

O nome do documento usado no aviso é obrigatório no modal de envio, informado pelo Setor e limitado a 255 caracteres. A versão 3 de `document.signature-available` não usa o nome do template como alternativa. O campo também é exigido em novo envio de aviso; sem envio de aviso, ele não é obrigatório. O nome escolhido fica preservado no conteúdo imutável da mensagem, sem alterar o template ou o snapshot de geração.

## Consulta dos avisos operacionais pelo Setor

O Setor consulta avisos de assinatura, avaliações, liberação, conclusão, cancelamento, execução e solicitações do próprio campus, incluindo contatos externos da concedente. Novas reservas guardam o campus do processo em `scope_context`, inclusive quando não existe notificação interna; ele não é inferido do endereço de e-mail nem do campus do supervisor. Registros anteriores sem contexto são recuperados pelas notificações tipadas e pelos processos relacionados; recibos e assinaturas sem notificação usam a autoria institucional registrada. Não há alteração retroativa de mensagem, destinatário, resultado ou reserva. O Administrador mantém seu escopo administrativo.

“Solicitar avaliação do supervisor” mantém a página do estágio, atualiza os dados e mostra um toast confirmando a solicitação e o enfileiramento do aviso. A interface não confirma entrega SMTP antes do worker.

## Busca por endereço de destino

**E-mails** permite buscar um endereço completo ou trecho do endereço registrado em `recipient_email`, sem distinção de maiúsculas e minúsculas. O filtro combina com finalidade e situação na última tentativa de cada entrega dentro do escopo já autorizado pelo vínculo. Endereços institucionais, compartilhados e históricos podem identificar destinatários diferentes ao longo do tempo. O nome do discente associado ao estágio, usado pelo legado, não identifica de forma confiável o destinatário de avisos administrativos e de vários papéis.

## Identificação do destinatário e organização das mensagens — 26/10/2026

Todos os novos e-mails identificam o nome de quem recebe e o vínculo ou contexto da conta. `EmailRecipientIdentity` usa o registro destinatário conhecido, nunca deduz um vínculo pelo endereço de e-mail. Mensagens operacionais destacam o papel, campus, curso e matrícula quando aplicáveis; contatos externos são identificados pelo nome, papel de representante e concedente. Nome do destinatário e assinatura de quem solicitou o envio são elementos separados.

Convites de conta e criação/alteração/encerramento de vínculo mostram o contexto afetado. Avisos de troca de e-mail, exclusão de conta e recuperação de senha identificam a conta de acesso e seus vínculos, sem atribuí-los artificialmente ao vínculo selecionado. A recuperação mantém a Notification cifrada após commit e continua fora das tabelas próprias de entrega; token e URL não são registrados no histórico.

Compartilhar endereço de e-mail não transforma dois vínculos em um destinatário de domínio único. Avisos de papéis diferentes continuam separados e identificados. No aceite da avaliação, o mesmo vínculo Supervisor recebe somente um e-mail com aceite e estágio concluído; o histórico desse e-mail guarda mensagem e tentativas independentemente da central. A avaliação final permanece separada e exclusiva do vínculo discente, após as três notas válidas.

O componente `email-message` padroniza saudação, identidade, título, conteúdo do evento e assinatura. Os templates organizam o evento e os dados em seções, apresentam os próximos passos pertinentes e usam botões com ações específicas. As notas são destacadas sem misturar a contribuição do supervisor com a nota final. HTML e texto são renderizados a partir dos mesmos dados; identidade e conteúdo entram no snapshot antes do transporte. Reenvios usam o snapshot original, sem atualizar nome ou vínculo a partir dos cadastros atuais. Mensagens já persistidas não são reescritas.

As novas versões são `document.signature-available` 4, `internship-request.submitted` 2, `administrative.account-created` 3 e `administrative.affiliation-created` 2. As reservas administrativas exigem o registro da conta ou vínculo associado. Jobs já serializados mantêm compatibilidade; workers em execução devem carregar a nova versão. Conferências desta entrega: análise estática, compilação Blade e prévias HTML/texto com dados fictícios; nenhuma mensagem real foi enviada e nenhum teste foi criado ou executado. A validação operacional de fila/SMTP continua pendente.
