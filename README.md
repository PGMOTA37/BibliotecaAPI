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
## Módulo Livro

```bash
echo; echo "== L1: GET /livros/1 (esperado: 200, Dom Casmurro)"
curl -i -s http://localhost:3000/livros/1

echo; echo; echo "== L2: GET /livros/999 (esperado: 404)"
curl -i -s http://localhost:3000/livros/999

echo; echo; echo "== L3: POST /livros (esperado: 201, id 7, disponivel true)"
curl -i -s -X POST http://localhost:3000/livros -H "Content-Type: application/json" -d '{"titulo":"Iracema","autor":"José de Alencar","isbn":"978-85-0000-007-3"}'

echo; echo; echo "== L4: POST /livros com corpo vazio (esperado: 400, mensagens de validação)"
curl -i -s -X POST http://localhost:3000/livros -H "Content-Type: application/json" -d '{}'

echo; echo; echo "== L5: PUT /livros/7 (esperado: 200, título atualizado)"
curl -i -s -X PUT http://localhost:3000/livros/7 -H "Content-Type: application/json" -d '{"titulo":"Iracema (edição revisada)"}'

echo; echo; echo "== L6: DELETE /livros/1 (esperado: 409, livro tem histórico de empréstimo)"
curl -i -s -X DELETE http://localhost:3000/livros/1

echo; echo; echo "== L7: DELETE /livros/7 (esperado: 204, sem corpo)"
curl -i -s -X DELETE http://localhost:3000/livros/7

echo; echo; echo "== L8: DELETE /livros/999 (esperado: 404)"
curl -i -s -X DELETE http://localhost:3000/livros/999
echo
```

---

## Módulo Leitor

```bash
echo; echo "== R1: POST /leitores (esperado: 201, id 5, ativo true)"
curl -i -s -X POST http://localhost:3000/leitores -H "Content-Type: application/json" -d '{"nome":"Eva Costa","email":"eva@example.com","cpf":"55555555555"}'

echo; echo; echo "== R2: POST com e-mail repetido e outro CPF (esperado: 409)"
curl -i -s -X POST http://localhost:3000/leitores -H "Content-Type: application/json" -d '{"nome":"Outra Eva","email":"eva@example.com","cpf":"66666666666"}'

echo; echo; echo "== R3: POST com CPF repetido e outro e-mail (esperado: 409)"
curl -i -s -X POST http://localhost:3000/leitores -H "Content-Type: application/json" -d '{"nome":"Outra Eva","email":"outra@example.com","cpf":"55555555555"}'

echo; echo; echo "== R4: POST com CPF de 3 dígitos (esperado: 400, o cpf deve conter 11 dígitos)"
curl -i -s -X POST http://localhost:3000/leitores -H "Content-Type: application/json" -d '{"nome":"Teste","email":"teste@example.com","cpf":"123"}'

echo; echo; echo "== R5: GET /leitores/5 (esperado: 200)"
curl -i -s http://localhost:3000/leitores/5

echo; echo; echo "== R6: GET /leitores/999 (esperado: 404)"
curl -i -s http://localhost:3000/leitores/999

echo; echo; echo "== R7: PUT /leitores/5 só o nome (esperado: 200, e-mail e CPF intactos)"
curl -i -s -X PUT http://localhost:3000/leitores/5 -H "Content-Type: application/json" -d '{"nome":"Eva Costa Lima"}'

echo; echo; echo "== R8: PUT /leitores/5 com e-mail da Ana (esperado: 409)"
curl -i -s -X PUT http://localhost:3000/leitores/5 -H "Content-Type: application/json" -d '{"email":"ana.souza@example.com"}'

echo; echo; echo "== R9: DELETE /leitores/1 (esperado: 409, tem empréstimo ATIVO)"
curl -i -s -X DELETE http://localhost:3000/leitores/1

echo; echo; echo "== R10: DELETE /leitores/5 (esperado: 200, ativo false)"
curl -i -s -X DELETE http://localhost:3000/leitores/5

echo; echo; echo "== R11: GET /leitores/5 (esperado: 200, registro continua existindo com ativo false)"
curl -i -s http://localhost:3000/leitores/5
echo
```

---

## Módulo Empréstimo

### Consultas e casos que devem falhar

```bash
echo; echo "== E1: GET /emprestimos (esperado: 200, 4 empréstimos)"
curl -i -s http://localhost:3000/emprestimos

echo; echo; echo "== E2: GET /emprestimos/1 (esperado: 200)"
curl -i -s http://localhost:3000/emprestimos/1

echo; echo; echo "== E3: GET /emprestimos/999 (esperado: 404)"
curl -i -s http://localhost:3000/emprestimos/999

echo; echo; echo "== E4: livro indisponível (esperado: 409)"
curl -i -s -X POST http://localhost:3000/emprestimos -H "Content-Type: application/json" -d '{"livro_id":3,"leitor_id":2}'

echo; echo; echo "== E5: leitor inativo (esperado: 409)"
curl -i -s -X POST http://localhost:3000/emprestimos -H "Content-Type: application/json" -d '{"livro_id":1,"leitor_id":4}'

echo; echo; echo "== E6: livro inexistente (esperado: 404)"
curl -i -s -X POST http://localhost:3000/emprestimos -H "Content-Type: application/json" -d '{"livro_id":999,"leitor_id":1}'

echo; echo; echo "== E7: leitor inexistente (esperado: 404)"
curl -i -s -X POST http://localhost:3000/emprestimos -H "Content-Type: application/json" -d '{"livro_id":1,"leitor_id":999}'

echo; echo; echo "== E8: corpo inválido (esperado: 400)"
curl -i -s -X POST http://localhost:3000/emprestimos -H "Content-Type: application/json" -d '{"livro_id":"abc"}'
echo
```

### Fluxo completo: empréstimo e devolução

Cole o bloco inteiro, na ordem:

```bash
echo; echo "== E9: POST /emprestimos (esperado: 201, id 5, status ATIVO, data_devolucao null)"
curl -i -s -X POST http://localhost:3000/emprestimos -H "Content-Type: application/json" -d '{"livro_id":1,"leitor_id":1}'

echo; echo; echo "== E10: GET /livros/1 (esperado: 200, disponivel false)"
curl -i -s http://localhost:3000/livros/1

echo; echo; echo "== E11: PUT /emprestimos/5/devolucao (esperado: 200, status DEVOLVIDO, data_devolucao preenchida)"
curl -i -s -X PUT http://localhost:3000/emprestimos/5/devolucao

echo; echo; echo "== E12: GET /livros/1 (esperado: 200, disponivel true)"
curl -i -s http://localhost:3000/livros/1

echo; echo; echo "== E13: PUT /emprestimos/5/devolucao de novo (esperado: 409)"
curl -i -s -X PUT http://localhost:3000/emprestimos/5/devolucao

echo; echo; echo "== E14: PUT /emprestimos/999/devolucao (esperado: 404)"
curl -i -s -X PUT http://localhost:3000/emprestimos/999/devolucao
echo
```

---

## Encerrando

```bash
docker compose down        # para e remove os containers
docker compose down -v     # também APAGA o volume do banco
```
