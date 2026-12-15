# Frontend

## 9. Frontend

Aplicação **Nuxt 4 (PWA)** com **Vue 3**, **TypeScript** e **Vuetify**. Estado em Pinia; consome a API via `$fetch`.

### 9.1 Estrutura

```text
agendinha-web/
|- nuxt.config.ts package.json vitest.config.ts router.options.ts
|- .env.example Makefile
|- public/ (sw.js, images/)  shared/types/ (interfaces TS)
`- app/
   |- app.vue       # loader global, header condicional, transicoes
   |- pages/        # rotas por arquivo
   |- components/   # AppointmentCard(Generator), NotificationCard/Generator,
   |                # TheHeader, ProfileImage, DeleteAccount
   |- composables/  # useApi, useAppointments, useNotification, useUser,
   |                # useGoogleCalendar, usePush
   |- stores/       # auth.ts, loader.ts (Pinia)
   |- middleware/   # auth.ts (guarda de rota + papel)
   |- plugins/      # api.ts, vcalendar.client.ts, vuetify.ts, toast.ts
   `- utils/        # date, convertToISODate, urlBase64ToUint8Array, ...
```

### 9.2 Páginas (rotas)

| Rota | Função |
|---|---|
| `/boas-vindas` | Onboarding (sem token e `firsttime` diferente de `false`) |
| `/login` | Login e-mail/senha e Google |
| `/registro` | Conclusão de cadastro |
| `/completar-informacoes` | Dados faltantes após cadastro Google |
| `/` | Home do paciente: abas Agendamentos e Calendário (`ROLE_USER`) |
| `/admin` | Painel admin: criar/editar agendamentos + calendário (`ROLE_ADMIN`) |
| `/contatos` | Lista de contatos |
| `/notificacoes` | Lista de notificações |
| `/configurar-notificacoes` | Preferências (cookies) |
| `/perfil`, `/editar-perfil` | Ver/editar perfil, foto, excluir conta |
| `/alterar-senha` | Troca de senha autenticado |
| `/pedido-alteracao-senha` | Solicita redefinição por e-mail |
| `/conta/:id/:token` | Confirmação de conta (link do e-mail) |
| `/senha/:id/:token` | Redefinição de senha (link do e-mail) |

### 9.3 Estado (Pinia)

- **`auth.ts`:** `user`, `authenticated`, `notifications`, `notReadNotifications`, `googleTokens`. Ações: `refreshAuth` (`GET /usuarios`), `authenticateUser` (`POST /usuarios/login`, grava cookie `token`), `authenticateUserGoogle`, `logout`.
- **`loader.ts`:** `isLoading` + controle do overlay global.

### 9.4 Integração com a API

Três camadas sobre o `$fetch`:
1. `runtimeConfig.public.apiBase` (`NUXT_PUBLIC_API_BASE`, fallback `http://localhost:8080/`);
2. `plugins/api.ts` — `$api` com retorno normalizado `{status, data, ...}`;
3. `composables/useApi.ts` — injeta `Authorization: Bearer <token>` do cookie.

> [!WARNING]
> O backend serve a API sob `/agendinha/api/`, mas o fallback do frontend é a raiz `http://localhost:8080/`. Configure `NUXT_PUBLIC_API_BASE` para o host **e** prefixo corretos (ex.: `http://localhost:8000/agendinha/api/`).

### 9.5 Calendário, notificações e push

Usa `v-calendar` v3 (`client-only`); agendamentos viram *attributes* (barra rosa `#E32585`). Export para o Google via `useGoogleCalendar`. PWA via `@vite-pwa/nuxt`; `usePush` registra `/sw.js`, assina o push com a chave VAPID e envia a inscrição a `POST /salvar-inscricao`; `sw.js` trata `push` e `notificationclick`.
