## Python

A função seguinte calcula a média de uma lista de notas ou devolve `None` se a lista estiver vazia.

```python
def media_notas(notas):
    if not notas:
        return None
    return sum(notas) / len(notas)
```

## SQL

A consulta seguinte devolve o nome e a nota final dos alunos de uma turma com nota igual ou superior a 10, ordenados de forma decrescente pela nota.

```sql
SELECT nome, nota_final
FROM alunos
WHERE turma = '10.ºA' AND nota_final >= 10
ORDER BY nota_final DESC;
```

## Bash

Os comandos seguintes criam a pasta `projeto/docs`, entram nesse diretório e listam o respetivo conteúdo.

```bash
mkdir -p projeto/docs
cd projeto/docs
ls -la
```
