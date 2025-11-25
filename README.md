# PostgreSQL Docker Compose

Configuração Docker Compose para executar um servidor PostgreSQL 10.17 em contêiner.

## 📋 Visão Geral

Este projeto fornece um ambiente PostgreSQL pré-configurado usando Docker Compose, facilitando o desenvolvimento e testes sem necessidade de instalação local do banco de dados.

## 🛠️ Requisitos

- Docker
- Docker Compose

## 📦 Serviços

### Database (PostgreSQL)

- **Imagem**: `postgres:10.17`
- **Porta**: `5441` (host) → `5432` (container)
- **Volume**: `pg-data` (persistência de dados)

## 🔐 Configuração

| Variável | Valor | Descrição |
|----------|-------|-----------|
| `POSTGRES_USER` | `postgres` | Usuário padrão do PostgreSQL |
| `POSTGRES_PASSWORD` | `postgres` | Senha do usuário |
| `POSTGRES_DB` | `bia` | Nome do banco de dados padrão |

## 🚀 Como Usar

### Iniciar o Serviço

```bash
docker-compose up -d
```

### Parar o Serviço

```bash
docker-compose down
```

### Verificar Status

```bash
docker-compose ps
```

## 🔗 Conexão

Conecte-se ao PostgreSQL usando os seguintes dados:

- **Host**: `localhost`
- **Porta**: `5441`
- **Usuário**: `postgres`
- **Senha**: `postgres`
- **Database**: `bia`

### Exemplo de Conexão via CLI

```bash
psql -h localhost -p 5441 -U postgres -d bia
```

### Exemplo de Connection String (Node.js/Python)

```
postgresql://postgres:postgres@localhost:5441/bia
```

## 💾 Persistência de Dados

Os dados são armazenados em um volume Docker chamado `pg-data`, garantindo que os dados persistam mesmo após parar e reiniciar os contêineres.

### Limpar Dados

Para remover todos os dados (volume será deletado):

```bash
docker-compose down -v
```

## 📝 Notas

- A senha padrão é `postgres` - **altere em produção**
- O PostgreSQL versão 10.17 é uma versão estável mas legada
- A porta padrão 5432 foi mapeada para 5441 no host

## 🔄 Atualizações Futuras

Para atualizar a imagem PostgreSQL:

1. Altere a versão em `docker-compose.yml`
2. Execute `docker-compose pull`
3. Restart os serviços: `docker-compose up -d`

## 📞 Suporte

Para mais informações sobre PostgreSQL, visite: https://www.postgresql.org/
