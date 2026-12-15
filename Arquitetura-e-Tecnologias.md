# Arquitetura e Tecnologias

## 3. Arquitetura do Sistema

A arquitetura é **cliente-servidor**. O frontend faz chamadas HTTP/REST para a API (Django/DRF), que aplica regras de negócio, valida, autentica/autoriza e acessa o PostgreSQL. Serviços externos (Google, SMTP, Web Push) são integrados pelo backend e/ou pelo frontend.

### 3.1 Visão de componentes

```mermaid
flowchart TD
    U["Usuário / Navegador"] --> FE["agendinha-web\n(Nuxt 4 PWA)\nPages · Pinia · $api · sw.js"]
    FE -->|"/agendinha/api/*"| BE["agendinha-backend-simple\n(Django + DRF)\nurls · views · permissions · auth · models"]
    FE -->|"OAuth"| EXT["Google OAuth\nSMTP · Web Push"]
    BE --> EXT
    BE --> DB[("PostgreSQL")]
```

### 3.2 Responsabilidades por camada

| Camada | Responsabilidade |
|---|---|
| **Frontend** | Renderizar páginas/componentes, capturar entradas, validar na interface, gerenciar estado/sessão (token em cookie), exibir calendário e notificações, registrar o service worker de push, iniciar o OAuth do Google. |
| **Backend** | Expor a API REST, validar dados (serializers), aplicar regras de negócio, autenticar via JWT e autorizar por papel, gerar notificações, enviar e-mails e push, integrar com o Google. |
| **Banco de dados** | Persistir `Usuario`, `Responsavel`, `Agendamento`, `Notificacao` e `PushSubscription`. |

### 3.3 Integrações externas

Google OAuth2 / Google Calendar; SMTP (Gmail) para e-mails de confirmação e redefinição; Web Push (VAPID); e um serviço **cron** (Docker) para envio de lembretes (`manage.py send_reminders`).

### 3.4 Prefixo de rotas

Todas as rotas ficam sob `/agendinha/api/` (em `core/urls.py`). O Swagger está em `/api/docs/`, o Redoc em `/api/redoc/` e o schema em `/api/schema/`.

---

## 4. Tecnologias

As versões vêm de `requirements.txt` (backend) e `package.json` (frontend).

### 4.1 Backend

| Área | Tecnologia | Versão |
|---|---|---|
| Linguagem | Python | 3.12 (Docker) |
| Framework web | Django | 5.2.8 |
| API REST | Django REST Framework | 3.15.2 |
| JWT (SimpleJWT) | `djangorestframework-simplejwt` | 5.3.1 |
| JWT customizado | `PyJWT` | 2.10.1 |
| Banco / driver | PostgreSQL / `psycopg2-binary` | 2.9.10 |
| Doc API | `drf-spectacular` | 0.27.2 |
| CORS | `django-cors-headers` | 4.5.0 |
| Senhas | `bcrypt` | 4.2.1 |
| Env vars | `python-dotenv` | 1.2.1 |
| Testes | `pytest-django` | 4.9.0 |
| Imagem | `pillow` | 12.1.0 |
| OAuth/Google | `django-allauth` / `google-auth` / `google-api-python-client` | 65.14.3 / 2.48.0 / 2.191.0 |
| Web Push | `pywebpush` | 2.3.0 |

### 4.2 Frontend

| Área | Tecnologia | Versão |
|---|---|---|
| Framework | Nuxt | `^4.5.2` |
| UI | Vue 3 + Vuetify | `vuetify ^3.7.0` |
| Estado | Pinia + `@pinia/nuxt` | `2.2` / `^0.7.0` |
| Build | Vite + `vite-plugin-vuetify` | `^2.1.1` |
| Calendário | `v-calendar` | `^3.1.2` |
| Login Google | `vue3-google-login` / `google-auth-library` | `^2.0.33` |
| PWA / Push | `@vite-pwa/nuxt` | `^1.1.1` |
| HTTP | `ofetch` (`$fetch` nativo) | — |
| UX | `vue-toast-notification` / `moment` | `^3.1.3` / `^2.30.1` |
| Tipagem | TypeScript | `^5.8.3` |
| Testes | Vitest / `@vue/test-utils` | `^3.2.4` / `^2.4.6` |

> [!WARNING]
> Dependências instaladas mas não usadas no código: `@schedule-x/*` (o calendário efetivo é o `v-calendar`) e `jest`/`ts-jest` (o runner é o Vitest). Candidatas à remoção.
