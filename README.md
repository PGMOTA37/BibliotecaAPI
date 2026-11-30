# Sistema de Biblioteca (API)

API REST em NestJS para gerenciar o acervo, os leitores e os empréstimos de uma biblioteca.

## Módulos do sistema

| Módulo | Responsabilidade |
|---|---|
| `LivroModule` | Acervo de livros |
| `LeitorModule` | Cadastro de leitores |
| `EmprestimoModule` | Empréstimos e devoluções |

## Entidades do sistema

### Livro
* id
* titulo (string)
* autor (string)
* isbn (string)
* disponivel (boolean, default true)

### Leitor
* id
* nome (string)
* email (string, único)
* cpf (string, 11 dígitos, único)
* ativo (boolean, default true)

### Emprestimo
* id
* livro_id
* leitor_id
* data_emprestimo
* data_devolucao
* status (ATIVO ou DEVOLVIDO)

## Rotas

### Módulo Livro
| Método | Rota | Função |
|---|---|---|
| POST | /livros | Cadastra livro |
| GET | /livros | Lista os livros |
| GET | /livros/:id | Busca um livro |
| PUT | /livros/:id | Atualiza título, autor ou ISBN |
| DELETE | /livros/:id | Remove um livro |

### Módulo Leitor
| Método | Rota | Função |
|---|---|---|
| POST | /leitores | Cadastra leitor |
| GET | /leitores | Lista os leitores |
| GET | /leitores/:id | Busca um leitor |
| PUT | /leitores/:id | Atualiza nome, e-mail ou CPF |
| DELETE | /leitores/:id | Inativa o leitor (não apaga o registro) |

### Módulo Empréstimo
| Método | Rota | Função |
|---|---|---|
| POST | /emprestimos | Cria empréstimo |
| GET | /emprestimos | Lista os empréstimos |
| GET | /emprestimos/:id | Busca um empréstimo |
| PUT | /emprestimos/:id/devolucao | Registra a devolução do livro |

## Regras de negócio

1. Não emprestar um livro indisponível - retornar HTTP 409
2. Ao criar um empréstimo: livro.disponivel = false
3. Ao devolver um livro: livro.disponivel = true, data_devolucao = now(), status = DEVOLVIDO
4. Não devolver empréstimo já devolvido - retornar HTTP 409
5. Ao criar um empréstimo, o livro e o leitor devem existir - caso contrário, retornar HTTP 404
6. Não remover livro que possua empréstimos (o histórico depende dele) - retornar HTTP 409
7. Não inativar leitor que tenha empréstimo ATIVO - retornar HTTP 409
8. Buscar livro, leitor ou empréstimo inexistente - retornar HTTP 404
9. Não cadastrar nem atualizar leitor com e-mail ou CPF já existente - retornar HTTP 409
10. Leitor inativo não pode pegar livro emprestado - retornar HTTP 409

## Stack

- NestJS
- TypeORM + PostgreSQL
- Docker Compose (container próprio para o PostgreSQL)

## Seed

Preenche o banco com dados de exemplo (6 livros, 4 leitores e 4 empréstimos).
**Atenção:** apaga todos os dados das tabelas antes de inserir.

```bash
docker compose exec api npm run seed
```

## Esqueleto do Sistema

```text
src/
├── main.ts
├── app.module.ts
├── seed.ts
├── config/
│   └── typeorm.config.ts
├── livro/
│   ├── livro.module.ts
│   ├── livro.controller.ts
│   ├── livro.service.ts
│   ├── livro.entity.ts
│   ├── dto/
│   │   ├── criar-livro.dto.ts
│   │   └── atualizar-livro.dto.ts
│   └── repository/
│       ├── livro.repository.ts
│       └── livro.repository.typeorm.ts
├── leitor/
│   ├── leitor.module.ts
│   ├── leitor.controller.ts
│   ├── leitor.service.ts
│   ├── leitor.entity.ts
│   ├── dto/
│   │   ├── criar-leitor.dto.ts
│   │   └── atualizar-leitor.dto.ts
│   └── repository/
│       ├── leitor.repository.ts
│       └── leitor.repository.typeorm.ts
└── emprestimo/
    ├── emprestimo.module.ts
    ├── emprestimo.controller.ts
    ├── emprestimo.service.ts
    ├── emprestimo.entity.ts
    ├── dto/
    │   └── criar-emprestimo.dto.ts
    └── repository/
        ├── emprestimo.repository.ts
        └── emprestimo.repository.typeorm.ts
```

