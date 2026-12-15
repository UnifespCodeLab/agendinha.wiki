# Autenticação e Segurança

## 8. Autenticação e Segurança

A API usa **JWT**. Após o login, o cliente recebe um token enviado em `Authorization: Bearer <token>`.

### 8.1 Geração do token

Assinado com **HS256** e a chave `SECURITY_TOKEN`. Claims:

```json
{
  "sub": "usuario@email.com",
  "iss": "agendinha-api-django",
  "idUsuario": 123,
  "role": "ROLE_USER",
  "iat": 1700000000,
  "exp": 1700086400
}
```

> `exp = agora + 24h`

### 8.2 Validação

`JWTAuthentication` lê o header, decodifica com `SECURITY_TOKEN` + `HS256` validando o emissor (com fallback sem validar `iss` para compatibilidade com tokens Java), exige `sub` e `idUsuario`, e monta `UserLoggedInfo` como `request.user` — sem ida ao banco.

### 8.3 Autorização por papel

| Classe | Regra |
|---|---|
| `IsAdmin` | `role == ROLE_ADMIN` |
| `IsUser` | `role == ROLE_USER` |
| `IsAdminOrUser` | `role ∈ {ROLE_ADMIN, ROLE_USER}` |
| `IsOwnerOrAdmin` | admin, ou dono (`obj.id_usuario == request.user.id_usuario`) |

### 8.4 Fluxo de login

```mermaid
flowchart TD
    A["Cliente envia e-mail/senha"] --> B["POST /usuarios/login"]
    B --> C{"senha OK?"}
    C -->|"não"| ERR["400 / 401"]
    C -->|"sim"| D{"modo_google?"}
    D -->|"sim"| ERR
    D -->|"não"| OK["Gera JWT (24h)\n200: usuario + token"]
```

### 8.5 Senhas — BCrypt

Senhas são armazenadas com BCrypt (`bcrypt.hashpw/checkpw`), compatível com o `BCryptPasswordEncoder` do Java. Nunca em texto puro.

### 8.6 Login com Google OAuth2

*Frontend:* inicia o *code flow*, troca o código por tokens e chama `POST /usuarios/login/google` com `{token(id_token), email}`. *Backend:* valida o `id_token`, faz `get_or_create` do usuário (`modo_google=True` em contas novas, baixa a foto) e emite o JWT. Contas sem `modo_google` recebem `403`.

> [!WARNING]
> **Alertas de segurança no código:**
> 1. `SECRET_KEY = "agendinha"` fixa vira *fallback* de `SECURITY_TOKEN`; defina `SECURITY_TOKEN` por ambiente.
> 2. `.env` versionado no backend.
> 3. `googleClientSecret` e `vapidPrivateKey` expostos em `runtimeConfig.public` do Nuxt (enviados ao cliente).
> 4. `CORS_ALLOW_ALL_ORIGINS = DEBUG` — garanta `DEBUG=False` em produção.
