# Módulo 08 — Python: Tratamento de Erros

Notas e aprendizados do caderno de exercícios `Python_M8_support material08_exercise.ipynb`.

---

## Objetivo do módulo

Entender a diferença entre **erros de sintaxe** e **erros em tempo de execução**, identificar suas causas e aplicar estratégias para corrigi-los ou tratá-los sem interromper a execução do programa.

---

## Tipos de erro

| Tipo | Quando ocorre | Exemplo |
|------|---------------|---------|
| **Sintaxe** | Antes da execução; o Python não consegue interpretar o código | Aspas inconsistentes, parâmetros mal declarados |
| **Tempo de execução** | Durante a execução; a sintaxe está correta, mas algo falha na prática | `ValueError` ao converter `"4151.0"` para `float` |

Erros de sintaxe são detectados pelo interpretador e impedem que o programa rode. Erros em tempo de execução exigem tratamento com estruturas como `try/except` (em Python, o equivalente ao *try-catch* de outras linguagens).

---

## Exercício 1 — Erros de sintaxe

### Laços de repetição

**Problema:** aspas misturadas no f-string (`'...{valor}."`).

**Correção:** usar o mesmo delimitador de abertura e fechamento da string.

```python
print(f'Para o documento {chave}, o valor do escore de crédito é {valor}.')
```

**Aprendizado:** f-strings exigem consistência nas aspas. Um caractere errado no fechamento gera `SyntaxError` antes de qualquer linha ser executada.

---

### Funções

**Problema:** anotação de retorno inválida (`--> float`).

**Correção:** usar a sintaxe correta de type hint com uma seta (`->`).

```python
def pi() -> float:
    return 3.14159265359
```

**Aprendizado:** type hints em Python usam `->` para indicar o tipo de retorno, não `-->`.

---

### Programação funcional

**Problema:** lambda incompleta — string não fechada e expressão inválida.

**Correção:**

```python
provedor_da_google = lambda email: 'gmail' in email
```

**Aprendizado:** lambdas são funções anônimas de uma única expressão. A expressão `'gmail' in email` retorna um booleano, ideal para uso com `filter()`.

---

### Programação orientada a objetos

**Problemas:**
- vírgula ausente após `self` no construtor;
- nome de argumento incorreto na instanciação (`document` em vez de `documento`).

**Correção:**

```python
def __init__(self, nome: str, idade: int, documento: str):
    ...

andre = Pessoa(nome="Andre", idade=30, documento="123")
```

**Aprendizado:** métodos de instância sempre recebem `self` como primeiro parâmetro, separado por vírgula. Nomes de argumentos devem coincidir exatamente com os definidos no construtor.

---

## Exercício 2 — Erros em tempo de execução

### Contexto

O arquivo `credito.csv` contém dados de empréstimos por vendedor. O código lê o CSV linha a linha, converte os valores e calcula o total emprestado (`valor × quantidade`).

### Causa do erro

A linha do vendedor `214946` possui o valor entre aspas no CSV:

```
214946,"4151.0",18,20161208
```

Ao fazer `split(',')`, o campo vira a string `"4151.0"` (com aspas literais). A chamada `float('"4151.0"')` dispara `ValueError`.

### Solução com `try/except`

```python
try:
    linha_emprestimo['valor_emprestimos'] = float(linha_elementos[1])
    ...
except ValueError:
    linha_emprestimo['valor_emprestimos'] = float(linha_elementos[1].strip('"'))
    ...
```

**Aprendizado:**
- Dados reais frequentemente vêm com inconsistências de formatação.
- `try/except` permite tratar casos excepcionais sem alterar a fonte de dados.
- `.strip('"')` remove aspas antes da conversão, recuperando o valor numérico.
- O bloco `except` deve tratar o erro de forma útil — ignorar a linha com `pass` faria o vendedor `214946` desaparecer do resultado.

### Resultado esperado

```
{'104271': 448.0}
{'21476': 2480.1000000000004}
{'87440': 940.8000000000001}
{'15980': 4848.0}
{'215906': 11060.0}
{'33696': 5542.6}
{'33893': 6720.0}
{'214946': 74718.0}
{'123974': 4043.9}
{'225870': 8078.0}
```

---

## Principais takeaways

1. **Leia a mensagem de erro.** Ela indica o tipo (`SyntaxError`, `ValueError`) e a linha onde o problema ocorreu.
2. **Sintaxe primeiro, lógica depois.** Corrija erros de sintaxe antes de testar o comportamento do programa.
3. **Dados externos são imprevisíveis.** Sempre considere tratamento de exceções ao ler arquivos, APIs ou entrada do usuário.
4. **Em Python, use `try/except`**, não `try/catch` — a terminologia muda, mas o conceito é o mesmo.
5. **Não altere a fonte de dados quando o exercício pede tratamento no código.** A solução correta está na camada de leitura/processamento, não na edição do CSV.

---

## Arquivos do módulo

| Arquivo | Descrição |
|---------|-----------|
| `Python_M8_support material08_exercise.ipynb` | Caderno de exercícios com soluções aplicadas |
| `credito.csv` | Dados de empréstimos (gerado ao executar o notebook) |

---

## Como executar

1. Abra o notebook `Python_M8_support material08_exercise.ipynb`.
2. Execute as células na ordem, começando pela que gera o `credito.csv`.
3. Verifique os outputs de cada seção para confirmar que os erros foram corrigidos e o total por vendedor foi calculado corretamente.