# Comportamento do Sistema

## Preparação do ambiente

Criar e edite um arquivo `.env`, e troque `DATABASE_PASSWORD` por uma senha sua.

| Variável | Descrição | Padrão |
|---|---|---|
| `DATABASE_HOST` | Host do banco (no Docker é sobrescrito para `db`) | `localhost` |
| `DATABASE_PORT` | Porta do banco no host | `5433` |
| `DATABASE_USER` | Usuário do PostgreSQL | `postgres` |
| `DATABASE_PASSWORD` | Senha do PostgreSQL | defina a sua |
| `DATABASE_NAME` | Nome do banco | `biblioteca` |
| `PORT` | Porta da API | `3000` |

Suba os containers

```bash
docker compose up --build -d
```

Isso sobe o PostgreSQL 15 (porta `5433` do host) e a API NestJS (porta `3000`). As tabelas são criadas automaticamente (`synchronize` ativo fora de produção), então não há migrations para rodar.

Popule o banco com dados de exemplo (seed)

```bash
docker compose exec api npm run seed
```

> **Atenção:** o seed apaga todos os dados das tabelas antes de inserir.

Saída esperada: `Seed concluído: 6 livros, 4 leitores e 4 empréstimos.`

### Estado do banco após o seed

Os testes abaixo dependem deste estado inicial. Para repetir os testes, rode o seed de novo.

**Livros**

| id | Título | Disponível |
|---|---|---|
| 1 | Dom Casmurro | sim |
| 2 | Memórias Póstumas de Brás Cubas | sim |
| 3 | O Cortiço | **não** |
| 4 | Vidas Secas | **não** |
| 5 | Capitães da Areia | sim |
| 6 | Grande Sertão: Veredas | sim |

**Leitores**

| id | Nome | Ativo |
|---|---|---|
| 1 | Ana Souza (`ana.souza@example.com`) | sim |
| 2 | Bruno Lima | sim |
| 3 | Carla Mendes | sim |
| 4 | Diego Alves | **não** |

**Empréstimos**

| id | Livro | Leitor | Status |
|---|---|---|---|
| 1 | 3 (O Cortiço) | 1 (Ana) | ATIVO |
| 2 | 4 (Vidas Secas) | 2 (Bruno) | ATIVO |
| 3 | 1 (Dom Casmurro) | 3 (Carla) | DEVOLVIDO |
| 4 | 5 (Capitães da Areia) | 1 (Ana) | DEVOLVIDO |

## Executar os testes

Todos os testes usam `curl`.

## Módulo Livro

| # | Comando | Esperado |
|---|---|---|
| 1 | `curl -i http://localhost:3000/livros/1` | **200**, Dom Casmurro |
| 2 | `curl -i http://localhost:3000/livros/999` | **404** |
| 3 | `POST /livros` com `{"titulo":"Iracema","autor":"José de Alencar","isbn":"978-85-0000-007-3"}` | **201**, `id: 7`, `disponivel: true` |
| 4 | `POST /livros` com `{}` | **400**, mensagens de validação |
| 5 | `PUT /livros/7` com `{"titulo":"Iracema (edição revisada)"}` | **200**, título atualizado |
| 6 | `DELETE /livros/1` | **409**, livro tem histórico de empréstimo |
| 7 | `DELETE /livros/7` | **204**, sem corpo |
| 8 | `DELETE /livros/999` | **404** |

