# Instalação e Variáveis de Ambiente

## 10. Variáveis de Ambiente

Mantenha configurações sensíveis em variáveis de ambiente. **Valores reais não devem ser publicados** na Wiki, no Git ou em capturas de tela.

### 10.1 Backend (`.env`)

| Variável | Finalidade | Default |
|---|---|---|
| `DEBUG` | Modo debug | `True` |
| `DJANGO_SECRET_KEY` | Chave do Django | insegura embutida |
| `SECURITY_TOKEN` | Assinatura do JWT (HS256) | cai no `SECRET_KEY` |
| `SECURITY_EMISSOR` | Emissor (`iss`) esperado | `agendinha-api-django` |
| `DATABASE_NAME/USER/PASSWORD` | Banco | `agendinha_db` / `...` |
| `DATABASE_HOST/PORT` | Host/porta | `localhost` / `5432` |
| `CORS_ALLOWED_ORIGINS` | Origens (CSV) | `localhost:3000,8080` |
| `ALLOWED_HOSTS` | Hosts (CSV) | `localhost,127.0.0.1` |
| `FRONTEND_URL` | Base do front (links e-mail) | `localhost:3000` |
| `SERVER_PORT` | Porta (`docker-compose`) | `8000` |
| `GOOGLE_CLIENT_ID/SECRET` | OAuth2 | — |
| `GOOGLE_TOKEN_URI` | Token URI do Google | — |
| `EMAIL_HOST_USER/PASSWORD` | SMTP (Gmail) | — |
| `VAPID_PUBLIC/PRIVATE_KEY` | Web Push | — |
| `VAPID_ADMIN_EMAIL` | Contato das claims VAPID | — |
| `REMINDER_CRON_SCHEDULE` | Agenda do cron (Docker) | — |

SMTP fixado em `smtp.gmail.com:587` (TLS) no `settings.py`.

### 10.2 Frontend (`.env`)

| Variável | Finalidade |
|---|---|
| `NUXT_PUBLIC_API_BASE` | URL base da API (fallback `localhost:8080/`) |
| `NUXT_GOOGLE_CLIENT_ID` | Client ID do OAuth |
| `NUXT_GOOGLE_CLIENT_SECRET` | Client Secret (⚠️ ver aviso) |
| `NUXT_VAPID_PUBLIC_KEY` | Chave pública de push |
| `NUXT_VAPID_PRIVATE_KEY` | Chave privada de push (⚠️ ver aviso) |

> [!WARNING]
> `NUXT_GOOGLE_CLIENT_SECRET` e `NUXT_VAPID_PRIVATE_KEY` estão sob `runtimeConfig.public` — embarcados no bundle do cliente. Segredos não deveriam ser públicos.

---

## 11. Instalação e Execução

**Pré-requisitos:** backend — Python 3.10+ (Docker usa 3.12), PostgreSQL 14+, Git; frontend — Node.js + npm.

### 11.1 Clonar com submódulos

```bash
git clone --recursive https://github.com/UnifespCodeLab/agendinha.git
# ou, apos clonar sem --recursive:
git submodule update --init --recursive
```

### 11.2 Backend — manual

```bash
git clone https://github.com/UnifespCodeLab/agendinha-backend-simple.git
cd agendinha-backend-simple
python -m venv env && source env/bin/activate # Windows: env\Scripts\activate
pip install -r requirements.txt
cp .env.example .env # preencha os valores
# crie o banco PostgreSQL (DATABASE_NAME)
cd agendinha
python manage.py makemigrations && python manage.py migrate
python manage.py createsuperuser # opcional
python manage.py runserver # http://localhost:8000
```

API em `/agendinha/api/`; Swagger em `/api/docs/`; Admin em `/admin/`. O `manage.py` está em `agendinha-backend-simple/agendinha/`.

### 11.3 Backend — Docker Compose

Sobe **postgres**, **api** e **cron** (lembretes).

```bash
cp .env.example .env
docker-compose up -d
docker-compose down
```

> [!WARNING]
> O `Dockerfile`/`docker-compose.yml` ainda referenciam diretórios de nomes antigos, enquanto o projeto usa `agendinha/`. Ajuste `working_dir` e o caminho do cron antes de usar o build Docker.

### 11.4 Frontend

```bash
git clone https://github.com/UnifespCodeLab/agendinha-web.git
cd agendinha-web
npm install # postinstall roda "nuxt prepare"
cp .env.example .env # configure NUXT_PUBLIC_API_BASE
npm run dev # http://localhost:3000 (dev:host p/ rede local)
```

Scripts: `dev`, `dev:host`, `build`, `generate`, `preview`, `lint:eslint`, `lint:prettier`, `lint:fix`, `lint:full`.
