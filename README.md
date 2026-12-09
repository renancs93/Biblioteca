# Biblioteca

Aplicação web de biblioteca/livraria para cadastro e consulta de livros e autores, com API em ASP.NET Core e frontend em Vue.js.

## Funcionalidades

- Cadastro, consulta, atualização e exclusão de autores
- Cadastro, consulta e atualização de livros
- Compra de livro pela API (`POST /api/livro/comprar`)

## Stack

- **Backend:** ASP.NET Core 3.1 (C#), NHibernate/FluentNHibernate e Npgsql
- **Frontend:** Vue.js 2 com Vue Router (pasta `Biblioteca/clientapp`)
- **Banco de dados:** PostgreSQL via Docker Compose, com pgAdmin (pasta `DockerPostgreSql`)

## Pré-requisitos

- Docker e Docker Compose
- Visual Studio, para abrir a solução `Biblioteca.sln` e executar a API
- Node.js e npm, para as dependências do frontend

## Como rodar

### 1. Banco de dados

Na pasta `DockerPostgreSql`, suba os containers do PostgreSQL e do pgAdmin:

```bash
docker-compose up -d
```

Com os containers rodando, acesse http://localhost:5050 para abrir o pgAdmin e configurar um novo servidor e o banco de dados da aplicação, chamado `livraria`.

Credenciais de acesso ao pgAdmin:

```
Usuário: admin@email.com
Senha: admin
```

Realizar Login

![Screenshot](https://github.com/renancs93/Biblioteca/blob/master/DockerPostgreSql/imagens/Captura_login.PNG)

Criar um Server

![Screenshot](https://github.com/renancs93/Biblioteca/blob/master/DockerPostgreSql/imagens/Captura00.PNG)

![Screenshot](https://github.com/renancs93/Biblioteca/blob/master/DockerPostgreSql/imagens/Captura01.PNG)
![Screenshot](https://github.com/renancs93/Biblioteca/blob/master/DockerPostgreSql/imagens/Captura02.PNG)

Criar um banco de dados chamado: livraria

![Screenshot](https://github.com/renancs93/Biblioteca/blob/master/DockerPostgreSql/imagens/Captura03.PNG)

![Screenshot](https://github.com/renancs93/Biblioteca/blob/master/DockerPostgreSql/imagens/Captura04.PNG)

### 2. Dependências do frontend

Na pasta `Biblioteca/clientapp`, instale as dependências:

```bash
npm install
```

### 3. API e aplicação web

Abra a solução `Biblioteca.sln` no Visual Studio e execute a aplicação. A API roda no IIS na porta 50598, junto com a aplicação web em http://localhost:50598/.

Se a aplicação web não subir junto com a API, com a API rodando execute na pasta `Biblioteca/clientapp`:

```bash
npm run serve
```

O terminal informa o endereço da aplicação web, geralmente http://localhost:8080/ ou http://localhost:8081/.

## Estrutura

- `Biblioteca.sln` — solução da aplicação
- `Biblioteca/Controllers` — controllers da API (`AutorController`, `LivroController`)
- `Biblioteca/Models` — modelos e mapeamentos (`Autor`, `Livro`)
- `Biblioteca/clientapp` — frontend Vue.js
- `DockerPostgreSql` — PostgreSQL e pgAdmin via Docker Compose
- `Biblioteca.postman_collection.json` — coleção Postman com os endpoints da API

## Endpoints

Os endpoints estão na coleção `Biblioteca.postman_collection.json`, na raiz do repositório. Principais rotas (base `http://localhost:50598`):

| Método | Rota | Descrição |
|---|---|---|
| POST | `/api/autor` | Criar autor |
| GET | `/api/autor` | Listar autores |
| GET | `/api/autor/{id}` | Buscar autor por id |
| PUT | `/api/autor/{id}` | Atualizar autor |
| DELETE | `/api/autor/{id}` | Excluir autor |
| POST | `/api/livro` | Criar livro |
| POST | `/api/livro/comprar` | Comprar livro |
| GET | `/api/livro` | Listar livros |
| PUT | `/api/livro/{id}` | Atualizar livro |
