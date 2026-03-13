# 📝 Docker Cheat Sheet
## Comandos Básicos
```bash
# Listar containers (em execução)
docker ps
# Listar todos os containers
docker ps -a
# Listar imagens
docker images
# Criar e iniciar container
docker run <imagem>
# Criar e iniciar container com nome
docker run --name <nome> <imagem>
# Iniciar container parado
docker start <container>
# Parar container
docker stop <container>
# Remover container
docker rm <container>
# Remover imagem
docker rmi <imagem>
# Executar comando em container em execução
docker exec -it <container> <comando>
# Acessar terminal do container
docker exec -it <container> /bin/bash
# Ver logs do container
docker logs <container>
# Ver status do container
docker inspect <container>
```
## Opções Úteis
```bash
# Container em modo destacado (detached)
docker run -d <imagem>
# Mapear porta (host:container)
docker run -p 8080:80 <imagem>
# Variáveis de ambiente
docker run -e VAR=value <imagem>
# Volume
docker run -v /host/path:/container/path <imagem>
# Rede customizada
docker run --network <rede> <imagem>
# Reiniciar automaticamente
docker run --restart always <imagem>
# Limpar recursos
docker system prune -a
```
## Construir Imagens
```bash
# Build de Dockerfile
docker build -t <nome>:<tag> .
# Build com contexto
docker build -t <nome>:<tag> -f Dockerfile.dev .
# Taggear imagem
docker tag <imagem> <repo>/<imagem>:<tag>
# Push para registry
docker push <repo>/<imagem>:<tag>
# Pull de registry
docker pull <imagem>:<tag>
```
## Redes
```bash
# Listar redes
docker network ls
# Criar rede
docker network create <nome>
# Conectar container a rede
docker network connect <rede> <container>
```
---
# Docker Compose Cheat Sheet
## Comandos
```bash
# Iniciar serviços
docker compose up
# Iniciar em modo destacado
docker compose up -d
# Parar serviços
docker compose down
# Rebuild e iniciar
docker compose up --build
# Ver logs
docker compose logs
# Ver logs de serviço específico
docker compose logs -f <servico>
# Listar serviços
docker compose ps
# Executar comando em serviço
docker compose exec <servico> <comando>
# Escalar serviço
docker compose up -d --scale <servico>=3
# Parar serviços
docker compose stop
# Iniciar serviços parados
docker compose start
```
## Exemplo docker-compose.yml
```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    volumes:
      - ./data:/app/data
    depends_on:
      - db
    restart: unless-stopped
  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=mydb
    volumes:
      - db_data:/var/lib/postgresql/data
    restart: unless-stopped
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
volumes:
  db_data:
  redis_data:
networks:
  default:
    name: my_network
```
## Referências
```yaml
# Build
build: .
build:
  context: .
  dockerfile: Dockerfile.prod
# Ports
ports:
  - "3000:3000"
  - "8080:80/udp"
# Environment
environment:
  - NODE_ENV=production
  - DB_HOST=db
environment:
  NODE_ENV: production
# Volumes
volumes:
  - ./local:/container/path
  - volume_name:/container/path
  - /container/path (read-only)
# Depends on
depends_on:
  - db
  - redis
# Healthcheck
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:3000"]
  interval: 30s
  timeout: 10s
  retries: 3
# Restart policy
restart: "no" | always | on-failure | unless-stopped
# Networks
networks:
  - frontend
  - backend
```
## Variáveis de Ambiente em .env
```bash
# .env file
DB_PASSWORD=secret
API_KEY=key123
```
```yaml
# docker-compose.yml
services:
  app:
    environment:
      - DB_PASSWORD=${DB_PASSWORD}
```
---
## Dicas
```bash
# Acessar shell em container
docker run -it <imagem> /bin/sh
# Copiar arquivos entre host e container
docker cp container:/path/file.txt ./
docker cp file.txt container:/path/
# Monitorar recursos
docker stats
# Ver utilização de disco
docker system df
```