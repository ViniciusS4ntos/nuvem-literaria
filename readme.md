# Operação Nuvem Literária — LendoMais

Deploy conteinerizado da plataforma de votação e catálogo de livros **LendoMais** (Frontend em React + Backend em Node.js com PostgreSQL) utilizando **Docker**, **Docker Hub** e **Render**.

## Links do Projeto

* **Frontend no Render:** `https://lendomais-web-v4x9k2.onrender.com`
* **Backend (API) no Render:** `https://lendomais-api-m8p3q7.onrender.com`

## Estrutura do Repositório

* `Desafio/backend/` — API Node.js (Service Pattern), configuração de base de dados PostgreSQL e `Dockerfile` (porta `3001`).
* `Desafio/frontend/` — Aplicação React (Vite), configuração Nginx para rotas SPA e `Dockerfile`.

## Maior Desafio Técnico

Durante o deploy da **Operação Nuvem Literária**, o principal desafio técnico foi garantir a integração correta entre o Frontend em React e o Backend em Node.js na nuvem sem depender de `localhost`, alinhando a passagem da variável `VITE_API_URL` no build do frontend com a comunicação HTTPS pública no Render. Além disso, foi necessário configurar adequadamente a porta do backend (`3001` / `process.env.PORT`), as variáveis de ambiente do banco de dados PostgreSQL, as políticas de CORS e o redirecionamento de rotas da SPA no servidor web para evitar erros `404` ao recarregar páginas em produção.