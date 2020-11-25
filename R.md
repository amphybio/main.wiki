**R** é uma linguagem de programação e um ambiente para computação estatística e visualização com gráficos. É uma linguagem _interpretada_, _procedural_, com _tipagem dinâmica_, que permite programação _orientada a objetos_ e _funcional_. Criada em 1993, foi baseada na versão da linguagem S (desenvolvida desde 1976) utilizada pelo software comercial S-PLUS. A principal implementação é a mantida pelo projeto **GNU R**.

A Fundação R (_R Foundation_) mantém um extenso repositório de pacotes (bibliotecas) para coleta, processamento, análise e visualização de dados e publicação de resultados para as mais diversas áreas do conhecimento. Estão disponíveis na _Comprehensive R Archive Network_ (**CRAN**) e podem ser instalados a partir do próprio interpretador R com o comando `install.packages()`. Parte da variedade de pacotes disponíveis pode ser vista nas [_Task Views_ do CRAN](https://cran.r-project.org/web/views/). Outro projeto importante com grande repositório de pacotes é o [**Bioconductor**](https://www.bioconductor.org/), voltado para bioinformática.

## Linguagem ##

Esta seção lista características particulares da linguagem R para quem possui alguma experiência com outras linguagens como C, Java, [Python](/amphybio/main/wiki/Python) ou mesmo Bash. Para explicações mais completas, veja os tutoriais e livros apontados em Referências.

#### Sitaxe básica
A sintaxe do R é muito inspirada na da linguagem C, com algumas diferenças importantes:
- Semelhante a C, em R usa-se chaves (`{}`), ponto-e-vírgula (`;`) e quebras de linha para delimitar expressões e blocos de código;
- O operador de atribuição é a "seta para esquerda" (`<-`), mas o símbolo de igual (`=`) também pode ser usado;
- Como em outras linguagens interpretadas, o marcador de comentários é a cerquilha ou "jogo-da-velha" (`#`);
- Além de letras, dígitos e underline (`_`), nomes podem incluir pontos (`.`). Exemplo: `Eis_1_nome.valido...` —note que os três pontos no final fazem parte do nome, não são reticências;
- Índices são contados a partir de 1, e não de 0.

Exemplo de programa completo em R que calcula o enésimo número de Fibonacci de forma recursiva:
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

Para testar, basta salvá-lo como o arquivo `fibonacci.R` e executá-lo com o comando `Rscript`:

    $ Rscript fibonacci.R 17
    Fibonacci( 17 ) = 1597
    
#### Vertores são fundamentais
Uma peculiaridade em R é que _não existem variáveis escalares_! **Os objetos mais simples são vetores dos tipos básicos**, ou seja, sequências de valores do mesmo tipo —equivalentes a _arrays_ em C. Os tipos básicos são seis:

`typeof()` | Representa      | Exemplo de valores literais
-----------|-----------------|-------------------
`logical`  | booleano        | `TRUE`, `FALSE`
`integer`  | número inteiro  | `12L`, `-1L`
`double`   | número real     | `12`, `12.0`, `5e-3`, `0.005`
`complex`  | número complexo | `12+0i`, `-4+3i`
`character`| texto           | `'12'`, `"texto"`, `'π ≈ 3.14'`, `""`
`raw`      | byte "nu"       | (não possui)

O que parecem ser valores individuais são na verdade vetores de comprimento 1 "disfarçados". Isso pode ser verificado facilmente numa sessão interativa do R:

```R
> print(17)           # O número 1 impresso entre colchetes indica o índice do valor '17' no vetor
[1] 17
> length("Universe")  # O comprimento se refere ao vetor de strings de texto, não ao texto em si
[1] 1
> is.vector(FALSE)    # TRUE e FALSE são vetores lógicos com um único elemento, verdadeiro ou falso
[1] TRUE
```

#### Operações e funções vetorizadas

#### Índices e sequências

#### Listas – `list`

#### Tabelas – `data.frame`

#### Outros objetos n-dimensionais

#### `NA`, `NaN`, `NULL`, `missing()`






