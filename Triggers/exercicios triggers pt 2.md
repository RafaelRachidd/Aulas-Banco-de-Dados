# Exercícios de Banco de Dados — Triggers

## Exercício 1 — Validação de nota com Trigger

### Objetivo
Criar um trigger que impeça o cadastro ou alteração de uma nota inválida, permitindo valores entre 0 e 10.

### Código original
```sql
create or replace function valida_nota() returns trigger as $$
begin
if 
NEW.nota is not null and (NEW.nota < 0 or NEW.nota > 10) then
raise exception 'NOTA INVALIDA, DIGITE UMA NOTA ENTRE 0 e 10';
end if;
return NEW;
end
$$ language plpgsql;

create trigger tg_valida_nota
before insert or update on disciplinas_aluno
for each row 
execute function valida_nota();

UPDATE disciplinas_aluno 
SET nota = 11 
WHERE cod_aluno = 2021027 AND cod_discip = 5;

select * from disciplinas_aluno;
```

### Explicação
A função `valida_nota()` é uma função de trigger, executada automaticamente nas operações definidas pelo trigger.

`NEW.nota` representa o novo valor da nota.

A condição:
```sql
NEW.nota is not null and (NEW.nota < 0 or NEW.nota > 10)
```
verifica se a nota foi informada e se está fora do intervalo permitido.

Se isso ocorrer:
```sql
raise exception 'NOTA INVALIDA, DIGITE UMA NOTA ENTRE 0 e 10';
```
gera um erro e impede a operação.

`RETURN NEW` permite que a operação continue quando a nota for válida.

### Trigger
```sql
create trigger tg_valida_nota
before insert or update on disciplinas_aluno
for each row 
execute function valida_nota();
```

`BEFORE` executa a validação antes da operação. `INSERT` e `UPDATE` fazem com que a validação ocorra tanto na inserção quanto na alteração de registros. `FOR EACH ROW` aplica a função a cada linha afetada.

### Teste
O comando:
```sql
UPDATE disciplinas_aluno 
SET nota = 11 
WHERE cod_aluno = 2021027 AND cod_discip = 5;
```
deve ser bloqueado porque `11` está fora do intervalo de 0 a 10.

### Observação
O `IS NOT NULL` significa que a função não bloqueia valores `NULL`. Ele apenas evita aplicar a comparação de intervalo quando a nota é nula.

---

## Exercício 2 — Validação de carga horária e professor

### Objetivo
Criar um trigger que garanta que a carga horária seja maior que zero e que o professor informado exista na tabela `professor`.

### Código original
```sql
select * from disciplina;

create or replace function valida_prof() returns trigger as $$
begin
if NEW.carga_hor is null or new.carga_hor <= 0 then
raise exception 'Carga horária deve ser maior que zero';
end if;

if
NEW.cod_prof is not null then
if not exists (select 1 from professor where matricula = NEW.cod_prof) then
raise exception 'Professor com código não registrado';
end if;
end if;

return NEW;

end;
$$
language plpgsql;

create trigger tg_valida_prof before insert or update on disciplina
for each row
execute function valida_prof();

insert into disciplina (cod, nome, sigla, cod_prof, carga_hor) values (16, 'Aula de rir', 'AR', 4, 10);
```

### Explicação

A primeira validação:
```sql
if NEW.carga_hor is null or new.carga_hor <= 0 then
raise exception 'Carga horária deve ser maior que zero';
end if;
```
rejeita carga horária nula, zero ou negativa.

A segunda validação:
```sql
if NEW.cod_prof is not null then
if not exists (select 1 from professor where matricula = NEW.cod_prof) then
raise exception 'Professor com código não registrado';
end if;
end if;
```
só verifica o professor quando `cod_prof` foi informado.

`NOT EXISTS` verifica se não existe um professor cuja matrícula corresponda ao código informado. O `SELECT 1` é usado porque só interessa saber se existe um registro, e não obter seus dados.

