# Licenciamento e Glossário

## 16. Licenciamento de Software

Esta seção registra as licenças identificadas no levantamento das dependências utilizadas pelo Agendinha. As informações refletem os metadados dos pacotes listados no documento de levantamento e devem ser confirmadas nas fontes oficiais antes de uma distribuição. Este resumo é informativo e não substitui os arquivos legais de licença dos projetos ou das dependências.

### 16.1 Licença dos próprios projetos

No levantamento realizado, os repositórios `agendinha-web` e `agendinha-backend-simple` não possuem arquivo `LICENSE`. O frontend também não declara um campo `license` no `package.json`; no backend, o README informa apenas que o projeto é mantido pela UnifespCodeLab, o que não constitui uma licença de software.

- **Situação:** licença dos projetos ainda não definida/documentada.
- **Ação pendente:** decidir com a equipe responsável se os projetos serão de código aberto (por exemplo, MIT, Apache-2.0 ou GPL-3.0) ou proprietários; depois, adicionar o arquivo `LICENSE` aos dois repositórios.

A ausência de uma licença explícita não concede automaticamente ao público permissão para usar, modificar ou redistribuir o código. A decisão deve ser registrada antes de divulgar o projeto sob uma licença específica.

### 16.2 Backend — dependências Python

A tabela apresenta as dependências e versões registradas no levantamento de `requirements.txt`.

| Pacote | Versão | Licença identificada |
|---|---|---|
| `Django` | 5.2.8 | BSD-3-Clause |
| `djangorestframework` | 3.15.2 | BSD-3-Clause |
| `psycopg2-binary` | 2.9.10 | LGPL (confirmar versão/termos aplicáveis) |
| `djangorestframework-simplejwt` | 5.3.1 | MIT |
| `PyJWT` | 2.10.1 | MIT |
| `python-dotenv` | 1.2.1 | BSD-3-Clause |
| `drf-spectacular` | 0.27.2 | BSD-3-Clause |
| `django-cors-headers` | 4.5.0 | MIT |
| `bcrypt` | 4.2.1 | Apache-2.0 |
| `pytest-django` | 4.9.0 | BSD-3-Clause |
| `requests` | 2.32.3 | Apache-2.0 |
| `pillow` | 12.1.0 | MIT-CMU (HPND) |
| `django-allauth` | 65.14.3 | MIT |
| `cryptography` | 46.0.5 | Apache-2.0 ou BSD-3-Clause (dupla) |
| `google-auth` | 2.48.0 | Apache-2.0 |
| `google-api-python-client` | 2.191.0 | Apache-2.0 |
| `google-auth-oauthlib` | 1.3.0 | Apache-2.0 |
| `pywebpush` | 2.3.0 | MPL-2.0 |

### 16.3 Frontend — dependências JavaScript/TypeScript

As faixas de versão abaixo foram transcritas do levantamento de `package.json`. A licença de cada pacote deve ser conferida na versão resolvida pelo arquivo de lock antes de uma distribuição.

#### 16.3.1 Dependências de runtime

| Pacote | Faixa/versão | Licença identificada |
|---|---|---|
| `@mdi/font` | `^7.4.47` | Apache-2.0 / MIT (ícones e fonte) |
| `@nuxt/fonts` | `^0.11.4` | MIT |
| `@pinia/nuxt` | `^0.7.0` | MIT |
| `@popperjs/core` | `^2.11.8` | MIT |
| `@schedule-x/theme-default` | `^2.4.1` | Verificar termos do free tier |
| `@schedule-x/vue` | `^2.3.1` | Verificar termos do free tier |
| `@vite-pwa/nuxt` | `^1.1.1` | MIT |
| `eslint-config-prettier` | `^10.1.5` | MIT |
| `eslint-plugin-prettier` | `^5.4.1` | MIT |
| `google-auth-library` | `^9.15.1` | Apache-2.0 |
| `moment` | `^2.30.1` | MIT |
| `pinia` | `2.2` | MIT |
| `prettier` | `^3.5.3` | MIT |
| `v-calendar` | `^3.1.2` | MIT |
| `vue` | `latest` | MIT |
| `vue-toast-notification` | `^3.1.3` | MIT |
| `vue3-google-login` | `^2.0.33` | MIT |

#### 16.3.2 Dependências de desenvolvimento

