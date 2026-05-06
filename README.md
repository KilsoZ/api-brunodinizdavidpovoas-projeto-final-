# MiniShop API

API REST de uma loja de eletrónica, desenvolvida em .NET 8 com ASP.NET Core.

## Pré-requisitos

- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [Docker Desktop](https://www.docker.com/products/docker-desktop)

## Execução

### 1. Clonar o repositório

```bash
git clone <url-do-repo>
cd MiniShop
```

### 2. Corrigir limite de paths do Git (Windows)

```bash
git config --global core.longpaths true
```

### 3. Levantar os serviços com Docker

```bash
docker-compose up -d
```

Isto inicia:
- **PostgreSQL** → porta `5432`
- **Redis** → porta `6379`
- **Mountebank** → portas `2525`, `3000`, `3001`

### 4. Aplicar as migrações

```bash
dotnet ef database update
```

### 5. Iniciar a API

```bash
dotnet run
```

A API fica disponível em `http://localhost:5095`.  
Documentação Swagger: `http://localhost:5095/swagger`

### 6. Frontend (opcional)

Abrir `frontend/index.html` com Live Server (VS Code) na porta `5500`.

---

## Endpoints principais

| Método | Rota | Auth |
|--------|------|------|
| POST | `/api/Auth/register` | ❌ |
| POST | `/api/Auth/login` | ❌ |
| GET/POST/PUT/DELETE | `/api/Products` | ✅ JWT |
| GET/POST/PUT/DELETE | `/api/Users` | ✅ JWT |
| GET | `/api/External/inventory/{sku}` | ✅ JWT |
| POST | `/api/External/payments` | ✅ JWT |

> Para usar endpoints protegidos, fazer login e colar o token no botão **Authorize** do Swagger.

---

## Tecnologias

`.NET 8` · `PostgreSQL` · `Redis` · `Polly` · `JWT` · `Mountebank` · `xUnit` · `Docker`

---

*Projeto final UC00605 — Bruno Diniz & David Póvoas*
