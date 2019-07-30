**Contents:** [Installation](#installation), [Usage](#usage), [Output](#output), [Resources](#resources), [References](#references)
***
`gnuplot` is an open source command-line program that can generate high quality two- and three-dimensional plots of functions, data, and data fits. It is a program with a fairly long history, dating back to 1986. Despite its name, this software is not part of the GNU project.[⁽¹⁾](#references)

Points and lines plot with subplot | 3D bar plot | 3D surface
-|-|-
[[http://lowrank.net/gnuplot/gallery/nup.png]] | [[http://gnuplot.sourceforge.net/demo_5.3/boxes3d.6.png]] | [[https://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Klein_bottle.svg/200px-Klein_bottle.svg.png]]

## Installation
Binaries are available for all major systems from different sources. The source code is hosted on [SourceForge](https://sourceforge.net/projects/gnuplot).

### Linux
On Linux distributions and other free Unix systems, it can usually be installed with the system's package manager or software store. It is also available from [Homebrew](https://docs.brew.sh/Homebrew-on-Linux) and from third parties listed in http://www.gnuplot.info/download.html.

Command to install on Debian/Ubuntu:
```
sudo apt install gnuplot
```

### macOS
On macOS, it can be installed with [Homebrew](https://brew.sh) and [MacPorts](https://macports.org). Standalone applications are distributed by third parties listed in http://www.gnuplot.info/download.html.

Command to install with Homebrew:
```
brew install gnuplot
```

### Windows
Installers for Windows are available on [SourceForge](https://sourceforge.net/projects/gnuplot/files/gnuplot). It can also be installed in Unix-like environments as [Cygwin](https://cygwin.com) and [WSL](https://docs.microsoft.com/en-us/windows/wsl/about) (Windows Subsystem for Linux on Windows 10). Development versions by third parties are listed in http://www.gnuplot.info/download.html.

## Usage
TODO: Interactive mode, batch mode, one-liners, libraries...

## Output
A plot can be sent to an interactive window or to a file (or pipe) depending on the selected **terminal**.

### PostScript
* http://gnuplot.sourceforge.net/docs_4.2/node410.html
* http://gnuplot.sourceforge.net/docs_4.2/node411.html
* http://www.gnuplotting.org/tag/postscript/

## Resources
Here is the full documentation for the [latest version of gnuplot 5.2.](http://www.gnuplot.info/docs_5.2/Gnuplot_5.2.pdf)

- Tutorial for gnuplot 4.2 at [IBM Developer Works](https://www.ibm.com/developerworks/aix/library/au-gnuplot/)
- A brief [gnuplot tutorial](http://people.duke.edu/~hpgavin/gnuplot.html) by Henri Gavin 
- Introduction to gnuplot and Not so FAQ and Solutions: in [English](https://web.archive.org/web/20121029110317/http://t16web.lanl.gov/Kawano/gnuplot/index-e.html) and [Japanese](https://web.archive.org/web/20120507050258/http://t16web.lanl.gov/Kawano/gnuplot/index.html) by Dr. T. Kawano 
-  [gnuplot or, How To Make Your Data Look Neat and Shiny](http://www.gnuplot.info/Ron_Ho_2001_gnuplot.pdf)– slides by Ron Ho 

Gnuplot page in Portuguese:
- [Tutorial](http://gege.fct.unesp.br/docentes/carto/galo/web/gnuplot/pdf/2017_Galo_Gnuplot_Tutorial.pdf): introdução ao uso do aplicativo gnuplot by prof. Mauricio Galo

# References
1. Wikipedia - https://en.wikipedia.org/wiki/Gnuplot