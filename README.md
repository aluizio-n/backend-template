# 🚀 FastAPI Backend PRO Template

![Python](https://img.shields.io/badge/Python-3.12-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Production%20Ready-green)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED)

Backend moderno, escalável e pronto para produção com **FastAPI**, incluindo autenticação completa, Docker, PostgreSQL e Alembic.

---

## 📌 Sobre o Projeto

Este template foi criado para acelerar o desenvolvimento de APIs robustas com:

- 🔐 Auth completo (Login, Register, Refresh Token, Reset Password)
- 🗄 PostgreSQL
- 🔄 Alembic migrations
- 🐳 Docker + Docker Compose
- 🧪 Testes automatizados
- ⚡ Arquitetura escalável
- ☁️ Pronto para deploy na AWS, GCP ou VPS

Ideal para:
- SaaS
- Apps mobile
- Startups
- APIs REST
- Microserviços

---

## 🛠️ Tecnologias

- Python 3.12
- FastAPI
- PostgreSQL
- SQLAlchemy 2.0
- Alembic
- JWT + Refresh Token
- Redis (cache e blacklist)
- Docker
- Pytest

---

## 📂 Estrutura do Projeto

```bash
backend/
│
├── app/
│   ├── api/
│   │   └── v1/
│   │       ├── auth/
│   │       ├── users/
│   │       └── router.py
│   │
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   └── dependencies.py
│   │
│   ├── database/
│   │   ├── base.py
│   │   ├── session.py
│   │   └── migrations/
│   │
│   ├── models/
│   ├── schemas/
│   ├── services/
│   ├── repositories/
│   │
│   └── main.py
│
├── tests/
├── alembic.ini
├── docker-compose.yml
├── Dockerfile
├── .env.example
├── pyproject.toml
└── README.md
```

---

## ⚙️ Setup rápido (Docker)

### 1️⃣ Clone o projeto

```bash
git clone https://github.com/aluizio-n/backend-template.git
cd backend-template
```

### 2️⃣ Configure o ambiente

```bash
cp .env.example .env
```

Edite o `.env`:

```env
DATABASE_URL=postgresql://postgres:postgres@db:5432/app
SECRET_KEY=supersecret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
REFRESH_TOKEN_EXPIRE_DAYS=7
```

---

### 3️⃣ Suba o projeto

```bash
docker compose up --build
```

API disponível:

```
http://localhost:8000
```

---

## 📚 Documentação

- Swagger → http://localhost:8000/docs  
- Redoc → http://localhost:8000/redoc  

---

## 🔐 Sistema de Autenticação

Este template irá incluir:

### ✔ Login  
### ✔ Registro  
### ✔ Refresh Token  
### ✔ Logout  
### ✔ Reset de senha  
### ✔ Blacklist de tokens  
### ✔ Hash com bcrypt  
### ✔ Proteção de rotas  
### ✔ Roles e permissões  

Exemplo:

```
Authorization: Bearer access_token
```

---

## 🔄 Migrations com Alembic

Criar nova migration:

```bash
docker compose exec backend alembic revision --autogenerate -m "init"
```

Aplicar:

```bash
docker compose exec backend alembic upgrade head
```

---

## 🧪 Testes

```bash
docker compose exec backend pytest
```

---

## 📈 Roadmap

- [ ] Multi-tenant
- [ ] OAuth (Google, Apple)
- [ ] Filas (RabbitMQ, Kafka)
- [ ] Rate limiting
- [ ] Monitoramento
- [ ] Observabilidade
- [ ] CI/CD GitHub Actions
- [ ] Deploy automático

---

## ☁️ Deploy em Produção

Recomendado:

- AWS EC2 ou ECS
- DigitalOcean
- Railway
- Render
- Kubernetes

Inclui suporte para:

- Variáveis de ambiente
- Escalabilidade horizontal
- Cache com Redis
- Banco externo

---

## 🧱 Arquitetura

- Clean Architecture
- Domain Driven Design
- Repository Pattern
- Service Layer
- Dependency Injection
- API versioning
- Modularização

---

## 📄 Licença

MIT License.