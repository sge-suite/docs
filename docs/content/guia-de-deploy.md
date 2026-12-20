---
id: guia-de-deploy
title: Guia de deploy em produção
description: Passo a passo completo para implantar, configurar, operar e atualizar o SGE em produção, com filas separadas, rate limiting de SMTP, serviços de apoio e referências oficiais.
type: operations-guide
status: maintained
visibility: public
tags: sge/operacao, sge/deploy, sge/filas, sge/email, sge/backup
related: ambiente-de-desenvolvimento, guia-para-desenvolvedores, e-mails-notificacoes-e-entregas, schedules, configuracao-e-bootstrap
source_refs: https://github.com/sge-suite/sge/blob/master/deploy/gotenberg/compose.yaml, https://github.com/sge-suite/sge/blob/master/scripts/bootstrap.sh, https://github.com/sge-suite/sge/blob/master/app/Console/Commands/DeployInitialCommand.php, https://github.com/sge-suite/sge/blob/master/app/Console/Commands/UpdateApplicationCommand.php, https://github.com/sge-suite/sge/blob/master/app/Support/DeploymentRunner.php, https://github.com/sge-suite/sge/blob/master/config/mail.php, https://github.com/sge-suite/sge/blob/master/config/queue.php, https://github.com/sge-suite/sge/blob/master/config/trustedproxy.php, https://github.com/sge-suite/sge/blob/master/config/blaze.php, https://github.com/sge-suite/sge/blob/master/config/scout.php, https://github.com/sge-suite/sge/blob/master/config/documents.php, https://github.com/sge-suite/sge/blob/master/config/backup.php, https://github.com/sge-suite/sge/blob/master/routes/console.php
updated: 2026-12-08
---

## Para quem esta página serve

Este guia cobre a implantação completa do **Sistema de Gestão de Estágios (SGE)** em ambiente Linux de produção (Ubuntu 24.04 LTS ou Debian 12+ recomendados), da preparação da infraestrutura à operação contínua. Para desenvolvimento local com Docker e Sail, consulte [Ambiente de desenvolvimento](doc:ambiente-de-desenvolvimento).

