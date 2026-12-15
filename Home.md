# Wiki — Agendinha

**Documentação técnica e funcional do sistema de gerenciamento de consultas e exames**

- **Backend:** `agendinha-backend-simple` (Django + DRF)
- **Frontend:** `agendinha-web` (Nuxt + Vue + TypeScript)
- **Guarda-chuva:** `agendinha` (submódulos)
- **Organização:** UnifespCodeLab
- **Versão da documentação:** 1.0

> [!NOTE]
> Documentação gerada a partir da análise do código-fonte real dos repositórios. Quando o código diverge de planejamentos anteriores, **o código é a fonte de verdade** e a divergência é sinalizada.

---

## 1. Visão Geral

O **Agendinha** é uma aplicação para auxiliar pacientes (e seus responsáveis) no gerenciamento de **consultas médicas e exames**. O sistema centraliza esses compromissos em uma agenda digital, permitindo consultar, cadastrar e gerenciar agendamentos, visualizá-los em um calendário e receber **notificações push** de lembrete.

O projeto é desenvolvido pela **UnifespCodeLab**. A aplicação é identificada na interface como **"Agendinha"**.

### 1.1 Composição da solução

- **`agendinha-web`** — frontend web (Nuxt + Vue + TypeScript). Interface de interação; consome a API via HTTP/REST.
- **`agendinha-backend-simple`** — backend (Python + Django + Django REST Framework). Expõe a API, aplica regras de negócio, autentica/autoriza, persiste dados e dispara notificações.
- **`agendinha`** — repositório guarda-chuva que referencia os dois acima como submódulos git (`front` → `agendinha-web`, `back` → `agendinha-backend-simple`).

### 1.2 Origem do backend

O backend atual é uma **API Django unificada** que substituiu uma arquitetura anterior baseada em **4 microserviços Java Spring Boot** (orquestrador, usuários, agendamentos e notificações). Diversos comentários no código referenciam a migração (`"Migrado de: ...Controller"`), e os tokens JWT foram mantidos **compatíveis** com os emitidos pelos serviços Java.

### 1.3 Fluxo geral

```mermaid
flowchart TD
    U["Usuário / Navegador"] --> F["Frontend Web\nNuxt + Vue + TypeScript"]
    F -->|"HTTP/REST · Bearer token"| B["Backend\nDjango + DRF"]
    B --> DB[("PostgreSQL")]
    B -->|"Web Push / E-mail"| U
```

> [!NOTE]
> O documento de planejamento inicial falava em "Paciente" como entidade. No código real, a entidade associada ao usuário chama-se `Responsavel` (responsável) e é exposta sob o prefixo `/responsaveis`. O "paciente" é, na prática, o próprio `Usuario`. Esta Wiki usa a terminologia do código.

---

## 2. Objetivos e Funcionalidades

### 2.1 Objetivos

- Centralizar consultas e exames em uma única agenda digital.
- Facilitar a visualização dos compromissos (listas por semana/futuros e calendário).
- Permitir o cadastro e o gerenciamento de agendamentos (feito por administradores).
- Lembrar o usuário de compromissos próximos por notificações.
- Proteger os dados por autenticação (JWT) e autorização por papéis.
- Oferecer interface web organizada e responsiva (PWA).

### 2.2 Funcionalidades (conforme o código)

- **Contas e autenticação:** pré-cadastro por administrador (CPF + nome); conclusão de cadastro pelo usuário (e-mail/senha) com e-mail de confirmação; confirmação via link (`/conta/:id/:token`); login por e-mail/senha; login com **Google OAuth2**; redefinição de senha (pedido por e-mail e troca via `/senha/:id/:token`); troca de senha autenticado; atualização de perfil e foto; exclusão da conta; cadastro e login de **administradores**.
- **Responsáveis (`Responsavel`):** criar, listar, atualizar e excluir (`ADMIN`); buscar por nome ou ID (público).
- **Agendamentos:** criar, consultar, atualizar e excluir (`ADMIN`); listar todos (`ADMIN`); listar os do próprio usuário (`USER`); exportar para o **Google Calendar**; visualização em calendário (frontend).
- **Notificações:** criação automática de 4 lembretes por agendamento (1 semana, 3 dias, 1 dia e 4 horas antes — apenas datas futuras); criação em lote; listar por agendamento e por usuário; listar não lidas; marcar como lida; excluir; **Web Push** (service worker + VAPID).
- **Controle de acesso:** papéis `ROLE_USER` e `ROLE_ADMIN`; proteção de rotas no backend *e* no frontend.

> [!WARNING]
> O PDF inicial listava endpoints como `/usuarios/pacienteid/registrar` e `/notificacoes/{id}/lida`. O código real usa `/responsaveis`, pré-cadastro por admin e caminhos ligeiramente diferentes. Veja [Referência da API](Referencia-da-API).

---

## 🧭 Navegação da Wiki

- [Arquitetura e Tecnologias](Arquitetura-e-Tecnologias)
- [Backend](Backend)
- [Referência da API](Referencia-da-API)
- [Banco de Dados](Banco-de-Dados)
- [Autenticação e Segurança](Autenticacao-e-Seguranca)
- [Frontend](Frontend)
- [Instalação e Variáveis de Ambiente](Instalacao-e-Variaveis-de-Ambiente)
- [Testes e Notificações](Testes-e-Notificacoes)
- [Desenvolvimento e Fluxogramas](Desenvolvimento-e-Fluxogramas)
- [Licenciamento e Glossário](Licenciamento-e-Glossario)
