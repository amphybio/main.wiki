[Referências](#referências) | [Glossário](#glossário)

**Python** é uma linguagem de programação _dinâmica_, _orientada a objetos_ e _interpretada_, criada por Guido van Rossum em 1989. Graças à sua facilidade de aprendizado e implementação em C (assim como o R), se popularizou na academia para computação numérica com alta abstração e desempenho razoável.

# Referências

Documentação oficial: https://docs.python.org

Livro excelente: https://introcs.cs.princeton.edu/python
> a textbook for a first course in computer science for the next generation of scientists and engineers

Outras referências:
* https://opentechschool.github.io/python-beginners/en
* https://docs.python-guide.org
* https://diveinto.org/python3/table-of-contents.html
* https://en.wikibooks.org/wiki/Python_Programming
* https://web.archive.org/web/20170808170649/stackoverflow.com/documentation/python/topics
misturam
Referências em português: https://wiki.python.org/moin/PortugueseLanguage

# Glossário
* **Python**: a linguagem de programação, que tem diversas _implementações_. Por exemplo, o Jython é uma implementação que roda código Python em máquinas virtuais de Java. `python` também o nome do interpretador executável.
* **Python 3**: a versão atual ~e provavelmente a última~ da linguagem —a versão 2 ainda é razoavelmente usada na computação científica, também é a versão padrão em muitos sistemas operacionais, mas perderá o suporte oficial no final de 2019.
* **CPython**: a implementação _de referência_ da linguagem Python (na linguagem [[C]]), mantida pelo próprio criador Guido van Rossum. É a mais usada (é o programa executado quando se chama `python` no terminal).
* **Cython**: é uma extensão da linguagem Python que permite integração fácil de código em C e assembly.
* **IPython**: um interpretador (interativo) _turbinado_ de Python, pode ser usado no terminal.
* **Jupyter (Lab)**: antigo IPython Notebook, permite a criação e execução de notebooks interativos que intercalam blocos de código com a saída produzida por eles, além de texto, expressões matemáticas, gráficos, etc.
* **Spyder**: uma IDE para Python que usa o IPython como console interativo, análoga ao RStudio para [[R]].
* **SciPy**: pacote com a principal coleção de bibliotecas científicas para Python, como Numpy, SymPy, matplotlib e muitas outras.
* **NumPy**: biblioteca numérica para Python, com tipos básicos (ex.: `array`) e funções otimizadas para computação _numérica_.
* **SymPy**: biblioteca matemática para computação _simbólica_, funciona como um CAS (_computer algebra system_) completo.
* **PyPI**: o repositório de software código aberto do Python (de onde vêm os pacotes da Anaconda, abaixo).
* **pip**: o gerenciador de pacotes padrão do Python, que instala a partir do código fonte quando há (sub)módulos em linguagens compiladas —necessário para instalar módulos não disponíveis por outros gerenciadores de pacotes.
* **Anaconda**: uma "distribuição" de Python que vem com muito dos intens acima inclusos.
* **conda**: o gerenciador de pacotes da Anaconda, que permite instalar módulos pré-compilados, mesmo no Windows (similar ao `apt` do Debian), e também ajuda a criar e a usar "_virtual environments_".