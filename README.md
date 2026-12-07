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
# Módulo Livro

## Teste 1 – Buscar livro existente

**Para que serve:** confirma que o `GET /livros/:id` devolve o livro certo.

**Esperado:** 200 e o livro Dom Casmurro.

```bash
curl -s -w '\nHTTP %{http_code}\n' http://localhost:3000/livros/1
```

Saída:

```
{"id":1,"titulo":"Dom Casmurro","autor":"Machado de Assis","isbn":"978-85-0000-001-1","disponivel":true}
HTTP 200
```

---

## Teste 2 – Buscar livro inexistente

**Para que serve:** garante a regra 8 (buscar algo que não existe retorna 404).

**Esperado:** 404.

```bash
curl -s -w '\nHTTP %{http_code}\n' http://localhost:3000/livros/999
```

Saída:

```
{"message":"Livro não encontrado!","error":"Not Found","statusCode":404}
HTTP 404
```

---

## Teste 3 – Cadastrar livro

**Para que serve:** confirma que o livro é criado e que `disponivel` nasce `true` sem o cliente informar.

**Esperado:** 201, `id: 7` e `disponivel: true`.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://localhost:3000/livros \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Iracema","autor":"José de Alencar","isbn":"978-85-0000-007-3"}'
```

Saída:

```
{"id":7,"titulo":"Iracema","autor":"José de Alencar","isbn":"978-85-0000-007-3","disponivel":true}
HTTP 201
```

---

## Teste 4 – Validação de entrada

**Para que serve:** garante que o DTO barra dados inválidos antes de chegar ao banco.

**Esperado:** 400 com mensagens de validação.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://localhost:3000/livros \
  -H "Content-Type: application/json" \
  -d '{}'
```

Saída:

```
{"message":["titulo should not be empty","titulo must be a string","autor should not be empty","autor must be a string","isbn should not be empty","isbn must be a string"],"error":"Bad Request","statusCode":400}
HTTP 400
```

---

## Teste 5 – Atualizar livro

**Para que serve:** confirma que o `PUT` altera só os campos enviados e mantém os demais.

**Esperado:** 200 e título atualizado, com autor e ISBN intactos.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X PUT http://localhost:3000/livros/7 \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Iracema (edição revisada)"}'
```

Saída:

```
{"id":7,"titulo":"Iracema (edição revisada)","autor":"José de Alencar","isbn":"978-85-0000-007-3","disponivel":true}
HTTP 200
```

---

## Teste 6 – Remover livro com histórico de empréstimo

**Para que serve:** garante a regra 6 (o histórico de empréstimos depende do livro).

**Esperado:** 409.

O livro 1 já tem um empréstimo no seed, então não precisa de preparação.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X DELETE http://localhost:3000/livros/1
```

Saída:

```
{"message":"Livro possui empréstimos e não pode ser removido!","error":"Conflict","statusCode":409}
HTTP 409
```

---

## Teste 7 – Remover livro sem histórico

**Para que serve:** confirma que um livro sem empréstimos pode ser apagado de verdade.

**Esperado:** 204, sem corpo. Depois, o livro 7 deixa de existir (404).

```bash
curl -s -w '\nHTTP %{http_code}\n' -X DELETE http://localhost:3000/livros/7
```

Saída:

```

HTTP 204
```

Conferência:

```bash
curl -s -w '\nHTTP %{http_code}\n' http://localhost:3000/livros/7
```

```
{"message":"Livro não encontrado!","error":"Not Found","statusCode":404}
HTTP 404
```

---

## Teste 8 – Remover livro inexistente

**Para que serve:** garante o 404 também no `DELETE`.

