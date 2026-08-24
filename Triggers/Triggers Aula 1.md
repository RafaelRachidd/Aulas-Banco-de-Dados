# Banco de Dados — Empregados e Auditoria

Este documento reúne os códigos SQL enviados para o banco de dados de **empregados**, incluindo criação de tabela, função de trigger, triggers de validação e auditoria, além dos exemplos de inserção e testes.

> **Observação:** os códigos são mantidos conforme enviados, com a correção do nome da tabela de auditoria para `empregados_audit`, conforme solicitado.

---

## 1. Tabela `empregados`

Primeiramente é criada a tabela principal para armazenar os empregados.

```sql
create table empregados (
codigo integer not null primary key,
nome varchar (50),
salario numeric (12,2),
departamento_cod integer,
ultima_data timestamp,
ultimo_usuario varchar(30)
)
```

### Explicação

A tabela possui:

- `codigo`: identificador único do empregado e chave primária.
- `nome`: nome do empregado, com até 50 caracteres.
- `salario`: salário armazenado com precisão numérica.
- `departamento_cod`: código do departamento ao qual o empregado pertence.
- `ultima_data`: registra a data da última alteração.
- `ultimo_usuario`: registra o usuário responsável pela alteração.

---

## 2. Função `empregados_gatilho`

A função abaixo é utilizada para validar os dados antes de uma inserção ou atualização e também registrar informações sobre a alteração.

```sql
create function empregados_gatilho() returns trigger as $$
begin
--verificar se foi fornecido o nome e o salário do empregado
if new.nome is null then
	raise exception 'O nome do empregado não pode ser nulo';
end if;
if new.salario is null then
	raise exception '% não pode ter salário nulo',
	new.nome;
end if;
if new.salario <0 then
raise exception '%não pode ter salário negativo',
new.nome;
end if;
--Registrar quem alterou a folha de pagamento e quando
new.ultima_data := 'now';
new.ultimo_usuario := current_user;
return new;
end
$$ language plpgsql;
```

### Explicação

A função trabalha com o registro `NEW`, que representa os dados que estão sendo inseridos ou atualizados.

Ela realiza três validações principais:

1. **Nome obrigatório:** impede que um empregado seja cadastrado sem nome.
2. **Salário obrigatório:** impede que o salário seja nulo.
3. **Salário não negativo:** impede valores de salário menores que zero.

Depois das validações, a função registra:

- a data da alteração em `ultima_data`;
- o usuário que realizou a operação em `ultimo_usuario`.

Por fim, `RETURN NEW` permite que a operação continue com os dados validados e preenchidos.

---

## 3. Trigger `empregados_gatilho`

A função anterior é associada à tabela por meio desta trigger:

```sql
create trigger empregados_gatilho before 
insert or update on empregados for each
row execute function
empregados_gatilho(); 
```

### Explicação

A trigger é executada **antes (`BEFORE`)** de cada operação de:

- `INSERT`;
- `UPDATE`.

Como foi utilizado `FOR EACH ROW`, a função é executada individualmente para cada registro afetado.

Isso permite que os dados sejam validados antes de serem efetivamente gravados na tabela.

---

# 4. Primeiro exemplo — Testando a validação

Os comandos abaixo demonstram inserções válidas e também testes das regras implementadas na trigger.

```sql
insert into empregados (codigo, nome, salario) values
(5,'João',1000);
insert into empregados (codigo, nome, salario) values
(6,'José',1500);
insert into empregados (codigo, nome, salario) values
(7,'Maria',2500);
select * from empregados;
insert into empregados (codigo, nome, salario) values
(5,null,1000);
insert into empregados (codigo, nome, salario) values
(5,'Andréia',null);
```

### Explicação

Os três primeiros comandos inserem empregados com nome e salário preenchidos.

O comando:

```sql
select * from empregados;
```

permite visualizar os registros cadastrados.

Os dois últimos `INSERT` são testes das validações da função:

- `nome = null`: deve gerar uma exceção informando que o nome não pode ser nulo.
- `salario = null`: deve gerar uma exceção informando que o salário não pode ser nulo.

Esses testes demonstram como a trigger impede que dados inválidos sejam registrados.

---

# 5. Remoção da tabela anterior

Para iniciar o segundo exemplo, a tabela anterior é removida:

```sql
drop table empregados
```

### Explicação

O comando `DROP TABLE` remove a tabela `empregados` existente. Neste exemplo, isso permite recriar uma versão simplificada da tabela para demonstrar o mecanismo de auditoria.

---

# 6. Nova tabela `empregados`

Neste segundo exemplo, a tabela `empregados` é criada novamente com uma estrutura mais simples:

```sql
create table empregados (
nome varchar NOT null,
salario numeric
);
```

### Explicação

Essa versão possui apenas:

- `nome`: nome do empregado, obrigatório.
- `salario`: salário do empregado.

