# 🔧 Backend — Bolha Digital

Este é o backend da aplicação **Bolha Digital**, uma rede social que promove boas ações e interações saudáveis.  
A API é construída com **Node.js**, **Express** e **MongoDB**, com autenticação segura usando **JWT** e senhas criptografadas com **bcrypt**.

---

## 🚀 Tecnologias utilizadas

| Biblioteca       | Função                                                                 |
|------------------|------------------------------------------------------------------------|
| `express`        | Framework web minimalista para criar rotas e gerenciar requisições     |
| `mongoose`       | Modelagem de dados para MongoDB, com schemas e validações              |
| `bcrypt`         | Criptografia de senhas (hash seguro)                                   |
| `jsonwebtoken`   | Autenticação via tokens JWT                                             |
| `dotenv`         | Carregamento de variáveis de ambiente a partir de um arquivo `.env`    |
| `nodemon`        | Reinício automático do servidor durante o desenvolvimento              |

---

## ▶️ Como iniciar o projeto

Para rodar o backend localmente:

```bash
npm install
nodemon server.js ou node server.js
