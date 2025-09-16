## Módulo Python para Web

Este documento visa registrar o conteúdo usado para ministrar o curso de Python do Núcleo de Tecnologia do MTST no EMEF Zulmira.
Este módulo foi ministrado como a quarta etapa do curso, tendo já ministrado:
- Módulo I: Blockly Games e App Inventor
- Módulo II: Pensamento computacional com Bipes
- Módulo III: Eletrônica Digital com Bipes e Python
- Módulo IV: Python para web

## Aula 1 - Relembrando condicional

O objetivo desta aula é reforçar/relembrar o uso de lógica condicional no python: `if/else/elif`.

#### Tá frio ou calor?

Peça para que os alunos pensem a partir de qual temperatura eles acham frio ou calor. Após a discussão, peça para que eles implementem um programa que armazene a temperatura atual, e a partir de suas conclusões, imprima na tela se está frio ou se está calor.

Exemplo de código abaixo:
```python
temperatura_atual = 19
if temperatura_atual < 20:
   print("esta frio")
elif temperatura_atual > 20:
   print("esta calor)"
```
Provavelmente eles chegarão em um código parecido com o descrito acima, porém este código utiliza apenas os operadores de `<` e `>` e não `<=` e `>=`, dessa forma, o programa não funcionaria para os limites exatos! No caso do código acima, por exemplo, se a
`temperatura_atual` for `20`, o código não entrará em nenhuma das condições e não imprimirá nada na tela.

Antes de explicar isso para os alunos, observe se este caso também ocorreu para alguns deles. Se sim, peça que mudem a `tempera_atual` para o valor que apresenta este problema e dê um tempo para que eles próprios cheguem na correção. Caso eles não consigam,
apresente a solução explicando sobre os operadores de `<=` e `>=`.

Exemplo de código corrigido abaixo:
```python
temperatura_atual = 19
if temperatura_atual <= 20:
   print("esta frio")
elif temperatura_atual > 20:
   print("esta calor)"
```

#### E o clima ameno?

Provoque os alunos em relação aos limites escolhidos, no exemplo acima com limite de 20 graus, por exemplo: Será se 21, 22 realmente está calor? ou está um clima ameno/agradável?
Peça para que ajustem o programa para imprimir na tela também quando o clima está ameno.

Exemplo de código corrigido abaixo:
```python
temperatura_atual = 19
if temperatura_atual < 20:
   print("esta frio")
elif temperatura_atual >= 20 and temperatura_atual <= 25:
   print("ameno"
elif temperatura_atual > 25:
   print("esta calor)"
```

## Aula 2 - Relembrando repetição

O objetivo desta aula é relembrar o uso do `for` e de algumas funções de manipualão de `strings`.

Peça que os alunos criem uma lista com os nomes de todos os estudantes na sala, e então, imprimam na tela apenas nomes que comecem com uma determinada letra (ex: 'R'):
```python
alunos = ['Roberta', 'Bruno', 'Ariel', 'Ricardo', 'Taís']
for aluno in alunos:
  if aluno.startswith('R'):
    print(aluno)
```
> [!NOTE] 
> Chame a atenção para o `case-sensitive` do python, isto é, se buscarem por 'R' maiúsculo e a lista está escrita com a primeira letra minúscula, não funciona!

Agora peça para que criem uma lista com os dias da semana, e imprimam na tela apenas os dias que contenham a letra `A`. Devem aparecer todos exceto **domingo**.
```python
dias = ['segunda', 'terça', 'quarta', 'quinta', 'sexta', 'sábado', 'domingo, ]
for dia in dias:
  if 'a' in dia:
    print(dia)
```
> [!NOTE] 
> Chame atenção para os acentos! No python `c` != `ç` e `a` != `á`, se removermos o `a` do `sábado` (`sábdo`), ele não seria mais impresso na tela!

## Aula 3 - Relembrando input

O objetivo desta aula é relembrar como obter informações do usuário através do `input` do python e continuar explorando manipulação de strings.

Peça que os alunos perguntem ao usuário qual estado ele nasceu, e então, mostre na tela qual a sua **naturalidade**, por exemplo: se o usuário nasceu no Rio de Janeiro, sua naturalidade é **carioca**.

