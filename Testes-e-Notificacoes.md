# Testes e Notificações

## 12. Testes

### 12.1 Backend — pytest

Config em `pytest.ini` (`DJANGO_SETTINGS_MODULE = core.settings`, `testpaths = restfull`). Arquivos e nº de funções `test_*`:

| Arquivo | Testes |
|---|---|
| `test_auth.py` | 18 |
| `test_appointments.py` | 19 |
| `test_notifications.py` | 17 |
| `test_patients.py` | 17 |

```bash
cd agendinha-backend-simple/agendinha && source ../env/bin/activate
pytest # todos
pytest restfull/test_auth.py # um arquivo
pytest --cov=restfull --cov-report=html
```

> [!WARNING]
> **Testes desatualizados.** `conftest.py`/`test_*.py` importam `Paciente` e usam `id_paciente`/`paciente=` — entidades inexistentes hoje (hoje é `Responsavel`, e o agendamento liga-se a `Usuario`). A suíte tende a falhar na coleta. Migrar para o modelo atual.

### 12.2 Frontend — Vitest

`vitest.config.ts` define projetos `unit` (`test/{e2e,unit}/*`) e `nuxt` (`test/nuxt/*`). Ainda **não existe** o diretório `test/` — não há testes implementados; rode com `npx vitest`.

### 12.3 Teste de integração (fluxo completo)

`cadastro` → `login` → `criação de agendamento (admin)` → `geração de notificação` → `push/consulta` → `marcação como lida`.

---

## 13. Notificações

Cada notificação liga-se a um agendamento (por `id_agendamento`) e a um usuário, com estado `lida`.

### 13.1 Geração automática

`POST /notificacoes` gera até 4 lembretes: **1 semana, 3 dias, 1 dia e 4 horas** antes. Apenas datas futuras são persistidas; se nenhuma for futura, retorna `204`. A criação em lote aplica a mesma regra.

### 13.2 Ciclo de vida

```mermaid
flowchart TD
    A["Agendamento criado (ADMIN)"] --> B["POST /notificacoes"]
    B --> C{"datas futuras?\n7d · 3d · 1d · 4h"}
    C -->|"nenhuma"| D["204 No Content"]
    C -->|"alguma"| E["Notificação (lida=false)"]
    E --> F["send_push (Web Push)"]
    F --> G["Usuário consulta / recebe"]
    G --> H["POST /:id/lida -> lida=true"]
```

### 13.3 Web Push e cron

*Inscrição:* o front assina o push com a chave VAPID pública e envia a `POST /salvar-inscricao` (`PushSubscription`). *Envio:* `send_push(...)` usa `pywebpush` com `VAPID_PRIVATE_KEY`. *Cron:* `manage.py send_reminders` conforme `REMINDER_CRON_SCHEDULE`; `Agendamento.lembrete_enviado` controla o disparo único.

> [!WARNING]
> **Bug conhecido:** `notification_create` cria `Notificacao(..., user=user)`, mas o campo do model é `usuario` (corrigir para `usuario=user`). Em `notification_create_batch`, as notificações não associam `usuario`, impedindo o push. Verifique também se o comando `send_reminders` existe em `management/commands/`.
