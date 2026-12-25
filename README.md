# Expression Compiler Phases

**Type an arithmetic expression and see what each compiler phase does with it.**

A small Language Processors course project: one HTML file, plain JavaScript, nothing to install.

## Features

- **Lexical analysis:** splits the input into numbers, identifiers, operators and brackets, with their positions.
- **Syntax analysis:** a recursive-descent parser builds a syntax tree with the correct operator order.
- **Postfix code:** converts the tree to postfix notation.
- **Evaluation:** works out the result.
- Four example expressions and clear messages for errors such as unknown characters, missing brackets and division by zero.

## Use it

Download [`index.html`](index.html) and open it in a browser. Try `(10 + 2) * 3 / 6` or `a + b * c`.

Variables have fixed values: `a=2`, `b=3`, `c=5`, `x=10`, `y=4`, `z=1`.

## Grammar

```
Expr   → Term  { (+ | -) Term }
Term   → Factor { (* | /) Factor }
Factor → ( Expr ) | NUMBER | IDENTIFIER
```

## Limitations

Negative numbers such as `-5`, powers and assignments are not supported. Write `0 - 5` instead.
