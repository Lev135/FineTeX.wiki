Welcome to the latex-generator wiki!

# Getting started
## Instalation
First of all you need to have a translator of from `.ttex` format to `.tex`. This is a command tool called `texgen`. If you are using Windows operating system, you can download binary of the latest version of it from the [release page](https://github.com/Lev135/latex-generator/releases/). You can find an archieve with source code there too.
## Hello, LaTeX
Create the file `hello-tex.ttex` with the following code:
```
@Define
  @Environments
    Document = @TexBeginEnd "document"
    Tex      = @Verb

@Tex
  \documentclass{article}
  \usepackage[utf8]{inputenc}

@Document
  Hello, \LaTeX!
```
Copy `texgen` file into the directory of the source file, open command line and run:
```
./texgen hello.ttex
```
In the same folder `hello.tex` file will appear. If you open it, you will see:
```tex
\documentclass{article}
\usepackage[utf8]{inputenc}

\begin{document}
  Hello, \LaTeX!
\end{document}
```
All you need now is to compile the resulting file in any way you like. For example, using pdflatex
```
pdflatex hello.tex
```
Then `hello.pdf` file will be created. If you open it, you will see:

![image](https://user-images.githubusercontent.com/35816057/161826458-017af7e4-2dd0-492e-8d37-80f7ce40d2f5.png)

## What we have done?