# deploy/ — cómo se despliega en el VPS

QA (`https://qa.testingwebapp.site`) y PROD (`https://prod.testingwebapp.site`)
corren en un VPS compartido (Ubuntu 24, nginx + certbot en el host), cada uno
como un proyecto de docker compose (`tp6-qa`, `tp6-prod`). Es el **fallback
local** de la guía: *self-hosted runner + docker compose como QA/PROD*. El
porqué de cada decisión está en [`decisiones.md`](../decisiones.md).

| Archivo | Qué es |
|---|---|
| `compose.yml` | El stack (mysql + backend + frontend) por imagen `sha-<sha>`. El job de deploy lo copia **del mismo commit** que despliega. |
| `.env.example` | Nombres de las variables del `.env` de cada entorno, con placeholders. |
| `nginx/*.conf` | Copias de los vhosts del host (las líneas SSL las maneja certbot). |

## El flujo: todo está en el workflow

El runner self-hosted (`tp6-vps`) está **instalado en el VPS**, así que el
deploy son comandos de `docker compose` escritos en `.github/workflows/ci.yml`
(jobs `deploy-qa` y `deploy-prod`) y en `rollback.yml`:

```
merge a main
  └─ build-backend / build-frontend   (ubuntu-latest: tests, coverage, push ghcr.io/...:sha-<sha>)
      └─ deploy-qa                    (runner en el VPS)
          ├─ checkout de este commit (deploy/compose.yml, tp2/backend/db/init.sql)
          ├─ cp compose.yml init.sql /opt/ingsoft3-tp6/qa/
          ├─ IMAGE_TAG=<sha> docker compose -p tp6-qa pull
          ├─ IMAGE_TAG=<sha> docker compose -p tp6-qa up -d --wait
          └─ smoke (.github/actions/smoke-test): /api/health version == sha, /api/health/db, /
      └─ integracion → e2e            (contra QA)
      └─ deploy-prod                  (environment production: APROBACIÓN MANUAL)
          └─ lo mismo en /opt/ingsoft3-tp6/prod con -p tp6-prod y la MISMA imagen sha-<sha>
```

**Rollback:** `.github/workflows/rollback.yml` (workflow_dispatch con el `sha`
de un deploy bueno): los mismos pasos en PROD, con el `compose.yml` de ese
commit. No revierte datos ni esquema.

## Qué vive dónde

| Qué | Dónde | En el repo |
|---|---|---|
| Lógica del deploy | `ci.yml` / `rollback.yml` | sí |
| `compose.yml`, `init.sql` | se copian en cada deploy a `/opt/ingsoft3-tp6/{qa,prod}/` | sí (`deploy/`, `tp2/backend/db/`) |
| Contraseñas, `JWT_SECRET`, `SENTRY_DSN` (sólo PROD), `FRONT_PORT` | `/opt/ingsoft3-tp6/{qa,prod}/.env` (`tp6runner`, 600) | **no**: sólo `deploy/.env.example` |
| vhosts de nginx | `/etc/nginx/sites-available/` | copia en `deploy/nginx/` |
| Imágenes | `ghcr.io/ivanjalid1/ingsoft3-tp01-{backend,frontend}:sha-<sha>` (públicas, se bajan sin login) | — |

Cada entorno tiene su `.env`, su proyecto compose y su volumen
(`tp6-qa_db_data`, `tp6-prod_db_data`): **una base por entorno**.

## Runner self-hosted en el VPS

**Por qué:** desde los runners de GitHub hubo 4 cortes de red hacia el VPS
(TP7). El runner self-hosted abre él la conexión **saliente** a GitHub
(long polling) para pedir trabajos: no hay que abrir puertos y la ruta
Azure → VPS deja de usarse. Los builds siguen en `ubuntu-latest`.

- Usuario `tp6runner`, sin sudo, en el grupo `docker` (lo necesita para
  correr `docker compose`). El grupo `docker` en el host equivale a root:
  es la contra de este diseño, aceptada para que el deploy sea visible y
  versionado en el workflow.
- Repo público: ningún workflow de un fork corre sin aprobación del dueño
  (*Settings → Actions → Approval for running fork pull request workflows* =
  todos los contribuidores externos). Y los jobs de deploy sólo corren en
  push a `main`.

**Instalación:**

```bash
sudo useradd -m -s /bin/bash tp6runner
sudo usermod -aG docker tp6runner
sudo -u tp6runner bash -c 'mkdir ~/actions-runner && cd ~/actions-runner &&
  curl -fsSL https://github.com/actions/runner/releases/download/v<ver>/actions-runner-linux-x64-<ver>.tar.gz | tar xz &&
  ./config.sh --unattended --url https://github.com/<owner>/<repo> --token <token> --name tp6-vps --labels self-hosted,tp6-vps --no-default-labels'
cd /home/tp6runner/actions-runner && sudo ./svc.sh install tp6runner && sudo ./svc.sh start
sudo npx -y playwright@<versión-del-package.json> install-deps chromium
```

Si el runner está caído, los jobs quedan en *Queued*: revisar
`systemctl status actions.runner.*tp6-vps*`.

## Setup desde cero en un VPS nuevo

```bash
# 1. Directorios de los entornos (dueño: el usuario del runner)
sudo install -d -o root -g root -m 755 /opt/ingsoft3-tp6
sudo install -d -o tp6runner -g tp6runner -m 750 /opt/ingsoft3-tp6/qa /opt/ingsoft3-tp6/prod

# 2. Un .env por entorno (partir de deploy/.env.example; FRONT_PORT 3610 qa / 3620 prod;
#    cada secreto con: openssl rand -hex 24, distintos entre QA y PROD)
sudo -u tp6runner sh -c 'umask 077; cat > /opt/ingsoft3-tp6/qa/.env'     # pegar y Ctrl-D
sudo -u tp6runner sh -c 'umask 077; cat > /opt/ingsoft3-tp6/prod/.env'

# 3. DNS: registros A  qa.testingwebapp.site y prod.testingwebapp.site → IP del VPS

# 4. vhosts + TLS
sudo cp deploy/nginx/*.conf /etc/nginx/sites-available/
sudo ln -s /etc/nginx/sites-available/qa.testingwebapp.site.conf   /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/prod.testingwebapp.site.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d qa.testingwebapp.site
sudo certbot --nginx -d prod.testingwebapp.site

# 5. GitHub: environments "qa" y "production" (este con required reviewer)
```