**Esperado:** 404.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X DELETE http://localhost:3000/livros/999
```

Saída:

```
{"message":"Livro não encontrado!","error":"Not Found","statusCode":404}
HTTP 404
```

---

## Teste 9 – Id inválido

**Para que serve:** confirma que o `ParseIntPipe` recusa um id que não é número.

**Esperado:** 400.

```bash
curl -s -w '\nHTTP %{http_code}\n' http://localhost:3000/livros/abc
```

Saída:

```
{"message":"Validation failed (numeric string is expected)","error":"Bad Request","statusCode":400}
HTTP 400
```

---

# Módulo Leitor

## Teste 10 – Cadastrar leitor

**Para que serve:** confirma que o leitor é criado e que `ativo` nasce `true`.

**Esperado:** 201, `id: 5` e `ativo: true`.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://localhost:3000/leitores \
  -H "Content-Type: application/json" \
  -d '{"nome":"Eva Costa","email":"eva@example.com","cpf":"55555555555"}'
```

Saída:

```
{"id":5,"nome":"Eva Costa","email":"eva@example.com","cpf":"55555555555","ativo":true}
HTTP 201
```

---

## Teste 11 – E-mail duplicado

**Para que serve:** garante a regra 9 para o e-mail (o CPF é diferente, então o conflito é só do e-mail).

**Esperado:** 409.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://localhost:3000/leitores \
  -H "Content-Type: application/json" \
  -d '{"nome":"Outra Eva","email":"eva@example.com","cpf":"66666666666"}'
```

Saída:

```
{"message":"E-mail já cadastrado","error":"Conflict","statusCode":409}
HTTP 409
```

---

## Teste 12 – CPF duplicado

**Para que serve:** garante a regra 9 para o CPF (o e-mail é diferente, então o conflito é só do CPF).

**Esperado:** 409.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://localhost:3000/leitores \
  -H "Content-Type: application/json" \
  -d '{"nome":"Outra Eva","email":"outra@example.com","cpf":"55555555555"}'
```

Saída:

```
{"message":"CPF já cadastrado","error":"Conflict","statusCode":409}
HTTP 409
```

---

## Teste 13 – CPF inválido

**Para que serve:** confirma que o CPF precisa ter exatamente 11 dígitos.

**Esperado:** 400 com a mensagem "o cpf deve conter 11 dígitos".

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://localhost:3000/leitores \
  -H "Content-Type: application/json" \
  -d '{"nome":"Teste","email":"teste@example.com","cpf":"123"}'
```

Saída:

```
{"message":["o cpf deve conter 11 dígitos"],"error":"Bad Request","statusCode":400}
HTTP 400
```

---

## Teste 14 – Buscar leitor existente

**Para que serve:** confirma que o `GET /leitores/:id` devolve o leitor cadastrado no teste 10.

**Esperado:** 200.

```bash
curl -s -w '\nHTTP %{http_code}\n' http://localhost:3000/leitores/5
```

Saída:

```
{"id":5,"nome":"Eva Costa","email":"eva@example.com","cpf":"55555555555","ativo":true}
HTTP 200
```

---

## Teste 15 – Buscar leitor inexistente

**Para que serve:** garante a regra 8 para leitores.

**Esperado:** 404.

```bash
curl -s -w '\nHTTP %{http_code}\n' http://localhost:3000/leitores/999
```

Saída:

```
{"message":"Leitor não encontrado!","error":"Not Found","statusCode":404}
HTTP 404
```

---

## Teste 16 – Atualizar leitor

**Para que serve:** confirma que o `PUT` altera só o campo enviado.

**Esperado:** 200, nome atualizado, e-mail e CPF intactos.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X PUT http://localhost:3000/leitores/5 \
  -H "Content-Type: application/json" \
  -d '{"nome":"Eva Costa Lima"}'
```

Saída:

```
{"id":5,"nome":"Eva Costa Lima","email":"eva@example.com","cpf":"55555555555","ativo":true}
HTTP 200
```

---

## Teste 17 – Atualizar com e-mail de outro leitor

**Para que serve:** garante que a regra 9 também vale no `PUT` (o e-mail da Ana já existe).

**Esperado:** 409.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X PUT http://localhost:3000/leitores/5 \
  -H "Content-Type: application/json" \
  -d '{"email":"ana.souza@example.com"}'
