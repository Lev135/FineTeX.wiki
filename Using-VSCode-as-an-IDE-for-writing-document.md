If you are not a hacker, I recommend you to use Visual Studio Code as IDE for working with .ttex

# Installation
Download and install VSCode from [official site](https://code.visualstudio.com/download). 
Installation process is very simple, but if you have a difficults, you can follow [the installation guide](https://code.visualstudio.com/docs/setup/setup-overview)

# Creating the first project
1. Select your working folder: `File > Open Folder ...`
2. Create file `hello.ttex`: on the left `explorer` panel `new file` button 
3. Write the sample code and save the file
```ttex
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
4. Copy `texgen` into your working folder 
(by the present moment relative import paths are counted from the `texgen` executable
rather then from source file, so we recomend to copy `texgen` into all your working directories).
5. Open terminal (`Ctrl + ~`)
6. Run `./texgen hello.tex`
7. Select the generated `hello.tex` file in explorer panel and ensure that was generated:
```tex
\documentclass{article}
\usepackage[utf8]{inputenc}

\begin{document}
  Hello, \LaTeX!
\end{document}
```
8. Install LaTeX Workshop extension:
  - select `extensions` tab on the left panel
  - type `latex` in search box
  - click `install` button on LaTeX Workshop
9. Open the generated `hello.tex` file. In the left-top angle there should be green button
`build LaTeX project`. Click on it
10. Open generated `hello.pdf` file.

After the first build extension should rebuild `.pdf` file automatically, when `.tex` file 
changed. So you won't have to open `.tex` file. However `./texgen` should be run manually.
It's highly recomended to use `Ctrl + ~` for opening/closing terminal and up arrow in terminal to repeat the last command

# Working with Unicode
All you need to use unicode symbols --- install Unicode Latex extension. 
After the extension installed you can type unicode charecters as LaTeX commands and accepting hints by pressing enter.