Se todas as verificações forem aprovadas:
```sql
return NEW;
```
permite a continuação da operação.

### Teste
No `INSERT`, a carga horária `10` é válida. Já o professor de código `4` precisa existir na tabela `professor`.

- Se `matricula = 4` existir, a inserção pode ocorrer.
- Se não existir, o trigger gera `Professor com código não registrado` e bloqueia o `INSERT`.

### Ideia principal
Este exercício mostra que um trigger também pode consultar outra tabela para garantir a integridade dos dados.

---

## Exercício 3 — Impedir exclusão de registros

### Objetivo
Criar um trigger que impeça a exclusão de registros da tabela `curso`.

### Código original
```sql
create or replace function nao_apaga () returns trigger as $$
begin
raise exception 'Não pode deletar tabela manézão';
return null;
end 
$$
language plpgsql;

create trigger tg_nao_apaga 
before delete on curso
for each row
execute function nao_apaga();

select * from curso;

delete from curso where cod = 4;
```

### Explicação

A função `nao_apaga()` é chamada pelo trigger sempre que houver uma tentativa de exclusão.

O comando:
```sql
raise exception 'Não pode deletar tabela manézão';
```
gera uma exceção e interrompe o `DELETE`.

### Trigger
```sql
create trigger tg_nao_apaga 
before delete on curso
for each row
execute function nao_apaga();
```

- `tg_nao_apaga`: nome do trigger.
- `BEFORE`: executa antes da operação.
- `DELETE`: o trigger é acionado antes de uma exclusão.
- `ON curso`: está associado à tabela `curso`.
- `FOR EACH ROW`: executa para cada registro que seria excluído.
- `EXECUTE FUNCTION nao_apaga()`: chama a função responsável pelo bloqueio.

### Teste
Primeiro:
```sql
select * from curso;
```
visualiza os registros.

Depois:
```sql
delete from curso where cod = 4;
```
tenta excluir o curso de código 4.

Antes da exclusão, o trigger é acionado e o `RAISE EXCEPTION` bloqueia a operação.

### Sobre o `RETURN NULL`
A função possui `return null`, mas a execução é interrompida pelo `RAISE EXCEPTION` antes que esse comando seja alcançado.

Em triggers `BEFORE DELETE`, `RETURN NULL` também pode ser usado para cancelar a operação da linha. Neste exercício, entretanto, o bloqueio ocorre principalmente pela exceção.

---

# Resumo dos conceitos

| Conceito | Função |
|---|---|
| `CREATE OR REPLACE FUNCTION` | Cria ou substitui uma função |
| `RETURNS TRIGGER` | Define uma função para ser usada por um trigger |
| `NEW` | Representa o novo registro/valor em `INSERT` ou `UPDATE` |
| `RAISE EXCEPTION` | Gera um erro e interrompe a operação |
| `CREATE TRIGGER` | Cria um trigger associado a uma tabela |
| `BEFORE` | Executa o trigger antes da operação |
| `INSERT` | Inserção de dados |
| `UPDATE` | Alteração de dados |
| `DELETE` | Exclusão de dados |
| `FOR EACH ROW` | Executa o trigger para cada linha afetada |
| `EXISTS` | Verifica se existe um registro |
| `NOT EXISTS` | Verifica se não existe um registro |
| `RETURN NEW` | Permite que a operação continue com o novo registro |
| `RETURN NULL` | Pode cancelar a operação da linha em um trigger |

---

# Visão geral

Os três exercícios apresentam aplicações diferentes de triggers no PostgreSQL:

1. **Validação de dados:** impedir notas fora do intervalo de 0 a 10.
2. **Validação com outra tabela:** verificar se o professor informado existe.
3. **Bloqueio de operação:** impedir a exclusão de registros da tabela `curso`.

A ideia central é permitir que regras sejam executadas automaticamente pelo banco de dados, garantindo maior **integridade e controle dos dados**.
