# frontend-academia

Interface web desenvolvida em **HTML5**, **Tailwind CSS** e **JavaScript (Vanilla)** para o **Sistema de Academia** (Desafio 5 — *Programação de Computadores III / Desenvolvimento Web*, avaliações **EA2** e **EA3**, IFB — Campus Taguatinga)[cite: 1, 2].

## Visão Geral

A aplicação consome a API REST do projeto (`backend-academia`) via `fetch` e permite configurar dinamicamente o endpoint da API diretamente pela barra superior (com persistência em `localStorage`), facilitando a alternância entre ambiente local e produção na **Vercel**[cite: 1, 3, 5].

## Funcionalidades

* **Gestão de Alunos:** cadastro, listagem, edição e exclusão de alunos (`nome`, `idade`, `objetivo`, `plano`)[cite: 2, 5].
* **Gestão de Professores:** cadastro, listagem, edição e exclusão de professores (`nome`, `especialidade`, `registroProfissional`)[cite: 2].
* **Prescrição de Treinos:** cadastro, listagem, edição e exclusão de fichas de treino vinculando `alunoId` e `professorId`, além de `frequencia` semanal e `exercicios`[cite: 2].
* **Relatório Gerencial:** exibição consolidada de **Treinos por Professor**, consumindo o endpoint `/api/relatorios/treinos-por-professor`[cite: 2, 5].
* **Indicador de Conexão:** monitoramento visual de status da API (conectado/desconectado) e notificações de feedback nas operações CRUD[cite: 5].

## Como Executar Localmente

1. Certifique-se de que o back-end esteja em execução (localmente em `http://localhost:3000/api` ou publicado na Vercel)[cite: 4, 5].
2. Abra o arquivo `index.html` no navegador (ou utilize a extensão **Live Server** no VS Code)[cite: 5].
3. Caso necessário, informe a URL base da API (terminando em `/api`) no campo superior da interface e clique em **Conectar**[cite: 5].

## Deploy na Vercel

1. Envie o repositório `frontend-academia` (contendo `index.html`) para o GitHub[cite: 1, 5].
2. Importe o projeto na **Vercel** mantendo o preset estático padrão (`Other`)[cite: 1].
3. Garanta que a variável `API_URL` no `index.html` aponte para a URL pública da API (ex.: `https://backend-academia-tau.vercel.app/api`)[cite: 4].

## Autor

* **Marconny Marques** — Ciência da Computação, IFB Campus Taguatinga[cite: 1, 3].

## Licença

Este projeto está sob a licença **MIT**.