Exemplo completo de `POST` e `PUT`:

```bash
curl -i -X POST http://localhost:3000/livros \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Iracema","autor":"José de Alencar","isbn":"978-85-0000-007-3"}'

curl -i -X PUT http://localhost:3000/livros/7 \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Iracema (edição revisada)"}'
```

## Módulo Leitor

| # | Comando | Esperado |
|---|---|---|
| 1 | `POST /leitores` com `{"nome":"Eva Costa","email":"eva@example.com","cpf":"55555555555"}` | **201**, `id: 5`, `ativo: true` |
| 2 | `POST /leitores` com o mesmo e-mail (`eva@example.com`) e outro CPF | **409** |
| 3 | `POST /leitores` com o mesmo CPF (`55555555555`) e outro e-mail | **409** |
| 4 | `POST /leitores` com `"cpf":"123"` | **400**, "o cpf deve conter 11 dígitos" |
| 5 | `GET /leitores/5` | **200** |
| 6 | `GET /leitores/999` | **404** |
| 7 | `PUT /leitores/5` com `{"nome":"Eva Costa Lima"}` | **200**, nome atualizado, e-mail e CPF intactos |
| 8 | `PUT /leitores/5` com `{"email":"ana.souza@example.com"}` | **409** |
| 9 | `DELETE /leitores/1` | **409**, tem empréstimo ATIVO |
| 10 | `DELETE /leitores/5` | **200**, `ativo: false` |
| 11 | `GET /leitores/5` | **200**, o registro continua existindo com `ativo: false` |

Exemplo completo de `POST`:

```bash
curl -i -X POST http://localhost:3000/leitores \
  -H "Content-Type: application/json" \
  -d '{"nome":"Eva Costa","email":"eva@example.com","cpf":"55555555555"}'
```

## Módulo Empréstimo

### Consultas

| # | Comando | Esperado |
|---|---|---|
| 1 | `curl -i http://localhost:3000/emprestimos` | **200**, 4 empréstimos |
| 2 | `curl -i http://localhost:3000/emprestimos/1` | **200** |
| 3 | `curl -i http://localhost:3000/emprestimos/999` | **404** |

### Criação: casos que devem falhar

| # | Corpo enviado em `POST /emprestimos` | Esperado |
|---|---|---|
| 4 | `{"livro_id":3,"leitor_id":2}` (livro indisponível) | **409** |
| 5 | `{"livro_id":1,"leitor_id":4}` (leitor inativo) | **409** |
| 6 | `{"livro_id":999,"leitor_id":1}` (livro inexistente) | **404** |
| 7 | `{"livro_id":1,"leitor_id":999}` (leitor inexistente) | **404** |
| 8 | `{"livro_id":"abc"}` (corpo inválido) | **400** | |

Os campos usam underscore (`livro_id`, `leitor_id`):

```bash
curl -i -X POST http://localhost:3000/emprestimos \
  -H "Content-Type: application/json" \
  -d '{"livro_id":3,"leitor_id":2}'
```

### Fluxo completo: empréstimo e devolução

Executar na ordem

| # | Comando | Esperado |
|---|---|---|
| 9 | `POST /emprestimos` com `{"livro_id":1,"leitor_id":1}` | **201**, `id: 5`, `status: "ATIVO"`, `data_devolucao: null` |
| 10 | `GET /livros/1` | **200**, `disponivel: false` |
| 11 | `PUT /emprestimos/5/devolucao` | **200**, `status: "DEVOLVIDO"`, `data_devolucao` preenchida |
| 12 | `GET /livros/1` | **200**, `disponivel: true` |
| 13 | `PUT /emprestimos/5/devolucao` (repetido) | **409** |
| 14 | `PUT /emprestimos/999/devolucao` | **404** |

```bash
curl -i -X PUT http://localhost:3000/emprestimos/5/devolucao
```

## Encerrando

```bash
docker compose down        # para e remove os containers
docker compose down -v     # também APAGA o volume do banco
```