> [!important] Documentação oficial de referência
> Este guia resume o contrato operacional específico do SGE e aponta para a documentação oficial de cada tecnologia da stack (Laravel 13, Livewire 4, PostgreSQL 18, Meilisearch, Gotenberg, Nginx, Supervisor, Spatie Laravel Backup e Google Workspace SMTP). Em caso de atualização de versão do sistema operacional ou de pacotes, consulte sempre a fonte oficial correspondente na seção [Referências oficiais](#referencias-oficiais).

---

## 1. Arquitetura em produção

{{diagram:topologia-producao-filas}}

O SGE é uma aplicação **Laravel 13 / PHP 8.5 / Livewire 4** que depende de serviços complementares obrigatórios em produção:

| Componente | Papel no SGE | Exposição de rede |
| --- | --- | --- |
| **Nginx (ou Caddy) + PHP-FPM 8.5** | Serve a aplicação web, assets compilados pelo Vite e rotas Livewire com HTTPS (TLS). | Público (`80`/`443`) |
| **PostgreSQL 18** | Banco de dados principal, sessões, cache, filas (`jobs`/`failed_jobs`) e `activity_log`. | Privado (`localhost` ou rede interna) |
| **Meilisearch** | Motor de busca obrigatório para listagens e seletores `<x-select>` via Laravel Scout (não há fallback SQL `LIKE`). | Privado (`localhost:7700` ou rede interna, protegido por `MEILISEARCH_KEY`) |
| **Gotenberg + LibreOffice** (`8.38.1-libreoffice`) | Conversão interna de `.docx` gerados pelo PHPWord para `.pdf`. | **Estritamente privado** (`127.0.0.1:3000` ou rede interna Docker) |
| **Workers de fila (Supervisor)** | Processamento assíncrono em filas separadas (`default`, `mail`, `mail-bulk`, `backups`). | Interno (sem porta exposta) |
| **Scheduler (Cron)** | Disparo de rotinas diárias e horárias definidas em `routes/console.php`. | Interno |
| **SMTP institucional** | Envio de e-mails transacionais e cadastros em massa (ex.: Google Workspace SMTP Relay ou provedor transacional). | Saída TLS (`587`/`465`) |

---

## 2. Requisitos do servidor

### Sistema operacional e binários base

- **Linux x86_64/ARM64** (ex.: Ubuntu 24.04 LTS ou Debian 12) com o locale **`pt_BR.UTF-8`** gerado (`sudo locale-gen pt_BR.UTF-8`), exigido pelo `setlocale(LC_ALL, 'pt_BR.UTF-8')` em `AppServiceProvider`
- **PHP 8.5** (`php8.5-fpm`, `php8.5-cli`) com as extensões:
  - Obrigatórias pelo Laravel 13: `bcmath`, `ctype`, `curl`, `dom`, `fileinfo`, `filter`, `hash`, `mbstring`, `openssl`, `pcre`, `pdo`, `session`, `tokenizer`, `xml`
  - Específicas do SGE: `pdo_pgsql`, `pgsql` (PostgreSQL), `zip` (PHPWord e Spatie Backup), `intl` (formatação `pt_BR` e moeda), `gd` ou `imagick` (Media Library), `pcntl` e `posix` (gerenciamento de sinais nos workers)
- **Composer 2** (para build/deploy)
- **Node.js 22 LTS + NPM** (somente para compilar assets com `npm run build`, seja no servidor ou em pipeline CI/CD)
- **Cliente PostgreSQL (`postgresql-client-18`)**: necessário para os binários `pg_dump` e `psql` usados pelo Spatie Laravel Backup e pela restauração de dumps SQL
- **Docker Engine** (recomendado para rodar o **Gotenberg** isolado em rede interna, e opcionalmente o Meilisearch)
- **Supervisor** (ou `systemd`) para manter os workers de fila ativos
- **Nginx** (ou Caddy) + **Certbot** para terminação TLS/HTTPS

Consulte os requisitos oficiais de servidor em [Laravel 13 — Deployment](https://laravel.com/docs/13.x/deployment#server-requirements).

---

## 3. Serviços de apoio

### 3.1. PostgreSQL 18

O SGE **exige PostgreSQL**. O `AppServiceProvider` bloqueia migrations em outros drivers.

1. Instale o PostgreSQL 18 pelo repositório oficial PGDG ([PostgreSQL Downloads](https://www.postgresql.org/download/)).
2. Crie usuário dedicado e banco com encoding `UTF8`:

```sql
CREATE USER sge_app WITH PASSWORD 'SENHA_FORTE_AQUI';
CREATE DATABASE sge_prod OWNER sge_app ENCODING 'UTF8';
REVOKE ALL ON DATABASE sge_prod FROM PUBLIC;
GRANT ALL PRIVILEGES ON DATABASE sge_prod TO sge_app;
```

3. Restrinja o acesso de rede no `postgresql.conf` (`listen_addresses = 'localhost'` ou IP da rede privada) e `pg_hba.conf` (`scram-sha-256`).
4. Garanta que `pg_dump` esteja acessível no `PATH` do usuário que executa o PHP/worker, pois o `spatie/laravel-backup` depende dele.

### 3.2. Meilisearch

1. Instale ou rode o Meilisearch seguindo o [guia oficial de deploy do Meilisearch](https://www.meilisearch.com/docs/guides/deployment/running_production).
2. Em produção, defina obrigatoriamente:
   - `MEILI_ENV=production`
   - `MEILI_MASTER_KEY=<chave-aleatoria-com-32+-caracteres>`
   - `MEILI_HTTP_ADDR=127.0.0.1:7700` (nunca exponha a porta `7700` diretamente à internet)
3. Configure `MEILISEARCH_HOST=http://127.0.0.1:7700` e `MEILISEARCH_KEY=<master-key-ou-api-key>` no `.env` do SGE.

### 3.3. Gotenberg + LibreOffice (conversão de PDF)

> [!danger] Nunca exponha o Gotenberg publicamente
> O Gotenberg não possui autenticação própria por padrão. Ele deve escutar **exclusivamente** em `127.0.0.1:3000` ou em uma rede Docker interna sem publicação pública.

O repositório já inclui um Docker Compose pronto para produção em `deploy/gotenberg/compose.yaml` (escutando apenas em `127.0.0.1:3000`, com `cap_drop: [ALL]`, `no-new-privileges:true`, filesystem `read_only` com `tmpfs` em `/tmp`, limites de memória/PIDs, `dns: [127.0.0.1]` para bloquear resolução DNS externa via DOCX, `restart: unless-stopped` e healthcheck). Para bloqueio total de saída por IP, restrinja também o *egress* desse container no firewall do host. Suba o serviço usando um usuário com permissão Docker (não dê acesso ao Docker para o `www-data`):

```bash
cd /var/www/sge
docker compose -f deploy/gotenberg/compose.yaml up -d
```

No `.env` da aplicação, aponte:

```dotenv
DOCUMENT_PDF_CONVERTER_URL=http://127.0.0.1:3000
```

> [!tip] Conferência de fontes nos modelos `.docx`
> Fontes proprietárias do Windows (como Calibri, Arial ou Times New Roman) não vêm instaladas por padrão na imagem Linux do Gotenberg/LibreOffice, o que pode alterar quebras de página no PDF. Antes de ir para produção, gere um PDF de teste de cada template institucional real e valide a diagramação.

Consulte detalhes de tuning e segurança em [Gotenberg Documentation](https://gotenberg.dev/docs/getting-started/installation).

---

## 4. Variáveis de ambiente (`.env` de produção)

Copie `.env.example` para `.env` e ajuste os valores abaixo. Nunca versione o `.env` no Git.

```dotenv
APP_NAME="Sistema de Gestão de Estágios"
APP_ENV=production
APP_KEY=base64:GERADO_PELO_ARTISAN_KEY_GENERATE
APP_DEBUG=false
APP_URL=https://estagios.sua-instituicao.edu.br
VITE_APP_NAME="${APP_NAME}"

APP_LOCALE=pt_BR
APP_FALLBACK_LOCALE=en
APP_TIMEZONE=America/Sao_Paulo
APP_CURRENCY=BRL

MEDIA_DISK=local
EMANCIPATION_EVIDENCE_MAX_MB=10
FORCE_MEDIA_LIBRARY_LAZY_LOADING=false

BCRYPT_ROUNDS=12

LOG_CHANNEL=daily
LOG_LEVEL=warning

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=sge_prod
DB_USERNAME=sge_app
DB_PASSWORD=SENHA_FORTE_AQUI

SESSION_DRIVER=database
SESSION_LIFETIME=120
SESSION_ENCRYPT=true
SESSION_SECURE_COOKIE=true
SESSION_SAME_SITE=lax

# Defina o IP/CIDR do proxy reverso (ex.: 127.0.0.1 ou *) se houver proxy/Cloudflare/load balancer na frente
TRUSTED_PROXIES=

CACHE_STORE=database
QUEUE_CONNECTION=database
DB_QUEUE_RETRY_AFTER=180
DB_BACKUP_QUEUE_RETRY_AFTER=1020

BLAZE_DEBUG=false

FILESYSTEM_DISK=local

SCOUT_DRIVER=meilisearch
SCOUT_QUEUE=true
MEILISEARCH_HOST=http://127.0.0.1:7700
MEILISEARCH_KEY=SUA_CHAVE_MEILISEARCH
MEILISEARCH_NO_ANALYTICS=true
MEILISEARCH_UPGRADE_DB=true
MEILISEARCH_SEARCH_CONNECT_TIMEOUT=1
MEILISEARCH_SEARCH_TIMEOUT=3
MEILISEARCH_OPERATIONS_CONNECT_TIMEOUT=10
MEILISEARCH_OPERATIONS_TIMEOUT=300

DOCUMENT_PDF_CONVERTER_URL=http://127.0.0.1:3000

# E-mail e controle de cadência (veja seção 5)
MAIL_MAILER=smtp
MAIL_SCHEME=tls
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=sge@sua-instituicao.edu.br
MAIL_PASSWORD=SENHA_DE_APP_OU_CREDENCIAL_SMTP
MAIL_FROM_ADDRESS="sge@sua-instituicao.edu.br"
MAIL_FROM_NAME="${APP_NAME}"
MAIL_QUEUE=mail
MAIL_BULK_QUEUE=mail-bulk
MAIL_RATE_LIMIT_PER_MINUTE=15
MAIL_RATE_LIMIT_PER_HOUR=0
MAIL_RATE_LIMIT_PER_DAY=1800
MAIL_RETRY_UNTIL_HOURS=6
MAIL_MAX_EXCEPTIONS=3

# Backups (Spatie Laravel Backup)
BACKUP_DISKS=backups
BACKUP_MAX_STORAGE_MB=5000
BACKUP_ARCHIVE_PASSWORD=SENHA_FORTE_PARA_CRIPTOGRAFIA_ZIP
BACKUP_NOTIFICATION_EMAIL=ti@sua-instituicao.edu.br
```

> [!warning] `APP_DEBUG=false`, `SESSION_SECURE_COOKIE=true` e `BACKUP_ARCHIVE_PASSWORD`
> Em produção, `APP_DEBUG` **deve** ser `false` para não vazar variáveis de ambiente e stack traces (também forçado em código via `config/app.php`). Com HTTPS ativo, mantenha `SESSION_SECURE_COOKIE=true` e `SESSION_ENCRYPT=true`. `BACKUP_ARCHIVE_PASSWORD` é **obrigatório** em produção: o SGE recusa gerar backups (`backup:run` e `RunSystemBackup`) sem criptografia AES-256 configurada.

---

## 5. Configuração de SMTP e controle de cadência (Google / Gmail / Relays)

O SGE possui **rate limiting nativo** (`RateLimiter::for('smtp-mail')` em `AppServiceProvider`) e **filas separadas** para evitar erros temporários de *throttling* do servidor SMTP durante importações em massa de usuários.

### Como funciona no SGE

1. **Prioridade entre filas:**
   - Fila `mail` (`MAIL_QUEUE`): e-mails transacionais individuais — recuperação de senha (`QueuedPasswordReset`), solicitação de assinatura, decisões de estágio, notificações operacionais, cadastros individuais e reenvios manuais.
   - Fila `mail-bulk` (`MAIL_BULK_QUEUE`): e-mails gerados pelo cadastro em massa (`ProcessUserImport`), processados **após** a fila `mail` esvaziar.
2. **Controle de taxa (`RateLimited('smtp-mail')`):**
   - Limita o ritmo global de envios por minuto (`MAIL_RATE_LIMIT_PER_MINUTE`), por hora (`MAIL_RATE_LIMIT_PER_HOUR`) e por dia (`MAIL_RATE_LIMIT_PER_DAY`). Definir `0` desativa a respectiva janela.
   - Quando o limite é atingido, o job é devolvido à fila automaticamente (`release`) sem contar como falha de exceção.
3. **Retentativa automática em falhas transitórias:**
   - Em `SendEmailDelivery`, recusas temporárias do SMTP (`4xx`, como `421`, `450`, `451`, `454`, ou quedas/timeouts de conexão) mantêm o `EmailDeliveryAttempt` em `queued` e reagendam com backoff progressivo (`30s`, `120s`, `300s`), até o limite de `MAIL_MAX_EXCEPTIONS` (padrão `3`) ou da janela `MAIL_RETRY_UNTIL_HOURS` (padrão `6h`).
   - Recusas permanentes (`5xx`, como caixa inexistente ou erro de autenticação `535`) marcam a tentativa como `failed` imediatamente.

### Recomendações por tipo de conta SMTP

| Provedor / Modo | Limite típico do provedor | Configuração sugerida no `.env` |
| --- | --- | --- |
| **Google Workspace — SMTP Relay** (`smtp-relay.gmail.com`, porta `587`) — *Recomendado para instituições* | Até **10.000** destinatários/dia (conforme licenças do domínio) | `MAIL_RATE_LIMIT_PER_MINUTE=30`, `MAIL_RATE_LIMIT_PER_DAY=8000` |
| **Google Workspace — Conta SMTP** (`smtp.gmail.com`, porta `587`, Senha de App) | Até **2.000** mensagens/dia; rajadas limitadas por minuto | `MAIL_RATE_LIMIT_PER_MINUTE=15`, `MAIL_RATE_LIMIT_PER_DAY=1800` |
| **Gmail pessoal** (`smtp.gmail.com`, porta `587`, Senha de App) — *Evitar em produção* | Até **500** mensagens/dia; throttling rigoroso | `MAIL_RATE_LIMIT_PER_MINUTE=10`, `MAIL_RATE_LIMIT_PER_DAY=450` |
| **Provedor transacional dedicado** (Amazon SES, Postmark, Resend, Mailgun) | Conforme cota contratada | `MAIL_RATE_LIMIT_PER_MINUTE=60` (ou `0`) |

> [!tip] Autenticação de domínio (SPF, DKIM e DMARC)
> Antes de ir para produção, confirme com a equipe de TI da instituição que o domínio remetente (`MAIL_FROM_ADDRESS`) possui registros **SPF**, **DKIM** e **DMARC** válidos, reduzindo rejeições e entrega em spam. Veja também os guias oficiais do Google: [SMTP Relay Service](https://support.google.com/a/answer/2956491) e [Limites de envio do Gmail no Google Workspace](https://support.google.com/a/answer/166852).

---

## 6. Filas separadas e Workers (Supervisor)

O SGE utiliza quatro filas distintas:

| Fila | O que processa | Concorrência recomendada | Timeout sugerido |
| --- | --- | --- | --- |
| `default` | Indexação do Laravel Scout (Meilisearch) e preparo de notificações (`DeliverInternshipRequestNotice`, `DeliverSupervisorEvaluationNotice`) | 1 a 2 processos | `90s` |
| `mail` | E-mails transacionais prioritários (`SendEmailDelivery`, `QueuedPasswordReset`) | **1 processo** (compartilhado com `mail-bulk`) | `60s` |
| `mail-bulk` | E-mails de cadastro em massa (`ProcessUserImport`) | Mesmo worker de `mail`, com menor prioridade (`--queue=mail,mail-bulk`) | `60s` |
| `backups` | Backups manuais disparados pela interface (`RunSystemBackup`) | **1 processo** | `960s` |

> [!important] Por que usar apenas 1 worker para `mail,mail-bulk`?
> Rodar `--queue=mail,mail-bulk` com `numprocs=1` garante duas coisas simultaneamente:
> 1. **Prioridade real:** qualquer recuperação de senha ou notificação na fila `mail` passa na frente de um lote grande em `mail-bulk`.
> 2. **Conexão SMTP única:** evita múltiplas conexões simultâneas no `smtp.gmail.com`, principal causa de erros `421 4.7.0` no Google.

### Configuração completa do Supervisor

Instale o Supervisor (`sudo apt install supervisor`) e crie `/etc/supervisor/conf.d/sge-workers.conf`:

```ini
[program:sge-worker-default]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/sge/artisan queue:work database --queue=default --sleep=3 --tries=3 --max-time=3600 --timeout=90
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=2
redirect_stderr=true
stdout_logfile=/var/www/sge/storage/logs/worker-default.log
stdout_logfile_maxbytes=20MB
stdout_logfile_backups=5
stopwaitsecs=120

[program:sge-worker-mail]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/sge/artisan queue:work database --queue=mail,mail-bulk --sleep=1 --max-time=3600 --timeout=60
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/sge/storage/logs/worker-mail.log
stdout_logfile_maxbytes=20MB
stdout_logfile_backups=5
stopwaitsecs=90

[program:sge-worker-backups]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/sge/artisan queue:work database_backups --queue=backups --sleep=5 --tries=1 --max-time=3600 --timeout=960
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/sge/storage/logs/worker-backups.log
stdout_logfile_maxbytes=20MB
stdout_logfile_backups=5
stopwaitsecs=1000
```

> [!note] Conexão dedicada `database_backups`
> Em `config/queue.php`, a conexão `database_backups` compartilha a mesma tabela `jobs` do PostgreSQL, mas utiliza `DB_BACKUP_QUEUE_RETRY_AFTER=1020` (17 minutos), acima do timeout de `RunSystemBackup` (`900s`) e do worker (`960s`). Assim, backups manuais longos nunca são reprocessados indevidamente, enquanto o padrão de `config/queue.php` para `database` (`default`, `mail` e `mail-bulk`) é `90` segundos e o `.env` de produção acima recomenda `DB_QUEUE_RETRY_AFTER=180`.

Ative e inicie os workers:

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl status
```

Referência oficial: [Laravel 13 — Queues & Supervisor Configuration](https://laravel.com/docs/13.x/queues#supervisor-configuration).

---

## 7. Agendador de tarefas (Scheduler / Cron)

Adicione uma única entrada no crontab do usuário da aplicação (`sudo crontab -u www-data -e`):

```cron
* * * * * cd /var/www/sge && php artisan schedule:run >> /dev/null 2>&1
```

Isso executa todas as rotinas registradas em `routes/console.php` (fuso `America/Sao_Paulo`):

- `documents:prune-temporary` (a cada hora) — remove temporários DOCX/PDF órfãos com mais de 1 hora
- `internships:sync-execution-status` (`00:05`) — reconcilia status de execução de estágios
- `backup:clean` (`01:00`) — aplica política de retenção de backups
- `backup:run` (`01:30`) — gera backup completo diário (banco + arquivos configurados)
- `holidays:prepare` (`03:00`) — atualiza feriados nacionais, estaduais e municipais
- `internship-requests:notify-office` (`08:00`) — resumo diário de solicitações e pedidos de cancelamento pendentes ao Setor
- `internships:notify-projected-end` (`08:05`) — aviso de término previsto ao Discente
- `backup:monitor` (`08:10`) — verifica saúde dos backups e envia alerta em caso de falha

Detalhes operacionais em [Schedules](doc:schedules) e [Laravel 13 — Task Scheduling](https://laravel.com/docs/13.x/scheduling#running-the-scheduler).

---

## 8. Servidor web (Nginx + PHP-FPM) e HTTPS

Exemplo de virtual host Nginx em `/etc/nginx/sites-available/sge.conf`, baseado na configuração oficial do Laravel:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name estagios.sua-instituicao.edu.br;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name estagios.sua-instituicao.edu.br;

    root /var/www/sge/public;
    index index.php;

    charset utf-8;
    client_max_body_size 25M;

    # Certificados TLS (gerenciados por Certbot ou certificado institucional)
    ssl_certificate /etc/letsencrypt/live/estagios.sua-instituicao.edu.br/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/estagios.sua-instituicao.edu.br/privkey.pem;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/run/php/php8.5-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_hide_header X-Powered-By;
        fastcgi_read_timeout 120;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

Ajustes recomendados no `php.ini` do PHP-FPM (`/etc/php/8.5/fpm/php.ini`):

- `upload_max_filesize = 20M` e `post_max_size = 25M` (compatível com uploads de templates `.docx` e evidências de emancipação)
- `memory_limit = 256M` (ou `512M` para importações CSV maiores e geração de documentos)
- `expose_php = Off`
- **OPcache habilitado** (`opcache.enable=1`, `opcache.validate_timestamps=0` em produção com reload do PHP-FPM a cada deploy)

Referências oficiais: [Laravel 13 — Nginx](https://laravel.com/docs/13.x/deployment#nginx), [Laravel 13 — Configuring Trusted Proxies](https://laravel.com/docs/13.x/requests#configuring-trusted-proxies) e [Certbot / Let's Encrypt](https://certbot.eff.org/).

> [!important] Uso atrás de proxy reverso, load balancer ou Cloudflare (`TRUSTED_PROXIES`)
> Quando o HTTPS termina em um proxy reverso à frente do Nginx/PHP (ex.: Cloudflare, Traefik, Nginx Proxy Manager ou balanceador institucional), configure `TRUSTED_PROXIES` no `.env` com o IP/CIDR do proxy (ex.: `127.0.0.1,10.0.0.0/8`) ou `*` se a aplicação só aceitar tráfego proveniente desse proxy. Sem `config/trustedproxy.php` configurado, uploads do Livewire (URLs assinadas), o rate limit por IP no login e cookies seguros podem falhar. Quando o Nginx fala diretamente com o PHP-FPM sem proxy à frente, deixe `TRUSTED_PROXIES` vazio.

---

## 9. Permissões e armazenamento

Garanta que o usuário do PHP-FPM e dos workers (`www-data`) seja dono dos diretórios graváveis e que o diretório temporário de documentos tenha permissão restrita:

```bash
sudo chown -R www-data:www-data /var/www/sge/storage /var/www/sge/bootstrap/cache
sudo chmod -R 775 /var/www/sge/storage /var/www/sge/bootstrap/cache

sudo mkdir -p /var/www/sge/storage/app/private/generated-documents-tmp
sudo chown www-data:www-data /var/www/sge/storage/app/private/generated-documents-tmp
sudo chmod 700 /var/www/sge/storage/app/private/generated-documents-tmp

sudo mkdir -p /var/www/sge/storage/app/backups
sudo chown www-data:www-data /var/www/sge/storage/app/backups
sudo chmod 750 /var/www/sge/storage/app/backups
```

---

## 10. Primeiro deploy e rotina de atualização

O SGE oferece automação pronta para o primeiro deploy e para atualizações contínuas, evitando passos esquecidos e executando cada etapa Artisan pós-atualização em um subprocesso PHP novo (sem manter código antigo em memória):

- **`./scripts/bootstrap.sh`** — script inicial para servidores sem `vendor/`: valida PHP 8.5+ e Composer, cria `.env` a partir de `.env.example` (pausando para configuração se ainda não existir), instala as dependências PHP e dispara `php artisan sge:deploy --skip-composer`.
- **`php artisan sge:deploy`** — valida binários, extensões PHP, configurações de produção e conectividade (PostgreSQL, Meilisearch e Gotenberg), garante as permissões dos diretórios internos (`0700`/`0750`), compila os assets, gera `APP_KEY` (somente se ausente), cria o link do storage, executa migrations, sincroniza índices do Meilisearch, roda os seeders idempotentes (cidades IBGE e feriados), otimiza os caches e oferece a criação do primeiro Administrador do Sistema (`admin:create`).
- **`php artisan sge:update`** — atualiza **por release (tags SemVer `vX.Y.Z`) por padrão**, fazendo todas as pré-checagens antes de ativar o modo de manutenção (working tree limpo, conectividade e busca das tags via `git fetch --tags`), opcionalmente gera backup do banco (`--with-backup`), entra em `down --refresh=15`, aplica a tag da release em detached HEAD (ou `git pull --ff-only` quando `--branch=` é informado para homologação), atualiza Composer e Vite, executa `optimize:clear`, `migrate --force`, `scout:sync-index-settings`, `optimize`, `queue:restart`, tenta recarregar o `php8.5-fpm` (OPcache) e mantém o modo de manutenção se houver falha após alterar código/banco (ou reativa automaticamente se nada foi alterado).

### 10.1. Primeiro deploy

```bash
cd /var/www/sge

# 1. Na primeira execução sem .env, cria o arquivo e pausa para configuração
./scripts/bootstrap.sh

# 2. Após configurar o .env, instala o vendor/ e executa o deploy inicial completo
./scripts/bootstrap.sh
```

Se a pasta `vendor/` já estiver instalada, você pode executar o comando Artisan diretamente:

```bash
php artisan sge:deploy
```

Opções úteis do `sge:deploy`:

- `--skip-build` — pula `npm ci` e `npm run build` (quando os assets já vêm compilados de CI/CD)
- `--skip-seed` — pula `db:seed --force`
- `--skip-admin` — pula a etapa interativa de `admin:create`
- `--skip-checks` — ignora falhas de conectividade com Meilisearch e Gotenberg
- `--force-key` — regenera a `APP_KEY` mesmo que já exista uma definida
- `--no-interaction` — executa sem prompts interativos (útil em automações)

> [!important] Por que executar `db:seed --force` (ou `migrate --force --seed`) em produção?
> O `DatabaseSeeder` executa `CitySeeder` (catálogo oficial de municípios brasileiros do IBGE em `database/data/cities.json`) e `HolidaySeeder` (população inicial de feriados via `holidays:prepare`), ambos idempotentes e já sincronizados com o Meilisearch. Sem o seed inicial, não haverá cidades cadastradas para criação de campus, endereços de usuários ou concedentes.

> [!tip] Importação de dados legados ou índices existentes
> Se o banco já contiver registros restaurados antes do primeiro boot, rode `php artisan scout:import` para os modelos pesquisáveis após `scout:sync-index-settings` e verifique o processamento na fila `default`.

### 10.2. Rotina de atualização (novas versões)

Em produção, o `sge:update` atualiza **apenas por tags de release estáveis (`vX.Y.Z`)** por padrão, evitando subir commits intermediários da `master`:

```bash
cd /var/www/sge

# Atualiza para a última release estável (ex.: v1.2.0)
php artisan sge:update

# Atualiza para a última release gerando backup do banco antes
php artisan sge:update --with-backup

# Aplica uma release específica (inclusive para rollback)
php artisan sge:update --release=v1.2.0

# Homologação: acompanha uma branch específica em vez de releases
php artisan sge:update --branch=master
```

Opções úteis do `sge:update`:

- `--release=<tag>` — aplica uma tag SemVer específica (padrão: última tag estável `vX.Y.Z` no remoto)
- `--branch=<nome>` — acompanha uma branch específica via `git pull --ff-only` (recomendado apenas para homologação; mutuamente exclusivo com `--release`)
- `--remote=<nome>` — define o remote Git (padrão: `origin`)
- `--with-backup` — executa `php artisan backup:run --only-db` antes de entrar em manutenção
- `--force` — executa build, migrations, otimizações e reinício dos workers mesmo já estando na versão alvo
- `--skip-build` — pula `npm ci` e `npm run build`
- `--skip-checks` — ignora falhas de conectividade com o Meilisearch
- `--no-reload-fpm` — não tenta recarregar o serviço PHP-FPM ao final
- `--secret=<token>` — define segredo de bypass para acessar a aplicação durante a manutenção (`down --secret=...`)
- `--no-interaction` — encerra sem prompts se já estiver na versão alvo (a menos que `--force` seja informado)

> [!important] Sempre execute `php artisan queue:restart` após cada deploy
> O `sge:update` já executa `php artisan queue:restart` automaticamente. Caso faça uma atualização manual, não esqueça desse passo: os workers de fila mantêm o código PHP carregado em memória e, sem `queue:restart`, continuam executando a versão anterior até expirar `--max-time`.

### 10.3. Passos manuais equivalentes (referência)

Caso prefira executar cada etapa manualmente em vez de usar os scripts:

```bash
# Primeiro deploy manual
composer install --no-dev --optimize-autoloader --no-interaction
npm ci && npm run build
php artisan key:generate --force
php artisan storage:link
php artisan migrate --force
php artisan scout:sync-index-settings --no-interaction
php artisan db:seed --force
php artisan optimize
php artisan admin:create

# Atualização manual
php artisan down --refresh=15
git pull --ff-only origin master
composer install --no-dev --optimize-autoloader --no-interaction
npm ci && npm run build
php artisan migrate --force
php artisan scout:sync-index-settings --no-interaction
php artisan optimize
php artisan queue:restart
sudo systemctl reload php8.5-fpm
php artisan up
```

---

## 11. Backups, monitoramento e diagnóstico

### Backups

- O SGE usa [Spatie Laravel Backup](https://spatie.be/docs/laravel-backup/v10/introduction) com agendamentos diários (`backup:clean`, `backup:run`, `backup:monitor`) e disparo manual pela interface administrativa (fila `backups`).
- **Armazenamento externo:** em produção, configure pelo menos um disco fora do servidor principal (ex.: `s3` compatível com AWS S3 / MinIO / Cloudflare R2) em `BACKUP_DISKS=backups,s3` para que falhas no disco local não destruam os backups.
- Defina `BACKUP_ARCHIVE_PASSWORD` para criptografar os arquivos `.zip` gerados e `BACKUP_NOTIFICATION_EMAIL` para receber alertas de falha.
- Teste periodicamente a restauração em um ambiente de homologação com `php artisan sge:restore-backup` e guarde `APP_KEY` e `BACKUP_ARCHIVE_PASSWORD` em um cofre de senhas fora do servidor (sem a senha do arquivo `.zip`, o backup criptografado não pode ser restaurado).

### Monitoramento operacional e rede

- **Healthcheck HTTP:** o SGE expõe nativamente `GET /up` (configurado em `bootstrap/app.php`), ideal para monitoramento externo (Uptime Kuma, Zabbix ou monitor institucional) combinado com alerta de espaço em disco.
- **Firewall (`ufw`):** libere publicamente apenas as portas `80` e `443` (e `22` restrita para SSH por chave); mantenha `5432` (PostgreSQL), `7700` (Meilisearch) e `3000` (Gotenberg) bloqueadas externamente.

Comandos úteis no dia a dia:

```bash
# Status dos workers no Supervisor
sudo supervisorctl status

# Ver jobs que falharam definitivamente
php artisan queue:failed

# Reprocessar um job falho específico (ou todos)
php artisan queue:retry <id>

# Verificar agendamento ativo e próxima execução
php artisan schedule:list

# Conferir saúde dos backups
php artisan backup:list

# Acompanhar logs da aplicação
tail -f /var/www/sge/storage/logs/laravel.log
```

Para falhas de entrega de e-mail, o histórico administrativo do próprio SGE (tela de e-mails) mostra o status (`queued`, `sent`, `failed`) e permite solicitar nova tentativa preservando o conteúdo imutável da mensagem; veja [E-mails, notificações e entregas](doc:e-mails-notificacoes-e-entregas).

---

## 12. Checklist pré-produção

- [ ] Locale `pt_BR.UTF-8` gerado no servidor (`locale-gen pt_BR.UTF-8`)
- [ ] Firewall (`ufw`) liberando apenas `22` (SSH restrito), `80` e `443` — portas `5432`, `7700` e `3000` fechadas externamente
- [ ] `APP_ENV=production`, `APP_DEBUG=false`, `BLAZE_DEBUG=false`, `APP_URL=https://...`
- [ ] HTTPS ativo com redirecionamento `80 → 443`, `SESSION_SECURE_COOKIE=true`, `SESSION_ENCRYPT=true` e `TRUSTED_PROXIES` configurado caso haja proxy reverso/load balancer à frente
- [ ] PostgreSQL 18 acessível apenas localmente/rede privada, com `pg_dump` disponível no `PATH`
- [ ] Meilisearch em modo `production`, com `MEILISEARCH_KEY` configurado e `scout:sync-index-settings` executado
- [ ] Gotenberg `8.38.1-libreoffice` rodando via `deploy/gotenberg/compose.yaml` **somente** em `127.0.0.1:3000`, com PDFs de teste validados (fontes e quebras de página)
- [ ] Diretório `storage/app/private/generated-documents-tmp` com permissão `0700` e dono `www-data`
- [ ] SMTP configurado com SPF/DKIM/DMARC e limites `MAIL_RATE_LIMIT_*` adequados ao provedor
- [ ] Supervisor rodando `sge-worker-default`, `sge-worker-mail` (`--queue=mail,mail-bulk`, `numprocs=1`) e `sge-worker-backups`, com rotação de logs configurada (`stdout_logfile_maxbytes` e `stdout_logfile_backups`)
- [ ] Cron executando `php artisan schedule:run` a cada minuto
- [ ] Deploy inicial concluído (`./scripts/bootstrap.sh` / `php artisan sge:deploy`), incluindo migrations, `scout:sync-index-settings`, `db:seed --force`, `optimize` e `admin:create`
- [ ] Backup diário testado com `BACKUP_ARCHIVE_PASSWORD`, cópia fora do servidor (`BACKUP_DISKS=backups,s3`), restauração validada em homologação (`sge:restore-backup`) e segredos (`APP_KEY` e `BACKUP_ARCHIVE_PASSWORD`) guardados fora do servidor
- [ ] Monitoramento externo apontado para `GET /up` + alerta de espaço em disco
- [ ] Primeira tag de release criada no Git (ex.: `v1.0.0`) para atualizações controladas via `php artisan sge:update`

---

## Referências oficiais

- **Laravel 13**
  - [Deployment](https://laravel.com/docs/13.x/deployment)
  - [Queues (Rate Limiting, Priorities, Supervisor)](https://laravel.com/docs/13.x/queues)
  - [Task Scheduling](https://laravel.com/docs/13.x/scheduling)
  - [Mail](https://laravel.com/docs/13.x/mail)
  - [Laravel Scout](https://laravel.com/docs/13.x/scout)
- **Livewire & Frontend**
  - [Livewire 4 Documentation](https://livewire.laravel.com/docs)
  - [Vite — Building for Production](https://vite.dev/guide/build.html)
- **Banco de dados, busca e documentos**
  - [PostgreSQL 18 Documentation](https://www.postgresql.org/docs/18/index.html)
  - [Meilisearch — Running in Production](https://www.meilisearch.com/docs/guides/deployment/running_production)
  - [Gotenberg Documentation](https://gotenberg.dev/docs/getting-started/installation)
- **Infraestrutura, backups e SMTP**
  - [Nginx Documentation](https://nginx.org/en/docs/)
  - [Supervisor Documentation](http://supervisord.org/configuration.html)
  - [Certbot (Let's Encrypt)](https://certbot.eff.org/)
  - [Spatie Laravel Backup](https://spatie.be/docs/laravel-backup/v10/introduction)
  - [Google Workspace — SMTP Relay Service](https://support.google.com/a/answer/2956491)
  - [Google Workspace — Gmail Sending Limits](https://support.google.com/a/answer/166852)
