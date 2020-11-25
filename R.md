**R** é uma linguagem de programação e um ambiente para computação estatística e visualização com gráficos. É uma linguagem _interpretada_, _procedural_, com _tipagem dinâmica_, que permite programação _orientada a objetos_ e _funcional_. Criada em 1993, foi baseada na versão da linguagem S (desenvolvida desde 1976) utilizada pelo software comercial S-PLUS. A principal implementação é a mantida pelo projeto **GNU R**.

A Fundação R (_R Foundation_) mantém um extenso repositório de pacotes (bibliotecas) para coleta, processamento, análise e visualização de dados e publicação de resultados para as mais diversas áreas do conhecimento. Estão disponíveis na _Comprehensive R Archive Network_ (**CRAN**) e podem ser instalados a partir do próprio interpretador R com o comando `install.packages()`. Parte da variedade de pacotes disponíveis pode ser vista nas [_Task Views_ do CRAN](https://cran.r-project.org/web/views/). Outro projeto importante com grande repositório de pacotes é o [**Bioconductor**](https://www.bioconductor.org/), voltado para bioinformática.

## Linguagem ##

Esta seção lista características particulares da linguagem R para quem possui alguma experiência com outras linguagens como C, Java, [Python](/amphybio/main/wiki/Python) ou mesmo Bash. Para explicações mais completas, veja os tutoriais e livros apontados em Referências.

### Sitaxe básica ###
A sintaxe do R é muito inspirada na da linguagem C, com algumas diferenças importantes:
- Semelhante a C, em R usa-se chaves (`{}`), ponto-e-vírgula (`;`) e quebras de linha para delimitar expressões e blocos de código;
- O operador de atribuição é a "seta para esquerda" (`<-`), mas o símbolo de igual (`=`) também pode ser usado;
- Como em outras linguagens interpretadas, o marcador de comentários é a cerquilha ou "jogo-da-velha" (`#`);
- Além de letras, dígitos e underline (`_`), nomes podem incluir pontos (`.`). Exemplo: `eis_1.Nome__valido`;
- Índices são contados a partir de 1, e não de 0.

Abaixo está um programa completo em R que calcula o enésimo número de Fibonacci de forma recursiva:
```R
#!/usr/bin/Rscript --vanilla
args <- commandArgs(trailingOnly=TRUE)

fib <- function(n) {
    # fib(n): compute the n-th Fibonnaci number.
    if (n < 2) {
        return(n)
    } else {
        return(fib(n - 1) + fib(n - 2))
    }
}

x <- as.integer(args[1])
fib_x <- fib(x)
cat("Fibonacci(", x, ") =", fib_x, "\n")
```

Para testar, basta salvá-lo como o arquivo `fibonacci.R` e executá-lo com o comando **`Rscript`**:

    $ Rscript fibonacci.R 17
    Fibonacci( 17 ) = 1597
    
### Vertores são fundamentais ###
Uma peculiaridade em R é que _não existem variáveis escalares_! **Os objetos mais simples são vetores dos tipos básicos**, ou seja, sequências de valores do mesmo tipo —equivalentes a _arrays_ em C. Os tipos básicos são seis:

`typeof()` | Representa      | Exemplo de valores literais
-----------|-----------------|-------------------
`logical`  | booleano        | `TRUE`, `FALSE`
`integer`  | número inteiro  | `12L`, `-1L`
`double`   | número real     | `12`, `12.0`, `5e-3`, `0.005`
`complex`  | número complexo | `12+0i`, `-4+3i`
`character`| texto           | `'12'`, `"texto"`, `'π ≈ 3.14'`, `""`
`raw`      | byte "nu"       | (não possui)

O que parecem ser valores individuais são na verdade vetores de comprimento 1 "disfarçados". Isso pode ser verificado numa sessão interativa do R:

```R
> print(42)           # O número 1 impresso entre colchetes indica o índice do valor '42' no vetor
 [1] 42
> length("Universe")  # O comprimento se refere ao vetor de strings de texto, não ao texto em si
 [1] 1
> is.vector(FALSE)    # TRUE e FALSE são vetores lógicos com um único elemento, verdadeiro ou falso
 [1] TRUE
```

### Operações e funções vetorizadas ###

A razão para os objetos básicos serem vetores é que, por ser primariamente uma ferramenta para análise de dados, R é uma linguagem **orientada à computação vetorizada**. Essa característica, além de permitir uma implementação eficiente das operações em seu código compilado, lhe dá grande expressividade e concisão. Já existe uma função `var()` que calcula a variância de uma lista de números mas, se não existisse, ela poderia ser definida de forma muito simples:
```R
var <- function(X) sum((X - mean(X))^2) / (length(X) - 1)
```

Aplicar uma operação vetorizada a duas variáveis de mesmo comprimento _n_ significa aplicar o operador entre cada _i_-ésimo elemento da primeira variável e _i_-ésimo elemento da segunda, retornando um vetor com os _n_ resultados da operação:
```R
> (x <- 1:10)
 [1]  1  2  3  4  5  6  7  8  9 10
> (y <- 10:19)
 [1] 10 11 12 13 14 15 16 17 18 19
> x + y
 [1] 11 13 15 17 19 21 23 25 27 29
```
Quando uma das variáveis tem menos elementos, ela é "reciclada" quantas vezes necessário para atingir a extensão da outra e então a operação é aplicada:
```R
> (y <- -1:1)
 [1] -1  0  1
> x*y
 [1]  -1   0   3  -4   0   6  -7   0   9 -10
```
No caso particular em que um dos operandos é uma variável com um único elemento ou um literal, a operação é feita entre esse valor e todos os elementos do outro operando:
```R
> 2**x
 [1]    2    4    8   16   32   64  128  256  512 1024
> x > 7
 [1] FALSE FALSE FALSE FALSE FALSE FALSE FALSE  TRUE  TRUE  TRUE
```
Muitas funções também se aplicam a elementos individuais do argumento ou a pares de elementos dos argumentos, ou computam um resultado sumário de todos os elementos:
```R
> (z <- rnorm(5))
 [1]  0.9737418 -0.8054064 -1.9188114  0.8214147 -1.4301479
> abs(z)
 [1] 0.9737418 0.8054064 1.9188114 0.8214147 1.4301479
> mean(z)
 [1] -0.4718418
> (s1 <- LETTERS[1:5])
 [1] "A" "B" "C" "D" "E"
> (s2 <- letters[1:5])
 [1] "a" "b" "c" "d" "e"
> paste0(s1, s2)
 [1] "Aa" "Bb" "Cc" "Dd" "Ee"
```

### Índices e sequências ###

É possível extrair subconjuntos de objetos como vetores usando o seletor colchete simples (`[]`). Como já ressaltado, **a indexação inicia por 1** e, portanto, o índice do último elemento do vetor `x` é sempre `length(x)`. Os próprios índices são vetores e o R permite muitas formas de indexação. Se o vetor índice é composto por:
- _inteiros positivos_, os elementos nas posições correspondentes são selecionados (um elemento pode ser incluído mais de uma vez);
- _inteiros negativos_, os elementos nas posições correspondentes são **excluídos** do vetor retornado;
- _valores lógicos_ (`TRUE`, `FALSE`), os elementos cujas posições correspondentes são `TRUE` no vetor índice são selecionados;
- _strings de texto_, os elementos cujos nomes correspondem aos elementos do índice são retornados (também, podem ser mais de uma vez).

Seleção | Resultado
-|-
`x[2]` | 2º elemento de `x`
`x[length(x)]` | último elemento de `x`
`x[1:5]` | 5 primeiros elementos de `x`
`x[c(1, 4, 5, 1)]` | vetor com elementos 1, 4, 5 e 1 (repetido)
`x[-1]` | cópia de `x` sem o 1º elemento
`x[-(5:9)]` | todos os elementos de `x` com exceção do 5º ao 9º
`x[c(TRUE, FALSE, TRUE)]` | 1º e 3º elementos de `x` (se `x` tem comprimento 3)
`x[x > 0]` | elementos de `x` com valor positivo (`x > 0` produz um vetor booleano)
`x[c('A', 'E')]` | vetor contendo os 2 elementos cujos nomes em `x` são `'A'` e `'E'`

#### Nomes
Elementos de vetores ou listas, linhas e colunas de tabelas ou matrizes, entre outros, podem receber nomes (rótulos de texto) e ser indexados por eles. Alguns exemplos para vetores:
```R
> names(x) <- LETTERS[x]; x
 A  B  C  D  E  F  G  H  I  J
 1  2  3  4  5  6  7  8  9 10
> x['H']
H
8
> names(x)[1:3] <- c('X', 'Y', 'Z'); x
 X  Y  Z  D  E  F  G  H  I  J
 1  2  3  4  5  6  7  8  9 10
> x[names(x) %in% c('A','E','I','O','U')]
 E  I
 5  9
```

#### Listas – `list`
Listas são como vetores, mas contêm objetos ao invés de valores dos tipos básicos. Os objetos de uma lista podem ser de classes diferentes, e podem até ser outras listas. A sintaxe para manipulação de listas é análoga à para vetores:
```R
> ( a <- list(rnorm(3), FALSE, words=c('spam', 'eggs')) )
[[1]]
[1]  0.28417084  0.20163606 -0.01466291

[[2]]
[1] FALSE

$words
[1] "spam" "eggs"

> a[2:3]
[[1]]
[1] FALSE

$words
[1] "spam" "eggs"

> a[-length(a)]
[[1]]
[1]  0.28417084  0.20163606 -0.01466291

[[2]]
[1] FALSE
```
Note que **o seletor colchete simples (`[]`) sempre produz uma lista** para objetos da classe `list`. Para extrair um _elemento_ de uma lista use o seletor colchete duplo (`[[]]`):
```R
> print(a[1]); class(a[1])
[[1]]
[1]  0.28417084  0.20163606 -0.01466291

[1] "list"
> print(a[[1]]); class(a[[1]])
[1]  0.28417084  0.20163606 -0.01466291
[1] "numeric"
> a[['words']][1]
[1] "spam"
```
Listas também permitem indexação por nome com o seletor especial cifrão (`$`), em que o nome do elemento é escrito sem aspas (se for um nome de variável válido):
```R
> a$words
[1] "spam" "eggs"
> a$words[1] <- 'ham'; a$words
[1] "ham"  "eggs"
> a$fourth_element <- "Some new content for an old list."
```

#### Tabelas – `data.frame`

#### Outros objetos n-dimensionais

#### `NA`, `NaN`, `NULL`, `missing()`






