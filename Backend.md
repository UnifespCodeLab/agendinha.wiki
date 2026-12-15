# Backend

## 5. Backend

O backend é uma API em Python com Django e Django REST Framework. O projeto Django chama-se `core` e o app principal, `restfull`.

### 5.1 Estrutura de diretórios

```text
agendinha-backend-simple/
|- Dockerfile docker-compose.yml requirements.txt .env.example
`- agendinha/
   |- manage.py pytest.ini
   |- core/          # settings.py, urls.py, wsgi.py, asgi.py
   |- restfull/
   |  |- models.py   # entidades persistidas
   |  |- authentication.py # JWT customizado
   |  |- permissions.py    # IsAdmin / IsUser / IsAdminOrUser / IsOwnerOrAdmin
   |  |- urls.py     # rotas da API
   |  |- admin.py    # Django Admin
   |  |- services.py utils.py schema.py conftest.py test_*.py
   |  |- serializers/ # user admin guardian appointment notification
   |  |- views/       # user admin guardian appointment
   |  |               # notification subscription utils
   |  `- migrations/
   |- templates/     # e-mails HTML e paginas estaticas
   `- static/
```

> [!NOTE]
> Os `serializers` e as `views` — monolíticos no planejamento — estão de fato **modularizados por domínio** em pacotes.

### 5.2 Principais arquivos

| Arquivo | Responsabilidade |
|---|---|
| `models.py` | Entidades (`Usuario`, `Responsavel`, `Agendamento`, `Notificacao`, `PushSubscription`) e lógica de senha/token. |
| `serializers/` | Validação e transformação de entrada/saída por domínio. |
| `views/` | Lógica dos endpoints (function-based views com `@api_view`). |
| `urls.py` | Rotas da API. |
| `authentication.py` | `JWTAuthentication` e `UserLoggedInfo`. |
| `permissions.py` | Autorização por papel. |
| `admin.py` | Registro no Django Admin. |
| `core/settings.py` | Configuração central. |

### 5.3 Ciclo de uma requisição

```mermaid
flowchart TD
    REQ["Requisição HTTP"] --> URL["urls.py"]
    URL --> AUTH["JWTAuthentication\ncria UserLoggedInfo"]
    AUTH --> PERM["Permission\nIsAdmin / IsUser / IsAdminOrUser"]
    PERM --> VIEW["View (@api_view)"]
    VIEW --> SER["Serializer\nvalidação"]
    SER --> MOD["Model"]
    MOD --> DB[("PostgreSQL")]
```

A autenticação não busca o usuário no banco a cada requisição: monta um objeto leve `UserLoggedInfo` a partir dos claims do token. Views que precisam do registro completo recarregam-no com `Usuario.objects.get(...)`.

> [!WARNING]
> **Bug latente:** em `notification_create`, a notificação é criada com `user=user`, mas o campo do model é `usuario`. Além disso, em `settings.py` a `SECRET_KEY` é reatribuída para a string fixa `"agendinha"` após ler o ambiente. Veja [Autenticação e Segurança](Autenticacao-e-Seguranca) e [Desenvolvimento e Fluxogramas](Desenvolvimento-e-Fluxogramas).
