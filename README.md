# Calculator

A simple calculator app, in [Licorne](https://github.com/ValentinAebi/licorne-lang).

Compile: from this directory, `java -jar licorne-compiler.jar compile`
Run: from [./classes](./classes), `java Main <expression>`, e.g. `java Main 2*(7+5) - 1 + 3*4`

Compile and run in one go: from this directory, `java -jar licorne-compiler.jar run -args=[<expression>]`,
e.g. `java -jar licorne-compiler.jar run -args=[2*(7+5) - 1 + 3*4]`
(depending on your OS/terminal, you might need to tweak it, e.g. `java -jar licorne-compiler.jar "run -args=[<expression>]"`)

To see the available compiler options: `java -jar licorne-compiler.jar help`
