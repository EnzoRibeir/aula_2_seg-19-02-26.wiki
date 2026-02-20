Protegendo Informações Sensíveis no Node.js com Variáveis de Ambiente e Docker
Introdução
Neste projeto, vamos configurar um ambiente seguro para uma aplicação Node.js, garantindo que informações sensíveis, como credenciais de banco de dados e chaves secretas, sejam protegidas utilizando variáveis de ambiente e Docker. A execução será feita no Codespace do GitHub.

Passo 1: Criar a Estrutura do Projeto
Crie uma pasta para o projeto e dentro dela, os seguintes arquivos:
meu-projeto/
│── app_inseguro.js
│── app_seguro.js
│── .env
│── docker-compose.yml
│── package.json

Passo 2: Criar o Arquivo docker-compose.yml
Este arquivo configura e inicia um banco de dados MySQL dentro de um contêiner Docker.
Crie o arquivo docker-compose.yml e adicione:
version: '3.8'
services:
  db:
    image: mysql:latest
    container_name: mysql_container
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: minhaSenha123
      MYSQL_DATABASE: meubanco
    ports:
      - "3306:3306"


Passo 3: Implementação Inicial (Forma Insegura)
Primeiro, vamos fazer de maneira incorreta, armazenando credenciais diretamente no código.
Crie o arquivo app_inseguro.js e adicione:
const express = require('express');
const mysql = require('mysql2');

const app = express();
const port = 3000;

// Configuração insegura - credenciais expostas no código
const connection = mysql.createConnection({
  host: 'localhost',
  user: 'root',
  password: 'minhaSenha123',
  database: 'meubanco'
});

connection.connect(err => {
  if (err) {
    console.error('Erro ao conectar ao banco de dados:', err);
  } else {
    console.log('Conectado ao banco de dados!');
  }
});

app.get('/', (req, res) => {
  res.send('Aplicação com credenciais inseguras no código.');
});

app.listen(port, () => {
  console.log(`Servidor rodando na porta ${port}`);
});
Problemas desta abordagem:
1.	As credenciais estão expostas no código, o que representa um risco caso o repositório seja público.
2.	Caso a senha precise ser alterada, será necessário modificar o código e redistribuir a aplicação.
Agora, vamos corrigir esse problema usando variáveis de ambiente.

Passo 4: Tornando o Código Seguro
Agora, substituímos as credenciais fixas por variáveis de ambiente.
Crie o arquivo .env:
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=minhaSenha123
DB_NAME=meubanco
Modifique app_seguro.js para utilizar essas variáveis:
require('dotenv').config();
const express = require('express');
const mysql = require('mysql2');

const app = express();
const port = 3000;

// Configuração segura usando variáveis de ambiente
const connection = mysql.createConnection({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME
});

connection.connect(err => {
  if (err) {
    console.error('Erro ao conectar ao banco de dados:', err);
  } else {
    console.log('Conectado ao banco de dados!');
  }
});

app.get('/', (req, res) => {
  res.send('Aplicação segura usando variáveis de ambiente!');
});

app.listen(port, () => {
  console.log(`Servidor rodando na porta ${port}`);
});

Passo 5: Criar o package.json e Instalar Dependências
Execute os seguintes comandos no terminal para inicializar o projeto e instalar as dependências:
npm init -y
npm install express mysql2 dotenv

Passo 6: Executar o Projeto no Codespace
1.	Subir o banco de dados no Docker:
docker-compose up -d
2.	Executar a versão insegura (apenas para demonstração do problema):
node app_inseguro.js
3.	Executar a versão segura:
node app_seguro.js
4.	Testar no navegador: Acesse http://localhost:3000 para ver a mensagem de sucesso.

Conclusão
Neste projeto, implementamos uma aplicação Node.js primeiro de forma insegura (com credenciais expostas no código) e depois corrigimos o problema utilizando variáveis de ambiente. Além disso, configuramos um banco de dados MySQL utilizando Docker, garantindo um ambiente isolado e seguro.
