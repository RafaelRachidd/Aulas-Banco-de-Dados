# Exercícios de Banco de Dados — Triggers

## Aula de hoje

**Assunto:** Triggers (Gatilhos) no PostgreSQL

---

## 1. Resumo didático

### O que é uma Trigger?

Uma **trigger** (gatilho) é um mecanismo do banco de dados que executa automaticamente uma determinada ação quando ocorre um evento em uma tabela.

Os eventos mais comuns são:

- `INSERT` — quando um registro é inserido;
- `UPDATE` — quando um registro é atualizado;
- `DELETE` — quando um registro é excluído.

A principal vantagem é permitir que determinadas regras sejam executadas **automaticamente pelo banco**, sem que seja necessário realizar manualmente uma segunda operação.

Neste exercício, a trigger será utilizada para **atualizar automaticamente a quantidade de estoque de um produto quando um novo pedido for inserido**.

---

## 2. Estrutura das tabelas

Primeiro são criadas duas tabelas: `produtos` e `pedidos`.

```sql
create table produtos (
id serial primary key,
nome varchar(100),
quantidade_estoque integer
);

create table pedidos (
id serial primary key,
produto_id INTEGER REFERENCES produtos(id),
quantidade integer,
valor_total DECIMAL(10,2)
);
```

### Tabela `produtos`

A tabela armazena os produtos disponíveis no estoque.

- `id`: identificador único do produto.
- `nome`: nome do produto.
- `quantidade_estoque`: quantidade disponível no estoque.

### Tabela `pedidos`

A tabela armazena os pedidos realizados.

- `id`: identificador único do pedido.
- `produto_id`: identifica qual produto foi solicitado.
- `quantidade`: quantidade solicitada no pedido.
- `valor_total`: valor total do pedido.

O campo `produto_id` possui uma **chave estrangeira (`FOREIGN KEY`)** que faz referência ao campo `id` da tabela `produtos`.

---

## 3. Inserção de um produto

```sql
INSERT INTO produtos (nome, quantidade_estoque) 
VALUES ('Louça para malu lavar', 20);
```

Nesse comando é cadastrado um produto com **20 unidades disponíveis em estoque**.

O banco gera automaticamente o `id` porque o campo foi definido como:

```sql
id serial primary key
```

---

## 4. Criando a função da Trigger

```sql
CREATE or replace function atualiza_qtd() returns trigger as $$
begin
update produtos
set quantidade_estoque = quantidade_estoque - NEW.quantidade
where id = NEW.produto_id;
return new;
end;
$$
language plpgsql;
```

Essa função contém a lógica que será executada automaticamente pela trigger.

### `CREATE OR REPLACE FUNCTION`

Cria a função chamada `atualiza_qtd`.

O `OR REPLACE` permite substituir a função caso ela já exista.

### `RETURNS TRIGGER`

Indica que a função foi criada especificamente para ser utilizada por uma **trigger**.

### `NEW`

A palavra `NEW` representa o **novo registro que está sendo inserido ou alterado**.

Neste exercício:

```sql
NEW.quantidade
```

representa a quantidade de produtos que foi colocada no novo pedido.

Já:

```sql
NEW.produto_id
```

representa o produto relacionado ao pedido.

### Atualização do estoque

O trecho:

```sql
update produtos
set quantidade_estoque = quantidade_estoque - NEW.quantidade
where id = NEW.produto_id;
```

faz a seguinte operação:

**estoque atual − quantidade do pedido = novo estoque**

Por exemplo:

- Estoque inicial: `20`
- Quantidade pedida: `5`
- Novo estoque: `15`

### `RETURN NEW`

```sql
return new;
```

Retorna o registro que disparou a trigger.

---

## 5. Criando a Trigger

```sql
create trigger tg_atualiza_qtd
after insert on pedidos 
for each row
execute function atualiza_qtd();
```

Aqui é criada a trigger que chama automaticamente a função `atualiza_qtd`.

### `AFTER INSERT`

Significa que a trigger será executada **depois que um novo registro for inserido** na tabela `pedidos`.

### `ON pedidos`

Indica que o evento será monitorado na tabela `pedidos`.

### `FOR EACH ROW`

Significa que a trigger será executada para **cada registro inserido**.

Por exemplo, se três pedidos forem inseridos individualmente, a função será executada três vezes.

### `EXECUTE FUNCTION`

Define qual função deverá ser executada quando a trigger for acionada.

Neste caso:

```sql
execute function atualiza_qtd();
```

---

## 6. Inserindo um pedido

