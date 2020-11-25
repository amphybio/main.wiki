**R** é uma linguagem de programação e um ambiente para computação estatística e visualização com gráficos. É uma linguagem _interpretada_, _procedural_, com _tipagem dinâmica_, que permite programação _orientada a objetos_ e _funcional_. Criada em 1993, foi baseada na versão da linguagem S (desenvolvida desde 1976) utilizada pelo software comercial S-PLUS. A principal implementação é a mantida pelo projeto **GNU R**.

A Fundação R (_R Foundation_) mantém um extenso repositório de pacotes (bibliotecas) para coleta, processamento, análise e visualização de dados e publicação de resultados para as mais diversas áreas do conhecimento. Estão disponíveis na _Comprehensive R Archive Network_ (**CRAN**) e podem ser instalados a partir do próprio interpretador R com o comando `install.packages()`. Parte da variedade de pacotes disponíveis pode ser vista nas [_Task Views_ do CRAN](https://cran.r-project.org/web/views/). Outro projeto importante com grande repositório de pacotes é o [**Bioconductor**](https://www.bioconductor.org/), voltado para bioinformática.

## Linguagem ##

Esta seção lista características particulares da linguagem R para quem já tem alguma experiência com outras linguagens como C, Java, [[Python]] ou mesmo Bash. Para explicações mais completas, veja os tutoriais e livros apontados em Referências.

#### Sitaxe básica
A sintaxe do R é muito inspirada na da linguagem C, com algumas diferenças importantes:
- Usa chaves (`{}`), ponto-e-vírgula (`;`) e quebras de linha para delimitar expressões e blocos de código;
- O operador de atribuição é a "seta para esquerda" (`<-`), mas o símbolo de igual (`=`) também é válido;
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

#### Tudo são vetores
Ao contrário do que pode parecer, não existem valores individuais em R! **Os objetos mais simples são vetores dos tipos básicos.**












