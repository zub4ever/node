# API Node.js com Docker

API RESTful desenvolvida com Node.js e Express, containerizada com Docker.

## 🚀 Tecnologias

- Node.js 18
- Express
- Docker & Docker Compose
- CORS

## 📋 Pré-requisitos

- Docker
- Docker Compose

## 🔧 Instalação e Uso

### Usando Docker Compose (Recomendado)

```bash
# Construir e iniciar o container
docker-compose up -d

# Visualizar logs
docker-compose logs -f

# Parar o container
docker-compose down
```

### Usando Docker diretamente

```bash
# Construir a imagem
docker build -t nodejs-api .

# Executar o container
docker run -d -p 3000:3000 --name nodejs-api nodejs-api

# Visualizar logs
docker logs -f nodejs-api

# Parar o container
docker stop nodejs-api
docker rm nodejs-api
```

## 📡 Endpoints da API

- `GET /` - Informações da API
- `GET /api/health` - Status de saúde da aplicação
- `GET /api/users` - Listar usuários
- `POST /api/users` - Criar novo usuário

## 🧪 Testando a API

```bash
# Verificar se está rodando
curl http://localhost:3000

# Health check
curl http://localhost:3000/api/health

# Listar usuários
curl http://localhost:3000/api/users

# Criar usuário
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"João","email":"joao@example.com"}'
```

## 🐳 Comandos Docker Úteis

```bash
# Ver containers em execução
docker ps

# Ver logs do container
docker logs nodejs-api

# Acessar o shell do container
docker exec -it nodejs-api sh

# Verificar saúde do container
docker inspect --format='{{.State.Health.Status}}' nodejs-api

# Reconstruir a imagem
docker-compose up -d --build
```

## 📁 Estrutura do Projeto

```
.
├── server.js              # Servidor Express
├── package.json           # Dependências
├── Dockerfile            # Configuração Docker
├── docker-compose.yml    # Orquestração Docker
├── .dockerignore         # Arquivos ignorados no build
└── README.md             # Documentação
```

## 🔒 Segurança

- Usa imagem Alpine (mais leve e segura)
- Executa como usuário não-root
- Multi-stage build para reduzir tamanho da imagem
- Health check configurado

## 📝 Licença

ISC
