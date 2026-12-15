# Banco de Dados

## 7. Banco de Dados

Usa **PostgreSQL**. O modelo reflete `restfull/models.py`.

### 7.1 Diagrama entidade-relacionamento

```mermaid
erDiagram
    RESPONSAVEL ||--o{ USUARIO : "1 : N"
    USUARIO ||--o{ AGENDAMENTO : "1 : N"
    USUARIO ||--o{ NOTIFICACAO : "1 : N"
    USUARIO ||--o{ PUSHSUBSCRIPTION : "1 : N"
    AGENDAMENTO ..o{ NOTIFICACAO : "ref. lógica (id_agendamento)"

    RESPONSAVEL {
        bigint id_responsavel PK
        string nome
        string telefone UK
    }

    USUARIO {
        bigint id_usuario PK
        string nome
        string email
        string cpf UK
        string senha
        string role
    }

    AGENDAMENTO {
        bigint id_agendamento PK
        datetime data
        string local
        string medico
    }

    NOTIFICACAO {
        bigint id_notificacao PK
        bigint id_agendamento
        datetime data
        boolean lida
    }

    PUSHSUBSCRIPTION {
        bigint id PK
        string endpoint
        string p256dh
        string auth
    }
```

> [!NOTE]
> `Notificacao.id_agendamento` é um `BigIntegerField` simples, **não** uma `ForeignKey`. A associação é lógica (por valor).

### 7.2 Entidades

#### `usuario` — identificação e autenticação

| Campo | Tipo | Observações |
|---|---|---|
| `id_usuario` | `BigAutoField (PK)` | |
| `nome` | `CharField(255)` | `blank` |
| `email` | `EmailField` | indexado |
| `cpf` | `CharField(14)` | `unique`, `blank` |
| `senha` | `CharField(255)` | hash **BCrypt** |
| `cadastro_confirmado` | `Boolean` | default `False` |
| `responsavel` | `FK -> Responsavel` | `SET_NULL` |
| `role` | `CharField` | `ROLE_USER` (default) / `ROLE_ADMIN` |
| `foto_perfil` | `ImageField` | upload em `images/` |
| `modo_google` | `Boolean` | conta via Google |
| `timeout_seconds` | `BigInteger` | validade do token de e-mail |
| `ativar_notificacoes_consultas` | `Boolean` | default `True` |

Métodos: `set_password`/`check_password` (BCrypt); `make_token`/`check_token` (HMAC-SHA256 para links de e-mail); `save_image_from_url` (foto do Google).

#### Demais entidades

- **`responsavel`**: `id_responsavel (PK)`, `nome`, `telefone (unique)`.
- **`agendamento`**: `id_agendamento (PK)`, `titulo`, `descricao`, `data` (indexado, ordenação padrão), `local`, `medico (nullable)`, `usuario (FK, SET_NULL)`, `lembrete_enviado` (usado pelo job de lembretes).
- **`notificacao`**: `id_notificacao (PK)`, `id_agendamento` (indexado), `data`, `lida`, `titulo`, `descricao`, `usuario (FK, SET_NULL)`.
- **`pushsubscription`**: `id (PK)`, `usuario (FK)`, `endpoint`, `p256dh`, `auth`.

### 7.3 Migrations

`0001_initial` (criação), `0002_alter_usuario_cpf`, `0003_alter_usuario_email`.

> [!WARNING]
> **Divergência:** o PDF modelava `PACIENTE` entre `USUARIO` e `AGENDAMENTO`. No código, o `Agendamento` referencia diretamente o `Usuario`; a entidade adicional é o `Responsavel`.
