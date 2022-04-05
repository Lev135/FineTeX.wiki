## Environments
### Foo-bar-baz example
Useless, but I hope demonstrative example:
```ttex
@Define
  @Environments
    Foo     = @TexBeginEnd "foo"
    Bar     = @Begin       "\\textit{This is a bar:}"
    Baz     = @End         "\\textit{That was baz...}"

@Foo
  some text in foo
  @Bar
    bar in foo
    @Baz
      Baz in bar
    in bar, but not in baz
  in foo....

  And this is also in foo
But now outside all environments.
```
```tex
\begin{foo}
  some text in foo
  \textit{This is a bar:}
    bar in foo
      Baz in bar
    \textit{That was baz...}
    in bar, but not in baz
  in foo....

  And this is also in foo
\end{foo}
But now outside all environments.
```
Note that `@TexBeginEnd NAME` option has the same effect that `@Begin "\\begin{NAME}" @End "\\end{NAME}"`

### @Math option
`@Math` option says that everything in environment is in math mode.
Math commands will be replaced only in `@Math` mode:
```ttex
@Define
  @Environments
    MathEquation        = @TexBeginEnd "equation" @Math
    WithoutMathEquation = @TexBeginEnd "equation"
  @MathCommands
    >=    = "\\geq"

@MathEquation
  a >= b >= c

@WithoutMathEquation
  a >= b >= c
```
```tex
\begin{equation}
  a \geq b \geq c
\end{equation}

\begin{equation}
  a >= b >= c
\end{equation}
```

## Prefs
### itemize
Itemize is one of the simplest example of Prefs usage. Each item started with `- ` (with mandatory space after '-'). Consequent lines are grouped in `itemize` TeX environment (`@TexBeginEnd "itemize"`) and each element will be prefixed by `\item` (`@Pref "\\item"`)
```ttex
@Define
  @Prefs
    - = @TexBeginEnd "itemize" @Pref "\\item"

Some text
  - one

    the second paragraph in the first item
  - two
      - 2.1
      - 2.2
  - three
      - 3.1
```
```tex
Some text
\begin{itemize}
  \item one

        the second paragraph in the first item
  \item two
        \begin{itemize}
          \item 2.1
          \item 2.2
        \end{itemize}
  \item three
        \begin{itemize}
          \item 3.1
        \end{itemize}
\end{itemize}
```
Note, that prefix should be indented more than surrounding paragraphs so as not to be merged with them. Items of one prefix group should have identical indentation and there should be no empty lines between them.

### Separating pref groups by empty lines
```ttex
@Define
  @Prefs
    -  = @TexBeginEnd "itemize" @Pref "\\item"

- one
- two
- three

- first
- second
- third
```
```tex
\begin{itemize}
  \item one
  \item two
  \item three
\end{itemize}

\begin{itemize}
  \item first
  \item second
  \item third
\end{itemize}
```
### Separator option
`@Sep` option can be used, for example, in `align*` to insert separator `\\` after each line
```ttex
@Define
  @Prefs
    >  = @TexBeginEnd "align*" @Sep "\\\\" @Math

Some text
  > a^2 + b^2 = c^2
Next text
  > a + b &= c
  >     d &= e + f
```
```tex
Some text
\begin{align*}
  a^2 + b^2 = c^2
\end{align*}
Next text
\begin{align*}
  a + b &= c\\
  d &= e + f
\end{align*}
```