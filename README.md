# Estudo de Java: cálculo da média de preços

Exercício de **Java** executado no terminal. O programa lê uma quantidade de produtos, guarda nome e preço de cada um em um vetor de objetos, soma os preços e mostra o preço médio.

## O que o programa faz

1. Pergunta quantos produtos serão cadastrados.
2. Para cada produto, lê o nome (linha inteira) e o preço.
3. Soma os preços e divide pela quantidade.
4. Mostra o resultado com duas casas decimais, no formato `average price = 12.50`.

## Estrutura

```text
java6/src/
├── App.java             # leitura dos dados e cálculo da média
└── entities/
    └── produt.java      # classe do produto (nome e preço, com getters e setters)
```

## Como executar

Com o JDK instalado, a partir da raiz do repositório:

```bash
cd java6/src
javac -d ../bin entities/produt.java App.java
java -cp ../bin App
```

Estes comandos foram inferidos da estrutura de arquivos (a classe `produt` está no pacote `entities`); não foram executados.

## Conceitos praticados

Classes e objetos, encapsulamento (atributos privados com getters e setters), pacotes, vetor de objetos, `Scanner` (`nextInt`, `nextLine`, `nextDouble`), laço `for` e `printf`.

## Limitações

- O programa imprime `ola` ao iniciar e não mostra mensagem pedindo cada dado.
- Não há validação: se a quantidade for 0, o resultado da divisão é `NaN`; texto onde se espera número encerra o programa com exceção.
- O nome da classe (`produt`) está em minúscula e abreviado, fora da convenção Java.
- Há arquivos `.class` versionados no repositório.
- O código foi lido, mas não compilado nem executado.