```python
estado_de_nascimento = input("Qual estado você nasceu?")
if estado_de_nascimento == "rio de janeiro":
  print("você é carioca")
elif estado_de_nascimento == "sao paulo":
  print("você é paulista")
```

Chame atenção novamente para o `case-sensitive`, peça para que eles executem o programa com você como usuário e digite variações das palavras (ex: são paulo com acento, Rio de janeiro com apenas o R maiúsculo e etc).
Mostre como é possível usar as funções `lower()` ou `upper()` para resolver este problema, bem como o operador `or`:

```python
estado_de_nascimento = input("Qual estado você nasceu?")
estado_de_nascimento_minusculo = lower(estado_de_nascimento)
if estado_de_nasccimento_minusculo == "rio de janeiro":
  print("você é carioca")
elif estado_de_nascimento_minusculo == "sao paulo" or estado_de_nascimento_minusculo == "são paulo":
  print("você é paulista")
```

## Aula 4 - Introduzindo dicionários

Comece explicando que é possível fazer o exercício da aula anterior sem a utilização de `if/else` através de dicionários.
Explique a sintaxe, reforçando que são usadas **chaves** (não parentereses e nem colchetes!), que cada dupla tem uma chave que mapeia o seu valor usando dois pontos (`:`) e cada par é separado por vírgula (`,`).
Para o exercício da aula anterior teríamos:
```python
naturalidades = {"rio de janeiro": "carioca", "sao paulo": "paulista"}
```
Explique como é acessado um valor no dicionário, e peça para que eles reproduzam em suas máquinas, acessando diferentes valores:
```python
naturalidades = {"rio de janeiro": "carioca", "sao paulo": "paulista"}
print(naturalidades["rio de janeiro"])
```
Agora, mostre como refazer o exercício da aula anterior utilizando o dicionário:
```python
naturalidades = {"rio de janeiro": "carioca", "sao paulo": "paulista"}

estado_de_nascimento = input("Qual estado você nasceu?")
estado_de_nascimento_minusculo = lower(estado_de_nascimento)
print(f"você é {naturalidades[estado_de_nascimento_minusculo]}")
```
> [!NOTE] 
> Como curiosidade, é possível mostrar que também é possível resolver o problema de diferentes tipos de digitação (ex: `são paulo` e `sao paulo`), mapeando diferentes chaves para um mesmo valor:
> ```python
> naturalidades = {"rio de janeiro": "carioca", "sao paulo": "paulista", "são paulo": "paulista"}
> ```
#### Aplicando o conceito

Agora, peça para que eles criem um programa perguntando o usuário qual o seu DDD, e de acordo com a resposta imprima na tela de qual estado ele é (ex: 61 -> você é de Brasília, 11 -> você é de São Paulo).

Exemplo de código abaixo:
```python
ddds = {"61": "Brasília", "11": "São Paulo"}

ddd_do_usuario = input("Qual seu DDD?")
print(f"você é de {ddds[ddd_do_usuario]}") #explique como usar f strings
```

Como bônus, provoque os alunos comentando sobre sistemas reais: geralmente informamos o nosso número de telefone completo, e não apenas o DDD! Como podemos evoluir o código para funcionar recebendo o número inteiro do usuário?
Exemplo de código abaixo:
```python
ddds = {"61": "Brasília", "11": "São Paulo"}

numero_do_usuario = input("Qual seu número de telefone?")
ddd_do_numero = numero_do_usuario[:2]
print(f"você é de {ddds[ddd_do_numero]}")
```

## Aula 5 - Cadastrando dados em um dicionário

Na aula anterior foi explorada a utilização de um dicionário já populado com os dados. O objetivo desta aula é explorar a adição de dados no dicionário dinamicamente.
Para isto, explore o seguinte exercício junto com os alunos: Vamos criar juntos um programa para cadastrar o nome e a idade dos alunos da sala!

Comece explicando como é feita a criação de um dicionário vazio:
```python
nome_idade = {}
```

Em seguida, explique como é feita a adição de um novo dado em um dicionário, onde a sintaxe será sempre `dicionario[<chave>]=<valor>`, exemplo:
```python
nome_idade = {}
nome_idade["Joyce"] = 15
print(nome_idade)
```

