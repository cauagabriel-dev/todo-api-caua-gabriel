# API de Tarefas

**Aluno(a):** Cauã Gabriel Oliveira da Silva

API de gestão de tarefas feita com Node.js, Express e MySQL, no padrão MVC.

## Como rodar

1. `npm install`
2. Copie o arquivo `.env.example` para `.env` e coloque a senha do seu MySQL.
3. No MySQL Workbench, abra e rode o arquivo `src/database/todo.sql` (raio ⚡).
4. `npm run dev` → o terminal mostra `Conectado ao MySQL!`.
5. Para conferir a API, em outro terminal: `npm run conferir`.

## Endpoints

_(Sprint 2: uma linha para cada rota da API)_

| Método | Rota | O que faz | Status de sucesso |
|---|---|---|:---:|
| GET | /tarefas | Lista todas as tarefas | 200 |
| GET | /tarefas/:id | Busca uma tarefa | 200 |
| POST | /tarefas/ | Cadastra uma tarefa | 201 |
| PUT | /tarefas/:id | Substitui uma tarefa | 200 |
| PATCH | /tarefas/:id | Altera uma tarefa | 200 |
| DELETE | /tarefas/:id | Apaga uma tarefa | 204 |
| GET | /tarefas?status=fazendo | Filtra por status | 200 |
| GET | /tarefas?prioridade=alta | Filtra por prioridade | 200 |
| GET | /categorias | Lista todas as categorias | 200 |
| GET | /categorias/:id | Busca uma categoria | 200 |
| POST | /categorias | Cadastra uma categoria | 201 |
| DELETE | /categorias/:id | Apaga uma categoria vazia | 204 |
| PUT | /categorias/:id | Substitui o nome da categoria | 200 |
| PATCH | /categorias/:id | Altera o nome da categoria | 200 |

## Diagrama de classes

![Diagrama de classes](docs/diagrama-classes.png)

---

# Acompanhamento do projeto

**Quadro usado:** _GitHub Projects_

## Sprint 1 — Tarefas

**Quadro no início:**

![Quadro no início do Sprint 1](docs/sprint1-inicio.png)

**Quadro no fim:**

![Quadro no fim do Sprint 1](docs/sprint1-fim.png)

**Placar do `npm run conferir`:** Sprint 1: 14 de 14 · Bônus: 2 de 5

## Sprint 2 — Categorias e relacionamento

**Quadro no início:**

![Quadro no início do Sprint 2](docs/sprint2-inicio.png)

**Quadro no fim:**

![Quadro no fim do Sprint 2](docs/sprint2-fim.png)

**Placar do `npm run conferir`:** Sprint 1: 14 de 14 · Sprint 2: 8 de 8 · Bônus: 5 de 5

## Reflexão final

- **O que aprendi:** Aprendi a estruturar uma API do zero utilizando Node.js, Express e MySQL seguindo o padrão MVC. Também entendi na prática como organizar as responsabilidades entre rotas, controladores e modelos, além de trabalhar com relacionamentos entre tabelas no banco de dados (tarefas e categorias) e aplicar boas práticas nos retornos de status HTTP.

- **O que foi mais difícil:** A parte mais desafiadora para mim foi lidar com o relacionamento entre tarefas e categorias na Sprint 2, para que as validações funcionassem corretamente, além de passar todas as mesmas nos testes do script de conferência.

- **O que eu faria diferente:** Começaria planejando a estrutura do banco de dados e os relacionamentos já no início do projeto para evitar ter que recalcular controladores da Sprint 1 na Sprint 2.
