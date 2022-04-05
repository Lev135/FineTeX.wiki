## Environments
- Useless, but I hope demonstrative example:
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

- Math mode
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