| Pacote | Faixa/versão | Licença identificada |
|---|---|---|
| `@nuxt/eslint` | `^1.4.1` | MIT |
| `@nuxt/icon` | `^1.14.0` | MIT |
| `@nuxt/test-utils` | `^3.19.2` | MIT |
| `@nuxtjs/eslint-module` | `^4.1.0` | MIT |
| `@types/jest` | `^30.0.0` | MIT |
| `@vue/test-utils` | `^2.4.6` | MIT |
| `eslint` | `^9.28.0` | MIT |
| `happy-dom` | `^20.0.8` | MIT |
| `jest` | `^30.1.3` | MIT |
| `nuxt` | `^4.5.2` | MIT |
| `playwright-core` | `^1.56.1` | Apache-2.0 |
| `ts-jest` | `^29.4.4` | MIT |
| `typescript` | `^5.8.3` | Apache-2.0 |
| `vite-plugin-vuetify` | `^2.1.1` | MIT |
| `vitest` | `^3.2.4` | MIT |
| `vuetify` | `^3.7.0` | MIT |

### 16.4 Pontos de atenção e obrigações

- **Schedule-X:** confirmar os termos exatos de `@schedule-x/vue` e `@schedule-x/theme-default`. O levantamento indica que os conectores Vue/Angular estão no *free tier*, cujos termos podem diferir de uma licença MIT. Não assumir compatibilidade com MIT sem essa confirmação.
- **`psycopg2-binary`:** o levantamento identifica LGPL. Registrar essa licença e confirmar o texto aplicável à versão efetivamente utilizada.
- **`pywebpush`:** utiliza MPL-2.0, uma licença *copyleft* com obrigações específicas para arquivos cobertos por ela.
- **`cryptography`:** o levantamento registra dupla licença Apache-2.0 ou BSD-3-Clause; verificar os avisos distribuídos com a versão usada.
- **`pillow`:** o levantamento identifica MIT-CMU/HPND, descrita como permissiva.
- **Atribuição:** licenças como MIT, BSD e Apache-2.0 podem exigir a preservação de avisos de copyright e textos de licença na redistribuição. A Apache-2.0 também prevê requisitos relacionados a alterações e avisos.

### 16.5 Arquivos e atualização do inventário

A Wiki é um resumo informativo. Recomenda-se manter, em cada repositório, o arquivo `LICENSE` correspondente à licença escolhida para o próprio projeto e gerar um arquivo `THIRD-PARTY-NOTICES` com os avisos e textos exigidos pelas licenças das dependências. Esses arquivos ainda precisam ser criados/confirmados pela equipe; sua existência não é afirmada por esta documentação.

Para atualizar o inventário do frontend e incluir dependências transitivas, o levantamento sugere:

```bash
npm install
npx license-checker --summary
npx license-checker --csv --out licenses-web.csv
npx license-checker --json > licenses-web.json
```

O relatório deve ser atualizado quando as dependências mudarem e validado contra os metadados e textos oficiais das versões efetivamente instaladas.

---

## 17. Glossário e Próximos Passos

### 17.1 Glossário

| Termo | Significado |
|---|---|
| **Agendinha** | Sistema de agenda de consultas/exames (UnifespCodeLab). |
| **Usuário (`Usuario`)** | Conta do paciente/responsável; papel `USER` ou `ADMIN`. |
| **Responsável (`Responsavel`)** | Pessoa associada ao usuário (nome + telefone). |
| **Agendamento** | Consulta/exame marcado. |
| **Notificação** | Lembrete de um agendamento, com estado `lida`. |
| **PushSubscription** | Inscrição Web Push do navegador. |
| **JWT** | Token assinado em HS256 (claims `idUsuario`, `role`, ...). |
| **BCrypt** | Hash de senhas no model `Usuario`. |
| **VAPID** | Par de chaves que autentica o servidor no serviço de push. |
| **DRF** | Django REST Framework. |
| **PWA** | Progressive Web App (frontend instalável, service worker). |

### 17.2 Próximos passos sugeridos

- **Documentação:** procedimento oficial de deploy (produção, build Docker corrigido, HTTPS, CORS, CI/CD); exemplos completos de request/response exportados do schema OpenAPI; checklist de release.
- **Código:** corrigir o campo `usuario` nas notificações; atualizar os testes para `Responsavel`; alinhar a base URL do front; sanear segredos; padronizar códigos HTTP e remover código duplicado/morto; corrigir nomes no Docker e confirmar o `send_reminders`.

### 17.3 Regra de manutenção

Sempre que uma alteração de código modificar uma **rota, entidade, variável de ambiente, regra de negócio ou fluxo relevante**, atualize a seção correspondente desta Wiki no mesmo Pull Request.
