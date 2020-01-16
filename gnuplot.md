**[Installation](#installation) - [Usage](#usage) - [Output](#output) - [Resources](#resources) - [References](#references)**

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
The `postscript` terminal is an option for producing vector graphics, which can be rescaled without quality loss. Thought PS files are not directly used for printing nowadays, images in EPS file format are still common:

> `eps` mode generates EPS (Encapsulated PostScript) output, which is just regular PostScript with some additional lines that allow the file to be imported into a variety of other applications. […] In `eps` mode the whole plot, including the fonts, is **reduced to half of the default size**.[⁽²⁾](#references)

The **default options** for `eps` mode in gnuplot 5.0+ results in an **image size of 5 x 3.5 inches** and **font size of 7pt**:
> `default` sets all options to their defaults: `landscape`, `monochrome`, `dl 1.0`, `lw 1.0`, `defaultplex`, `enhanced`, "Helvetica" and 14pt.  Default size of a PostScript plot is 10 inches wide and 7 inches high.[⁽²⁾](#references)

The default PS size of 10 x 7 inches and aspect ratio of 10:7 ≃ 1.429 are close enough to the A4 paper size of 11.7 x 8.25 inches and aspect ratio of √2:1 ≃ 1.414. An EPS graph with the default size would fit nicely in the top half of an A4 paper sheet.

The **minimal command** for producing colored high-quality EPS files is thus:

```
set term postscript eps color
```

A complete example with options:

```
set terminal postscript eps color size 4,3 font "Helvetica,20" linewidth 2
```

* http://www.gnuplotting.org/tag/postscript/

## Resources
Here is the full documentation in PDF for the [latest version of gnuplot 5.2.](http://www.gnuplot.info/docs_5.2/Gnuplot_5.2.pdf)

- Tutorial for gnuplot 4.2 at [IBM Developer Works](https://www.ibm.com/developerworks/aix/library/au-gnuplot/)
- A brief [gnuplot tutorial](http://people.duke.edu/~hpgavin/gnuplot.html) by Henri Gavin 
- Introduction to gnuplot and Not so FAQ and Solutions: in [English](https://web.archive.org/web/20121029110317/http://t16web.lanl.gov/Kawano/gnuplot/index-e.html) and [Japanese](https://web.archive.org/web/20120507050258/http://t16web.lanl.gov/Kawano/gnuplot/index.html) by Dr. T. Kawano 
-  [gnuplot or, How To Make Your Data Look Neat and Shiny](http://www.gnuplot.info/Ron_Ho_2001_gnuplot.pdf)– slides by Ron Ho 

Gnuplot page in Portuguese:
- [Tutorial](http://gege.fct.unesp.br/docentes/carto/galo/web/gnuplot/pdf/2017_Galo_Gnuplot_Tutorial.pdf): introdução ao uso do aplicativo gnuplot by prof. Mauricio Galo

Gnuplot book on Library Genesis: http://gen.lib.rus.ec/search.php?&req=gnuplot+in+action&sort=year&sortmode=DESC

Cheat Sheets on repository: https://github.com/amphybio/main/tree/master/documents/gnuplot

# References
1. Wikipedia - https://en.wikipedia.org/wiki/Gnuplot
2. Gnuplot 5.2 full documentation - http://www.gnuplot.info/docs_5.2/Gnuplot_5.2.pdf