Mostre através do `print` do dicionário que o valor foi armazenado nele.

Porém não queremos escrever todos os nomes dos alunos um por um, e se chegar um aluno novo?
Então vamos perguntar ao usuário seu nome e sua idade, e cadastrar dinamicamente no dicionário.

```python
nome_idade = {}

nome = input("Qual o nome a ser cadastrado?")
idade = input("Qual a idade?")
nome_idade[nome] = idade

print(nome_idade)
```

Peça que eles reproduzam o código em suas máquinas e tentem cadastrar alguns nomes. Chame atenção pro fato de que toda vez que rodamos o programa, o dicionário cadastra apenas o nome e idade inseridos naquela execução, quando o ideal seria
que ele acumulasse todos os nomes cadastrados! Mostre como isso pode ser resolvido utilizando **laços de repetição**:

```python
nome_idade = {}
while True:
  nome = input("Qual o nome a ser cadastrado?")
  idade = input("Qual a idade?")
  nome_idade[nome] = idade
  
  print(nome_idade)
```

Peça para que os alunos também ajustem o código em suas máquinas para acumular os dados no dicionário.

## Aula 6 - Exibindo valores de um dicionário

O objetivo desta aula é introduzir como acessar valores de um dicionário através da função `.items()`.

Comece explicando que iremos evoluir o programa da aula anterior para mostrar todos os dados cadastrados. Para isso utilizaremos a função `.items()`.
Explique a sua sintaxe, reforçando que ela retorna sempre a chave e o valor de cada item:

```python
nome_idade = {"Joyce":"15", "Daniel":"14"}
for nome, idade in nome_idade.items():
  print(f"{nome} tem {idade} anos)
```

Peça que eles evoluam o código da aula anterior para, ao final, mostrar os dados da pessoa cadastrada no formato acima (Fulano tem X anos). Mas antes, chame atenção para um ponto: 
Nosso programa atualmente não tem condição de parada! Então como mostrar os dados ao final, se ele não tem fim? Pergunte se alguém tem alguma sugestão ou ideia de como isso pode ser ajustado.
Se não há sugestões, uma possível solução é **perguntar ao usuário quantos nomes ele quer cadastrar**:

```python
nome_idade = {}
numero_de_cadastros = int(input("Quantos cadastros você quer fazer?"))
for cadastro in range(numero_de_cadastros):
  nome = input("Qual o nome a ser cadastrado?")
  idade = input("Qual a idade?")
  nome_idade[nome] = idade
  
for nome, idade in nome_idade.items():
  print(f"{nome} tem {idade} anos)
```

Mostre que é possível fazer tanto com `for`, quanto com `while`:

```python
nome_idade = {}
numero_de_cadastros = int(input("Quantos cadastros você quer fazer?"))
contador = 0
while contador < numero_de_cadastros
  nome = input("Qual o nome a ser cadastrado?")
  idade = input("Qual a idade?")
  nome_idade[nome] = idade
  contador += contador
  
for nome, idade in nome_idade.items():
  print(f"{nome} tem {idade} anos)
```
> [!NOTE] 
> Reforce o fato do input precisar ser convertido para `int` nesse caso, pois teamos trabalhando com um número (fazendo comparação de menor/maior, gerando um range), e não um texto.

Peça para que eles reproduzam em suas máquinas escolhendo a versão com `for` ou `while`.

## Aula 7 - Atualizando valores em um dicionário

Nesta aula, o programa será evoluído para também permitir que o usuário edite a idade de uma pessoa.

Comece levantando o seguinte problema: E se alguém faz aniversário? Como podemos mudar a idade da pessoa no nosso dicionário?
Explique que a sintaxe para alteração de um dado é a mesma sintaxe da criação:
```python
nome_idade = {}
nome_idade["Joyce"] = 15
print(nome_idade)

nome_idade["Joyce"] = 16
print(nome_idade)
```

Mostre através dos `prints` que o valor será atualizado no dicionário.

