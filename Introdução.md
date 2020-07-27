## Introdução

Um **algoritmo** é uma lista passo a passo de instruções que, se seguidas exatamente, resolverão o problema em consideração.

Nosso objetivo na programação é **resolver um problema e desenvolver um algoritmo que possa servir como uma solução geral**. Quando tivermos essa solução, podemos expressá-la como um **programa** e usar nosso computador para automatizar a execução. Esses programas são escritos em **linguagens de programação**. 

As linguagem de programação são **linguagens formais** as quais possuem restrições que, permitem que sejam removidas ambiguidades e as redundâncias comuns às linguagens naturais.

Cada linguagem tem suas particularidades, porém, neste curso, usaremos a linguagem de programação **Python** em sua versão 3.

Um **programa** é uma sequência de instruções que especifica como executar algo, que pode ser tão complexo quanto renderizar uma página html em um navegador da Web ou codificar um vídeo e transmiti-lo pela rede, ou algo simples como procurar e substituir texto em um documento.

Os detalhes são diferentes em cada linguagem, mas algumas instruções básicas aparecem em praticamente todas elas:

**entrada (input)**: Obter dados do teclado, de um arquivo ou de outro dispositivo.

**resultado (output)**: Exibir dados na tela ou enviar dados para um arquivo ou outro dispositivo.

**matemática e lógica**: Executar operações matemáticas básicas como adição e multiplicação e operações lógicas como e, ou, e não.

**Execução condicional**: Verificar certas condições e execute a sequência apropriada de instruções.

**Execução de repetição**: Executar algumas ações repetidamente, geralmente com algumas variações.

Acredite ou não, isso é tudo que existe. Todo programa que você já usou, por mais complicado que seja, é composto de instruções que se parecem mais ou menos com isso. Assim, podemos descrever a **programação como o processo de dividir uma tarefa grande e complexa em subtarefas cada vez menores, até que as subtarefas sejam simples o suficiente para serem executadas com seqüências dessas instruções básicas**.

Exemplos: 

```
grocery_item = ""
while grocery_item != "done":
    grocery_item = input("Please write down an item to add to your grocery list. When you are done writing the list simply type: done")
    print(grocery_item)
```

```
grocery_item = ""
grocery_list = []
while grocery_item != "done":
    grocery_item = input("Please write down an item to add to your grocery list. When you are done writing the list then simply type: done")
    if grocery_item == 'done':
        continue
    else:
        print("adding the item to the list")
        grocery_list.append(grocery_item)
print("Here is our grocery list:")
print(grocery_list)
```

## Dicas de estudo

- **Procure prever o efeito de executar um trecho de código antes de realmente executar o programa**. Isso irá te ajudar a entender o processo e checar o seu entendimento. Além de ser especialmente útil quando os algoritmos ficarem mais complexos.
- Para verificar seu entendimento sobre o estado das variáveis antes da execução do seu código, **adicione instruções de impressão de diagnóstico que imprimam os tipos e valores de variáveis**. 
- À medida que os programas se tornam maiores e mais complicados, eles ficam mais difíceis de ler. Linguagens formais são densas, e muitas vezes é difícil olhar para um pedaço de código e descobrir o que está fazendo ou por quê. Por esse motivo, **é uma boa ideia adicionar notas aos seus programas para explicar em linguagem natural o que o programa está fazendo**. Essas notas são chamadas de **comentários**.