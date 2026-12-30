# API Dual Database — Node.js + Express

![CI](https://github.com/yagojardimm/node-express-dual-db-api/actions/workflows/ci.yml/badge.svg)

API REST em **Node.js + Express** integrando dois contextos de persistência (**PostgreSQL** para identidade/autenticação e **MongoDB** para catálogo de recursos), com autenticação **JWT**, controle de acesso por papéis (**RBAC**), hardening **OWASP**, documentação **Swagger/OpenAPI** e suíte de testes de integração (**Jest + Supertest**).

---

## Arquitetura

```mermaid
flowchart LR
    Client["Cliente HTTP"] --> Express["Node.js + Express\n(Helmet · CORS · Rate Limit · JWT/RBAC)"]
    Express -->|"Sequelize (Usuários & Auth)"| PG[("PostgreSQL 16")]
    Express -->|"Mongoose (Carros, Motos, Marcas)"| Mongo[("MongoDB")]
    Express --> Swagger["Swagger UI (/api-docs)"]
```

---

## Recursos

| Recurso | Banco | Endpoints |
| :--- | :--- | :--- |
| Carro | MongoDB | `/api/carros` |
| Moto | MongoDB | `/api/motos` |
| Marca de Roupa | MongoDB | `/api/marcas-roupa` |
| Usuário | PostgreSQL | `/api/users` |
| Autenticação | PostgreSQL | `/api/auth` |

---

## Pré-requisitos

- [Docker](https://www.docker.com/) e [Docker Compose](https://docs.docker.com/compose/) instalados

---

## Como Executar

### 1. Clonar o repositório
```bash
git clone https://github.com/yagojardimm/node-express-dual-db-api.git
cd node-express-dual-db-api
```

### 2. Configurar variáveis de ambiente
```bash
cp .env.example .env
```
Edite o arquivo `.env` conforme necessário. As configurações padrão funcionam para desenvolvimento local.

### 3. Subir os containers
```bash
docker compose up --build
```

### 4. Acessar a aplicação
- **API**: `http://localhost:3000`
- **Documentação Swagger**: `http://localhost:3000/api-docs`

---

## Usuário Admin Padrão

Ao iniciar pela primeira vez, um usuário admin é criado automaticamente:
- **Email**: `admin@email.com`
- **Senha**: `admin123`

---

## Endpoints da API

### Autenticação
| Método | Rota | Descrição | Autenticação |
| :--- | :--- | :--- | :--- |
| POST | `/api/auth/register` | Registrar usuário | Pública |
| POST | `/api/auth/login` | Login (retorna JWT) | Pública |

### Usuários (PostgreSQL)
| Método | Rota | Descrição | Autenticação |
| :--- | :--- | :--- | :--- |
| GET | `/api/users` | Listar todos | Admin |
| GET | `/api/users/:id` | Buscar por ID | JWT |
| PUT | `/api/users/:id` | Atualizar | JWT |
| DELETE | `/api/users/:id` | Remover | Admin |

### Carros, Motos e Marcas de Roupa (MongoDB)
| Método | Rotas | Descrição | Autenticação |
| :--- | :--- | :--- | :--- |
| GET | `/api/carros`, `/api/motos`, `/api/marcas-roupa` | Listar todos | JWT |
| GET | `/api/<recurso>/:id` | Buscar por ID | JWT |
| POST | `/api/<recurso>` | Criar registro | JWT |
| PUT | `/api/<recurso>/:id` | Atualizar registro | JWT |
| DELETE | `/api/<recurso>/:id` | Remover registro | JWT |

---

## Executar Testes

Os testes de integração (5 módulos: `auth`, `user`, `carro`, `moto`, `marcaRoupa`) podem ser executados em container isolado via Docker:

```bash
docker compose --profile test run --rm tests
```

Ou localmente (com PostgreSQL e MongoDB disponíveis):
```bash
npm ci
npm test
```

---

## Variáveis de Ambiente

| Variável | Descrição | Padrão |
| :--- | :--- | :--- |
| `PORT` | Porta da API | `3000` |
| `NODE_ENV` | Ambiente | `development` |
| `JWT_SECRET` | Chave secreta do JWT | — |
| `JWT_EXPIRES_IN` | Tempo de expiração do token | `24h` |
| `MONGODB_URI` | URI de conexão MongoDB | — |
| `POSTGRES_URI` | URI de conexão PostgreSQL | — |
| `MONGO_INITDB_ROOT_USERNAME` | Usuário root do MongoDB | `admin` |
| `MONGO_INITDB_ROOT_PASSWORD` | Senha root do MongoDB | — |
| `POSTGRES_USER` | Usuário PostgreSQL | `postgres` |
| `POSTGRES_PASSWORD` | Senha PostgreSQL | — |
| `POSTGRES_DB` | Nome do banco PostgreSQL | `api_dual_db` |

---

## Documentação Adicional

Consulte [DOCUMENTACAO.md](./DOCUMENTACAO.md) para detalhes sobre arquitetura MVC e controles de segurança OWASP implementados.

## Tecnologias

- Node.js + Express
- MongoDB + Mongoose
- PostgreSQL + Sequelize
- JWT (`jsonwebtoken`), `bcryptjs`, Helmet, CORS, Rate Limiting e sanitização NoSQL
- Swagger (`swagger-jsdoc` + `swagger-ui-express`)
- Jest + Supertest
- Docker Compose & GitHub Actions