Porém, para evoluir nosso programa para suportar edição, vamos ter que saber se o usuário quer fazer um cadastro ou uma alteração. Pergunte se alguém tem alguma sugestão ou ideia de como isso pode ser ajustado.
Se não há sugestões, uma possível solução é **perguntar ao usuário qual operação ele quer fazer**:
```python
nome_idade = {}
operacao = int(input("Digite 1 para cadastrar ou 2 para editar"))
numero_de_cadastros = int(input("Quantos cadastros você quer fazer?"))
for cadastro in range(numero_de_cadastros):
  nome = input("Qual o nome a ser cadastrado?")
  idade = input("Qual a idade?")
  nome_idade[nome] = idade
  
for nome, idade in nome_idade.items():
  print(f"{nome} tem {idade} anos)
```

Agora a variável `operacao` vai ter o valor 1, caso o usuário queria cadastrar, e 2 caso ele queira editar. Com isso, podemos usar a lógica condicional para ajustar nosso código. (Dê alguns minutos para que os alunos pensem como)

```python
nome_idade = {}
operacao = int(input("Digite 1 para cadastrar ou 2 para editar"))
if operacao == 1:
  numero_de_cadastros = int(input("Quantos cadastros você quer fazer?"))
  for cadastro in range(numero_de_cadastros):
    nome = input("Qual o nome a ser cadastrado?")
    idade = input("Qual a idade?")
    nome_idade[nome] = idade
    
  for nome, idade in nome_idade.items():
    print(f"{nome} tem {idade} anos)
elif operacao == 2:
```

Agora é preciso implementar a lógica de edição. Precisamos perguntar ao usuário qual o nome da pessoa que ele quer editar, e qual o novo valor da idade, e então, atualizar estes valores no dicionário.
```python
nome_idade = {}
operacao = int(input("Digite 1 para cadastrar ou 2 para editar"))
if operacao == 1:
  numero_de_cadastros = int(input("Quantos cadastros você quer fazer?"))
  for cadastro in range(numero_de_cadastros):
    nome = input("Qual o nome a ser cadastrado?")
    idade = input("Qual a idade?")
    nome_idade[nome] = idade
    
  for nome, idade in nome_idade.items():
    print(f"{nome} tem {idade} anos)
elif operacao == 2:
  nome = input("Qual o nome a ser editado?")
  idade = input("Qual a idade?")
  nome_idade[nome] = idade

  for nome, idade in nome_idade.items():
    print(f"{nome} tem {idade} anos)
```

Peça para que eles reproduzam em suas máquinas.

## Aula 8 - Inserindo funções

Comece chamando atenção para o fato de que o código para cadastro e o código para edição são idênticos, com diferença apenas na frase do input, uma é "Qual o nome a ser cadastrado?" e outra é "Qual o nome a ser editado?"!
Contextualize que é para evitar este tipo de duplicação que existem as funções. Para resolver este problema, mostre a criação de uma função:

```python
def salva_ou_atualiza(operacao)
    nome = input("Qual o nome a ser {operacao}?")
    idade = input("Qual a idade?")
    nome_idade[nome] = idade
```
Mostre como o código poderia ser atualizado para usar a função:
```python
nome_idade = {}
operacao = int(input("Digite 1 para cadastrar ou 2 para editar"))
if operacao == 1:
  numero_de_cadastros = int(input("Quantos cadastros você quer fazer?"))
  for cadastro in range(numero_de_cadastros):
    salva_ou_atualiza("cadastrado")
    
  for nome, idade in nome_idade.items():
    print(f"{nome} tem {idade} anos)
elif operacao == 2:
  salva_ou_atualiza("editado")

  for nome, idade in nome_idade.items():
    print(f"{nome} tem {idade} anos)
```

Peça para que os alunos reproduzam em suas máquinas. 

Peça para que eles observem se há outras partes do código que se repetem, e caso haja, usem função para evitar a duplicidade:

```python
def mostra_dados():
  for nome, idade in nome_idade.items():
    print(f"{nome} tem {idade} anos)

nome_idade = {}
operacao = int(input("Digite 1 para cadastrar ou 2 para editar"))
if operacao == 1:
  numero_de_cadastros = int(input("Quantos cadastros você quer fazer?"))
  for cadastro in range(numero_de_cadastros):
    salva_ou_atualiza("cadastrado")
  mostra_dados()
elif operacao == 2:
  salva_ou_atualiza("editado")
  mostra_dados()
```

