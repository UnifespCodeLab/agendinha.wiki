# Desenvolvimento e Fluxogramas

## 14. Desenvolvimento e Manutenção

### 14.1 Fluxo de contribuição

```mermaid
flowchart LR
    I["Issue"] --> B["Branch"] --> IMP["Implementação"] --> T["Testes"]
    T --> PR["Pull Request"] --> CR["Code Review"] --> M["Merge"] --> D["Deploy"]
```

Padrões: PEP 8 + docstrings (backend); ESLint + Prettier (frontend). Commits descritivos (`feat:`/`fix:`/`docs:`).

### 14.2 Submódulos

Ao alterar `front`/`back`, o `agendinha` aponta para commits específicos. Após atualizar:

```bash
cd agendinha
git submodule update --remote front # ou back
git add front && git commit -m "chore: atualiza submodulo front"
```

### 14.3 Dívida técnica (encontrada no código)

- **Alta — quebram funcionalidade:**
  1. Notificação usa `user=` em vez de `usuario=`;
  2. Testes importam `Paciente` inexistente;
  3. Base URL do front sem o prefixo `/agendinha/api/`.
- **Alta — segurança:**
  4. `SECRET_KEY="agendinha"` fixa;
  5. Segredos em `runtimeConfig.public`;
  6. `.env` versionado.
- **Média — consistência:**
  7. Códigos HTTP (`500` onde seria `404`; `200` onde seria `201`);
  8. `user_search_by_name` definida duas vezes em `views/user.py`;
  9. Nomes legados no Docker;
  10. Dependências não usadas no front;
  11. Confirmar o comando `send_reminders`.

### 14.4 Regra de manutenção da documentação

Sempre que uma alteração modificar **rota, entidade, variável de ambiente, regra de negócio ou fluxo relevante**, atualize a seção correspondente desta Wiki no mesmo Pull Request.

---

## 15. Fluxogramas complementares

### 15.1 Cadastro e confirmação de conta

```mermaid
flowchart TD
    A["Admin: POST /admin/usuarios/registrar {cpf, nome}"] --> B["Usuario pré-cadastrado (confirmado=false)"]
    B --> C["Usuário: POST /usuarios/registrar {cpf, email, senha}"]
    C --> D["E-mail com link /conta/:id/:token"]
    D --> E["POST /usuarios/confirmar -> confirmado=true"]
```

### 15.2 Login com Google OAuth2

```mermaid
flowchart TD
    A["Front: requestCode() (scope email profile openid)"] --> B["Troca code por tokens (oauth2.googleapis.com)"]
    B --> C["POST /usuarios/login/google {id_token, email}"]
    C --> D["Backend valida id_token + get_or_create(Usuario)"]
    D --> E{"conta sem modo_google?"}
    E -->|"sim"| F["403 (logar por e-mail)"]
    E -->|"não"| G["200: usuario + token"]
```

### 15.3 Proteção de rota no frontend

```mermaid
flowchart TD
    A["Navegação para rota"] --> B{"cookie token?"}
    B -->|"não"| C{"firsttime=='false'?"}
    C -->|"sim"| D["/login"]
    C -->|"não"| E["/boas-vindas"]
    B -->|"sim"| F["refreshAuth (GET /usuarios)"]
    F --> G{"requiresRole OK?"}
    G -->|"não"| H["redireciona por papel\nadmin -> /admin · user -> /"]
    G -->|"sim"| I["segue para a rota"]
```