O objetivo agora é demonstrar a **auditoria das operações realizadas na tabela**, em vez das validações do primeiro exemplo.

---

# 7. Tabela `empregados_audit`

A tabela de auditoria armazena informações sobre as operações realizadas na tabela `empregados`.

```sql
create table empregados_audit (
operacao char(1) not null,
usuario varchar(30) not null,
data timestamp not null,
nome varchar(30) not null,
salario numeric
);
```

### Explicação

A tabela `empregados_audit` registra:

- `operacao`: identifica qual operação foi realizada.
- `usuario`: usuário responsável pela operação.
- `data`: momento em que a operação ocorreu.
- `nome`: nome do empregado envolvido.
- `salario`: salário registrado na operação.

No código da função de auditoria, as operações são representadas por:

| Código | Operação |
|---|---|
| `I` | INSERT |
| `A` | UPDATE |
| `E` | DELETE |

Assim, a tabela permite manter um histórico das alterações realizadas.

---

# 8. Função `processa_emp_audit`

A função abaixo processa as operações realizadas sobre a tabela `empregados` e registra essas operações na tabela de auditoria.

```sql
create or replace function processa_emp_audit()
returns trigger as $$
begin
if (TG_OP ='DELETE')then
insert into empregados_audit select 'E',user,now(),old.*;
return old;
elseif (TG_OP ='UPDATE') then
insert into empregados_audit select 'A',user,now(),NEW.*;
return new;
elseif (TG_OP ='INSERT') then
insert into empregados_audit select 'I',user,now(),NEW.*;
return new;
end if;
return null;
end;
$$ language plpgsql;
```

### Explicação

A função utiliza `TG_OP` para identificar qual operação acionou a trigger.

### DELETE

Quando ocorre uma exclusão:

```sql
if (TG_OP ='DELETE')then
```

é registrado o código `E`, juntamente com o usuário, a data e os dados antigos (`OLD`).

### UPDATE

Quando ocorre uma atualização:

```sql
elseif (TG_OP ='UPDATE') then
```

é registrado o código `A`, juntamente com os dados novos (`NEW`).

### INSERT

Quando ocorre uma inserção:

```sql
elseif (TG_OP ='INSERT') then
```

é registrado o código `I`, juntamente com os dados novos (`NEW`).

Dessa forma, a função cria um histórico das operações realizadas sobre os empregados.

---

# 9. Trigger de auditoria

A função de auditoria é vinculada à tabela `empregados` por meio da seguinte trigger:

```sql
create trigger emp_audit after insert or 
update or delete on empregados for each 
row execute function processa_emp_audit();
```

### Explicação

Diferentemente da primeira trigger, esta utiliza `AFTER`, ou seja, a auditoria é executada **depois** da operação.

Ela é acionada para:

- `INSERT`;
- `UPDATE`;
- `DELETE`.

O `FOR EACH ROW` faz com que a auditoria seja registrada individualmente para cada registro afetado.

---

# 10. Segundo exemplo — Inserção de empregados

Os comandos abaixo demonstram novas inserções na tabela `empregados`.

```sql
insert into empregados (nome,salario) values
('João',1000);
insert into empregados (nome,salario) values
('José',1500);
insert into empregados (nome,salario) values
('Maria',250);
```

### Explicação

Cada `INSERT` adiciona um empregado à tabela principal.

Como existe a trigger `emp_audit`, cada inserção também gera automaticamente um registro na tabela `empregados_audit`.

Por exemplo, uma inserção de João será registrada com:

- operação: `I`;
- usuário que executou o comando;
- data e hora da operação;
- nome: João;
- salário: 1000.

Isso demonstra o funcionamento do mecanismo de **auditoria automática por meio de triggers**.

---

# 11. Conceitos demonstrados

Os exemplos apresentados trabalham principalmente com:

- **Tabelas:** armazenamento dos dados.
- **Funções PL/pgSQL:** criação de regras e processamento de operações.
- **Triggers:** execução automática de funções em resposta a operações.
- **Validação de dados:** impedimento de registros inválidos.
- **Auditoria:** registro automático das operações realizadas.
- **`NEW`:** representa os dados novos de um registro.
- **`OLD`:** representa os dados anteriores de um registro.
- **`TG_OP`:** identifica a operação que acionou a trigger.
- **`current_user` / `user`:** identifica o usuário que realizou a operação.
- **`now()`:** obtém a data e hora da operação.

---

## 12. Resumo da estrutura

### Primeiro exemplo

```text
empregados
    ↓
empregados_gatilho()
    ↓
Validação dos dados
    ↓
Registro de data e usuário
```

### Segundo exemplo

```text
empregados
    ↓
emp_audit
    ↓
processa_emp_audit()
    ↓
empregados_audit
```

O primeiro exemplo demonstra **validação e controle dos dados**. O segundo demonstra **auditoria das operações realizadas**, mantendo um histórico de inserções, alterações e exclusões.
