# Sistema de Login — FastAPI + PostgreSQL

Este projeto é uma API de autenticação de usuários feita em Python, usando **FastAPI** para o backend e **PostgreSQL** como banco de dados. Ele permite que usuários se cadastrem, façam login e acessem rotas protegidas usando um token de autenticação (JWT).

## O que o código faz

- **Cadastro de usuário**: recebe e-mail e senha, criptografa a senha com bcrypt e salva o usuário no banco de dados.
- **Login**: verifica se o e-mail e a senha estão corretos e, se sim, gera um token JWT que o usuário usará para se autenticar nas próximas requisições.
- **Autenticação**: rotas protegidas verificam se o token enviado é válido antes de liberar o acesso aos dados.
- **Banco de dados**: usa SQLAlchemy para se conectar ao PostgreSQL e gerenciar a tabela de usuários.

Ou seja, é a base de um sistema de login: ninguém consegue acessar a área protegida sem antes se cadastrar e logar corretamente.

## Como rodar o projeto

1. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

2. Crie um arquivo `.env` na raiz do projeto com as configurações do banco:
   ```env
   DATABASE_URL=postgresql://usuario:senha@localhost:5432/nome_do_banco
   SECRET_KEY=sua_chave_secreta
   ```

3. Crie o banco de dados no PostgreSQL (se ainda não existir):
   ```sql
   CREATE DATABASE nome_do_banco;
   ```

4. Inicie o servidor:
   ```bash
   uvicorn app.main:app --reload
   ```

5. Acesse a documentação da API no navegador:
   ```
   http://localhost:8000/docs
   ```

## Testando

- Cadastre um usuário na rota `/register`
- Faça login na rota `/login` para receber o token
- Use o token recebido para acessar rotas protegidas (ex: `/me`)# Sistema de Login — FastAPI + PostgreSQL

Este projeto é uma API de autenticação de usuários feita em Python, usando **FastAPI** para o backend e **PostgreSQL** como banco de dados. Ele permite que usuários se cadastrem, façam login e acessem rotas protegidas usando um token de autenticação (JWT).

## O que o código faz

- **Cadastro de usuário**: recebe e-mail e senha, criptografa a senha com bcrypt e salva o usuário no banco de dados.
- **Login**: verifica se o e-mail e a senha estão corretos e, se sim, gera um token JWT que o usuário usará para se autenticar nas próximas requisições.
- **Autenticação**: rotas protegidas verificam se o token enviado é válido antes de liberar o acesso aos dados.
- **Banco de dados**: usa SQLAlchemy para se conectar ao PostgreSQL e gerenciar a tabela de usuários.

Ou seja, é a base de um sistema de login: ninguém consegue acessar a área protegida sem antes se cadastrar e logar corretamente.

## Como rodar o projeto

1. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

2. Crie um arquivo `.env` na raiz do projeto com as configurações do banco:
   ```env
   DATABASE_URL=postgresql://usuario:senha@localhost:5432/nome_do_banco
   SECRET_KEY=sua_chave_secreta
   ```

3. Crie o banco de dados no PostgreSQL (se ainda não existir):
   ```sql
   CREATE DATABASE nome_do_banco;
   ```

4. Inicie o servidor:
   ```bash
   uvicorn app.main:app --reload
   ```

5. Acesse a documentação da API no navegador:
   ```
   http://localhost:8000/docs
   ```

## Testando

- Cadastre um usuário na rota `/register`
- Faça login na rota `/login` para receber o token
- Use o token recebido para acessar rotas protegidas (ex: `/me`)
