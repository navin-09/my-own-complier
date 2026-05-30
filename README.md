# Mini JS Compiler

A minimal Lisp-to-JavaScript compiler built from scratch. Converts Lisp-style s-expression syntax into a JavaScript AST.

```
(Lisp)   →  Tokenizer  →  Parser  →  Transformer  →  (JS AST)
```

## How it works

| Step | File | What it does |
|------|------|-------------|
| **Lexical Analysis** | `tokenizer.js` | Breaks input code into tokens (array of objects) |
| **Syntactic Analysis** | `parser.js` | Converts tokens into a Lisp-style AST |
| **Transformation** | `transformer.js` | Transforms Lisp AST into a JavaScript AST |
| **Traversal** | `traverse.js` | AST node visitor utility |
| **Orchestration** | `compiler.js` | Runs the full pipeline |

## Usage

```js
import { compiler } from "./compiler.js";

const ast = compiler("(add 2 (subtract 4 2))");
// → JS AST ready for code generation
```

## Why?

Built to understand how compilers work under the hood — tokenization, AST construction, and transformation — without relying on parser generators.

## Inspired by

[The Super Tiny Compiler](https://github.com/jamiebuilds/the-super-tiny-compiler) — a walkthrough that demystifies compiler design.