```sql
insert into pedidos (id, produto_id, quantidade, valor_total) values (2,2,80,10.00);
```

Ao executar esse comando, um novo pedido é inserido.

A trigger `tg_atualiza_qtd` é acionada automaticamente após o `INSERT`.

A função então executa:

```sql
update produtos
set quantidade_estoque = quantidade_estoque - NEW.quantidade
where id = NEW.produto_id;
```

### Atenção ao exemplo

Para que esse `INSERT` funcione corretamente, deve existir na tabela `produtos` um produto com:

```text
id = 2
```

Além disso, a quantidade informada no pedido deve ser compatível com o estoque disponível.

---

## 7. Consultando os dados

```sql
select * from pedidos
select * from produtos
```

Esses comandos permitem verificar o resultado da operação.

### `SELECT * FROM pedidos`

Mostra os pedidos cadastrados.

### `SELECT * FROM produtos`

Mostra os produtos e permite verificar se a quantidade do estoque foi alterada automaticamente.

---

## 8. Fluxo completo da Trigger

O funcionamento do exercício pode ser entendido desta forma:

```text
INSERT em pedidos
       ↓
Trigger tg_atualiza_qtd é acionada
       ↓
Função atualiza_qtd() é executada
       ↓
Identifica o produto através de NEW.produto_id
       ↓
Obtém a quantidade através de NEW.quantidade
       ↓
Diminui essa quantidade do estoque
       ↓
Estoque do produto é atualizado
```

---

## 9. Conceitos importantes da aula

| Conceito | Explicação |
|---|---|
| Trigger | Mecanismo que executa uma ação automaticamente após determinado evento |
| Function | Função que contém a lógica que será executada |
| `RETURNS TRIGGER` | Indica uma função destinada a ser utilizada por uma trigger |
| `INSERT` | Evento de inserção de dados |
| `AFTER INSERT` | Executa a trigger depois da inserção |
| `FOR EACH ROW` | Executa a trigger para cada registro afetado |
| `NEW` | Representa o novo registro envolvido no evento |
| `PL/pgSQL` | Linguagem procedural utilizada pelo PostgreSQL |
| `UPDATE` | Comando utilizado para atualizar dados |
| Foreign Key | Relaciona registros entre tabelas |

---

## 10. Ideia principal do exercício

O objetivo do exercício é demonstrar como uma **trigger pode automatizar regras do banco de dados**.

Nesse caso, o sistema não precisa executar manualmente um segundo comando para diminuir o estoque. Basta inserir o pedido:

```sql
insert into pedidos (...)
```

A trigger percebe o `INSERT`, chama a função e atualiza automaticamente o estoque correspondente.

Isso é útil em sistemas reais, como:

- lojas virtuais;
- sistemas de vendas;
- controle de estoque;
- sistemas de pedidos;
- sistemas de gerenciamento de produtos.

---

## 11. Código completo utilizado na aula

> Os códigos abaixo foram mantidos conforme enviados, sem alterações.

### Função

```sql
CREATE or replace function atualiza_qtd() returns trigger as $$
begin
update produtos
set quantidade_estoque = quantidade_estoque - NEW.quantidade
where id = NEW.produto_id;
return new;
end;
$$
language plpgsql;
```

### Trigger

```sql
create trigger tg_atualiza_qtd
after insert on pedidos 
for each row
execute function atualiza_qtd();
```

### Inserção do pedido

```sql
insert into pedidos (id, produto_id, quantidade, valor_total) values (2,2,80,10.00);
```

### Consulta dos dados

```sql
select * from pedidos
select * from produtos
```

### Criação das tabelas

```sql
create table produtos (
id serial primary key,
nome varchar(100),
quantidade_estoque integer
);

create table pedidos (
id serial primary key,
produto_id INTEGER REFERENCES produtos(id),
quantidade integer,
valor_total DECIMAL(10,2)
);
```

### Inserção do produto

```sql
INSERT INTO produtos (nome, quantidade_estoque) 
VALUES ('Louça para malu lavar', 20);
```

---

## 12. Conclusão

Neste exercício foi estudado o conceito de **Triggers no PostgreSQL**, utilizando uma função em `PL/pgSQL` para automatizar a atualização do estoque.

A trigger foi configurada para ser executada após um `INSERT` na tabela `pedidos`. Através da variável `NEW`, a função consegue identificar o produto e a quantidade solicitada, diminuindo automaticamente essa quantidade do estoque.

Assim, o exercício demonstra uma das principais utilidades das triggers: **automatizar regras e manter informações relacionadas atualizadas sem depender de comandos manuais adicionais**.
