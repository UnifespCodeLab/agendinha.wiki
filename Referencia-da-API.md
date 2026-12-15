# Referência da API

## 6. Referência da API

Derivada de `restfull/urls.py` e das views. A fonte operacional definitiva é a documentação Swagger/OpenAPI.

### 6.1 Base URL e documentação

```text
Base da API: /agendinha/api/
Swagger UI: /api/docs/
Redoc: /api/redoc/
Schema JSON: /api/schema/
# Dev (padrao): http://localhost:8000/agendinha/api/
```

Endpoints protegidos exigem `Authorization: Bearer <token>`. A coluna **Auth** indica o papel: `×` público, `USER`, `ADMIN` ou `U/A` (qualquer autenticado).

### 6.2 Health Check

| Método | Endpoint | Descrição | Auth |
|---|---|---|---|
| `GET` | `/hello` | Teste de conectividade | `×` |

### 6.3 Usuários e autenticação

| Método | Endpoint | Descrição | Auth |
|---|---|---|---|
| `POST` | `/usuarios/registrar` | Conclui pré-cadastro; dispara e-mail | `×` |
| `POST` | `/usuarios/login` | Login e-mail/senha | `×` |
| `POST` | `/usuarios/login/google` | Login via Google OAuth2 | `×` |
| `POST` | `/usuarios/confirmar` | Confirma cadastro (por id ou e-mail) | `×` |
| `POST` | `/usuarios/foto` | Atualiza foto (multipart) | `U/A` |
| `POST` | `/usuarios/email/redefinir-senha` | Solicita e-mail de redefinição | `×` |
| `PUT` | `/usuarios/redefinir-senha` | Redefine a senha | `×` |
| `GET` | `/usuarios` | Dados do usuário + notificações | `U/A` |
| `GET` | `/usuarios/pesquisar?nome=` | Busca pacientes por nome | `ADMIN` |
| `PUT` | `/usuarios/update` | Atualiza nome/e-mail/responsável | `U/A` |
| `DELETE` | `/usuarios/delete` | Exclui o usuário autenticado | `U/A` |

#### Admin

| Método | Endpoint | Descrição | Auth |
|---|---|---|---|
| `POST` | `/admin/registrar` | Registra um administrador | `×` |
| `POST` | `/admin/login` | Login de administrador | `×` |
| `POST` | `/admin/usuarios/registrar` | Pré-cadastra usuário (CPF + nome) | `ADMIN` |

### 6.4 Responsáveis

| Método | Endpoint | Descrição | Auth |
|---|---|---|---|
| `GET` | `/responsaveis` | Lista responsáveis | `ADMIN` |
| `POST` | `/responsaveis/create` | Cria responsável | `ADMIN` |
| `PUT` | `/responsaveis/<id>` | Atualiza responsável | `ADMIN` |
| `DELETE` | `/responsaveis/<id>/delete` | Exclui responsável | `ADMIN` |
| `POST` | `/responsaveis/pesquisar` | Busca por nome | `×` |
| `GET` | `/responsaveis/pesquisar/<id>` | Busca por ID | `×` |

### 6.5 Agendamentos

| Método | Endpoint | Descrição | Auth |
|---|---|---|---|
| `POST` | `/agendamentos/create` | Cria agendamento | `ADMIN` |
| `GET` | `/agendamentos` | Lista todos | `ADMIN` |
| `GET` | `/agendamentos/<id>` | Consulta um agendamento | `U/A` |
| `PUT` | `/agendamentos/<id>/update` | Atualiza | `ADMIN` |
| `DELETE` | `/agendamentos/<id>/delete` | Exclui | `ADMIN` |
| `GET` | `/agendamentos/usuario` | Lista os do usuário | `USER` |
| `POST` | `/agendamentos/google` | Exporta ao Google Calendar | `U/A` |

### 6.6 Notificações

| Método | Endpoint | Descrição | Auth |
|---|---|---|---|
| `POST` | `/notificacoes` | Cria notificações automáticas | `ADMIN` |
| `POST` | `/notificacoes/conjunto` | Cria em lote | `ADMIN` |
| `GET` | `/notificacoes/<id_agendamento>` | Lista por agendamento | `U/A` |
| `GET` | `/notificacoes/usuario/<id_usuario>` | Lista por usuário | `U/A` |
| `GET` | `/notificacoes/id/<id_notificacao>` | Exclui por ID (via GET) | `U/A` |
| `POST` | `/notificacoes/naoLidas` | Lista não lidas (futuras) | `U/A` |
| `POST` | `/notificacoes/<id>/lida` | Marca como lida | `U/A` |
| `DELETE` | `/notificacoes/<id_ag>/delete` | Exclui todas de um agendamento | `ADMIN` |

### 6.7 Web Push e páginas estáticas

| Método | Endpoint | Descrição | Auth |
|---|---|---|---|
| `POST` | `/salvar-inscricao` | Salva inscrição push | `U/A` |
| `GET` | `/criar-responsavel` | Form HTML (template Django) | — |
| `GET` | `/criar-agendamento` | Form HTML (template Django) | — |
| `GET` | `/criar-notificacao` | Form HTML (template Django) | — |

### 6.8 Exemplos

```bash
# Login de usuario
curl -X POST http://localhost:8000/agendinha/api/usuarios/login \
  -H "Content-Type: application/json" \
  -d '{"email": "usuario@email.com", "senha": "senha123"}'
```

Resposta `200`:

```json
{
  "usuario": { "id_usuario": 1, "role": "ROLE_USER", "...": "..." },
  "notificacoes": [],
  "token": "eyJhbGciOi..."
}
```

```bash
# Criar agendamento (ADMIN) - data no formato dd/MM/yyyy HH:mm
curl -X POST http://localhost:8000/agendinha/api/agendamentos/create \
  -H "Authorization: Bearer SEU_TOKEN" -H "Content-Type: application/json" \
  -d '{"titulo":"Consulta","descricao":"Retorno","data":"25/12/2026 14:30","local":"Sala 3","medico":"Dra. Ana","id_usuario":1}'
```

### 6.9 Códigos de status

| Código | Significado no sistema |
|---|---|
| `200` | Sucesso (algumas criações retornam 200, não 201) |
| `204` | Sem conteúdo (lista vazia / recurso inexistente em alguns GETs) |
| `400` | Erro de validação / credenciais inválidas |
| `401` | Não autorizado (conta Google em login por senha; senha atual incorreta) |
| `403` | Proibido (cadastro já confirmado; e-mail já existe sem Google) |
| `500` | Erro interno (recurso não encontrado; falha de conversão de data) |

> [!NOTE]
> O backend usa `500` em casos que semanticamente seriam `404`. Veja sugestões em [Licenciamento e Glossário](Licenciamento-e-Glossario).