```

Saída:

```
{"message":"E-mail já cadastrado","error":"Conflict","statusCode":409}
HTTP 409
```

---

## Teste 18 – Inativar leitor com empréstimo ativo

**Para que serve:** garante a regra 7 (não inativar quem ainda está com um livro).

**Esperado:** 409.

A Ana (leitor 1) tem o empréstimo 1 `ATIVO` no seed.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X DELETE http://localhost:3000/leitores/1
```

Saída:

```
{"message":"Leitor possui empréstimo ativo e não pode ser inativado!","error":"Conflict","statusCode":409}
HTTP 409
```

---

## Teste 19 – Inativar leitor

**Para que serve:** confirma que o `DELETE` inativa, e não apaga o registro.

**Esperado:** 200 e `ativo: false`. Na conferência, o leitor continua existindo.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X DELETE http://localhost:3000/leitores/5
```

Saída:

```
{"id":5,"nome":"Eva Costa Lima","email":"eva@example.com","cpf":"55555555555","ativo":false}
HTTP 200
```

Conferência:

```bash
curl -s -w '\nHTTP %{http_code}\n' http://localhost:3000/leitores/5
```

```
{"id":5,"nome":"Eva Costa Lima","email":"eva@example.com","cpf":"55555555555","ativo":false}
HTTP 200
```

---

# Módulo Empréstimo

## Teste 20 – Listar empréstimos

**Para que serve:** confirma que a lista traz os 4 empréstimos do seed, já com o livro e o leitor completos.

**Esperado:** 200 e 4 empréstimos (2 `ATIVO` e 2 `DEVOLVIDO`).

```bash
curl -s -w '\nHTTP %{http_code}\n' http://localhost:3000/emprestimos
```

Saída:

```
[{"id":1,"livro":{"id":3,"titulo":"O Cortiço","autor":"Aluísio Azevedo","isbn":"978-85-0000-003-5","disponivel":false},"leitor":{"id":1,"nome":"Ana Souza","email":"ana.souza@example.com","cpf":"11111111111","ativo":true},"data_emprestimo":"2026-12-04T03:01:28.621Z","data_devolucao":null,"status":"ATIVO"},{"id":2,"livro":{"id":4,"titulo":"Vidas Secas","autor":"Graciliano Ramos","isbn":"978-85-0000-004-2","disponivel":false},"leitor":{"id":2,"nome":"Bruno Lima","email":"bruno.lima@example.com","cpf":"22222222222","ativo":true},"data_emprestimo":"2026-11-30T03:01:28.621Z","data_devolucao":null,"status":"ATIVO"},{"id":3,"livro":{"id":1,"titulo":"Dom Casmurro","autor":"Machado de Assis","isbn":"978-85-0000-001-1","disponivel":true},"leitor":{"id":3,"nome":"Carla Mendes","email":"carla.mendes@example.com","cpf":"33333333333","ativo":true},"data_emprestimo":"2026-11-17T03:01:28.621Z","data_devolucao":"2026-11-27T03:01:28.621Z","status":"DEVOLVIDO"},{"id":4,"livro":{"id":5,"titulo":"Capitães da Areia","autor":"Jorge Amado","isbn":"978-85-0000-005-9","disponivel":true},"leitor":{"id":1,"nome":"Ana Souza","email":"ana.souza@example.com","cpf":"11111111111","ativo":true},"data_emprestimo":"2026-11-07T03:01:28.621Z","data_devolucao":"2026-11-15T03:01:28.621Z","status":"DEVOLVIDO"}]
HTTP 200
```

---

## Teste 21 – Buscar empréstimo existente

**Para que serve:** confirma que o `GET /emprestimos/:id` traz livro e leitor.

**Esperado:** 200.

```bash
curl -s -w '\nHTTP %{http_code}\n' http://localhost:3000/emprestimos/1
```

Saída:

```
{"id":1,"livro":{"id":3,"titulo":"O Cortiço","autor":"Aluísio Azevedo","isbn":"978-85-0000-003-5","disponivel":false},"leitor":{"id":1,"nome":"Ana Souza","email":"ana.souza@example.com","cpf":"11111111111","ativo":true},"data_emprestimo":"2026-12-04T03:01:28.621Z","data_devolucao":null,"status":"ATIVO"}
HTTP 200
```

---

## Teste 22 – Buscar empréstimo inexistente

**Para que serve:** garante a regra 8 para empréstimos.

**Esperado:** 404.

```bash
curl -s -w '\nHTTP %{http_code}\n' http://localhost:3000/emprestimos/999
```

Saída:

```
{"message":"Empréstimo não encontrado...","error":"Not Found","statusCode":404}
HTTP 404
```

---

## Teste 23 – Emprestar livro indisponível

**Para que serve:** garante a regra 1.

**Esperado:** 409.

O livro 3 (O Cortiço) já está emprestado no seed.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://localhost:3000/emprestimos \
  -H "Content-Type: application/json" \
  -d '{"livro_id":3,"leitor_id":2}'
```

Saída:

```
{"message":"Livro indisponível para empréstimo","error":"Conflict","statusCode":409}
HTTP 409
```

---

## Teste 24 – Leitor inativo

**Para que serve:** garante a regra 10 (leitor inativo não pega livro).

**Esperado:** 409.

O Diego (leitor 4) está inativo no seed.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://localhost:3000/emprestimos \
  -H "Content-Type: application/json" \
  -d '{"livro_id":1,"leitor_id":4}'
```

Saída:

```
{"message":"leitor inativo não pode pegar livros emprestados...","error":"Conflict","statusCode":409}
HTTP 409
```

---

## Teste 25 – Livro que não existe

**Para que serve:** garante a regra 5 para o livro.

**Esperado:** 404.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://localhost:3000/emprestimos \
  -H "Content-Type: application/json" \
  -d '{"livro_id":999,"leitor_id":1}'
```

Saída:

```
{"message":"Livro não encontrado","error":"Not Found","statusCode":404}
HTTP 404
```

---

## Teste 26 – Leitor que não existe

**Para que serve:** garante a regra 5 para o leitor (era um bug antigo: retornava 409 em vez de 404).

**Esperado:** 404.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://localhost:3000/emprestimos \
  -H "Content-Type: application/json" \
  -d '{"livro_id":1,"leitor_id":999}'
```

Saída:

```
{"message":"Leitor não encontrado!","error":"Not Found","statusCode":404}
HTTP 404
```

---

## Teste 27 – Corpo inválido

**Para que serve:** confirma que os campos `livro_id` e `leitor_id` são obrigatórios e numéricos.

**Esperado:** 400.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://localhost:3000/emprestimos \
  -H "Content-Type: application/json" \
  -d '{"livro_id":"abc"}'
```

Saída:

```
{"message":["livro_id must be an integer number","leitor_id must be an integer number"],"error":"Bad Request","statusCode":400}
HTTP 400
```

---

## Teste 28 – Criar empréstimo

**Para que serve:** confirma o caminho feliz e as regras 2 (livro fica indisponível) e 5.

**Esperado:** 201, `id: 5`, `status: "ATIVO"`, `data_devolucao: null` e livro com `disponivel: false`.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://localhost:3000/emprestimos \
  -H "Content-Type: application/json" \
  -d '{"livro_id":1,"leitor_id":1}'

curl -s -w '\nHTTP %{http_code}\n' http://localhost:3000/livros/1
```

Saída:

```
{"id":5,"livro":{"id":1,"titulo":"Dom Casmurro","autor":"Machado de Assis","isbn":"978-85-0000-001-1","disponivel":false},"leitor":{"id":1,"nome":"Ana Souza","email":"ana.souza@example.com","cpf":"11111111111","ativo":true},"data_emprestimo":"2026-12-07T03:01:37.961Z","data_devolucao":null,"status":"ATIVO"}
HTTP 201

{"id":1,"titulo":"Dom Casmurro","autor":"Machado de Assis","isbn":"978-85-0000-001-1","disponivel":false}
HTTP 200
```

---

## Teste 29 – Devolver livro

**Para que serve:** garante a regra 3 (devolução libera o livro, grava a data e muda o status).

**Esperado:** 200, status `DEVOLVIDO`, `data_devolucao` preenchida e livro com `disponivel: true`.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X PUT http://localhost:3000/emprestimos/5/devolucao

curl -s -w '\nHTTP %{http_code}\n' http://localhost:3000/livros/1
```

Saída:

```
{"id":5,"livro":{"id":1,"titulo":"Dom Casmurro","autor":"Machado de Assis","isbn":"978-85-0000-001-1","disponivel":true},"leitor":{"id":1,"nome":"Ana Souza","email":"ana.souza@example.com","cpf":"11111111111","ativo":true},"data_emprestimo":"2026-12-07T03:01:37.961Z","data_devolucao":"2026-12-07T03:01:37.977Z","status":"DEVOLVIDO"}
HTTP 200

{"id":1,"titulo":"Dom Casmurro","autor":"Machado de Assis","isbn":"978-85-0000-001-1","disponivel":true}
HTTP 200
```

---

## Teste 30 – Devolver duas vezes

**Para que serve:** garante a regra 4.

**Esperado:** 409.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X PUT http://localhost:3000/emprestimos/5/devolucao
```

Saída:

```
{"message":"Empréstimo já devolvido","error":"Conflict","statusCode":409}
HTTP 409
```

---

## Teste 31 – Devolver empréstimo inexistente

**Para que serve:** garante o 404 na rota de devolução.

**Esperado:** 404.

```bash
curl -s -w '\nHTTP %{http_code}\n' -X PUT http://localhost:3000/emprestimos/999/devolucao
```

Saída:

```
{"message":"Empréstimo não encontrado...","error":"Not Found","statusCode":404}
HTTP 404
```

---

## Resumo

| # | Módulo | Cenário | Esperado | Obtido |
|---|---|---|---|---|
| 1 | Livro | Buscar livro existente | 200 | 200 |
| 2 | Livro | Buscar livro inexistente | 404 | 404 |
| 3 | Livro | Cadastrar livro | 201 | 201 |
| 4 | Livro | Body inválido | 400 | 400 |
| 5 | Livro | Atualizar livro | 200 | 200 |
| 6 | Livro | Remover livro com histórico | 409 | 409 |
| 7 | Livro | Remover livro sem histórico | 204 | 204 |
| 8 | Livro | Remover livro inexistente | 404 | 404 |
| 9 | Livro | Id inválido | 400 | 400 |
| 10 | Leitor | Cadastrar leitor | 201 | 201 |
| 11 | Leitor | E-mail duplicado | 409 | 409 |
| 12 | Leitor | CPF duplicado | 409 | 409 |
| 13 | Leitor | CPF inválido | 400 | 400 |
| 14 | Leitor | Buscar leitor existente | 200 | 200 |
| 15 | Leitor | Buscar leitor inexistente | 404 | 404 |
| 16 | Leitor | Atualizar leitor | 200 | 200 |
| 17 | Leitor | Atualizar com e-mail de outro | 409 | 409 |
| 18 | Leitor | Inativar com empréstimo ativo | 409 | 409 |
| 19 | Leitor | Inativar leitor | 200 | 200 |
| 20 | Empréstimo | Listar empréstimos | 200 | 200 |
| 21 | Empréstimo | Buscar empréstimo existente | 200 | 200 |
| 22 | Empréstimo | Buscar empréstimo inexistente | 404 | 404 |
| 23 | Empréstimo | Livro indisponível | 409 | 409 |
| 24 | Empréstimo | Leitor inativo | 409 | 409 |
| 25 | Empréstimo | Livro inexistente | 404 | 404 |
| 26 | Empréstimo | Leitor inexistente | 404 | 404 |
| 27 | Empréstimo | Corpo inválido | 400 | 400 |
| 28 | Empréstimo | Criar empréstimo | 201 | 201 |
| 29 | Empréstimo | Devolver empréstimo | 200 | 200 |
| 30 | Empréstimo | Devolver de novo | 409 | 409 |
| 31 | Empréstimo | Devolver empréstimo inexistente | 404 | 404 |

> **Atenção:** os testes dependem da ordem

---

## Encerrando

```bash
docker compose down        # para e remove os containers
docker compose down -v     # também APAGA o volume do banco
```
