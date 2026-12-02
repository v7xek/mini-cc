# mini-cc: architecture

## overview

```text
  source.c
     |
  [ lexer ] -> tokens
     |
  [ parser ] recursive descent, precedence climbing
     |
  [ ast ]
     |
  [ sema ] types, scopes, lvalues, implicit conversions
     |
  [ codegen ] stack-based first, then register allocation
     |
  out.s -> as -> ld -> a.out
```

## components

| component | responsibility |
|:--|:--|
| **lexer** | tokens with line and column |
| **parser** | recursive descent, precedence climbing |
| **sema** | symbol tables, type checking |
| **codegen** | assembly emission |
| **driver** | runs passes, invokes as and ld |

## data flow

1. read source, tokenize
2. parse to ast
3. resolve names and types
4. emit assembly per function
5. assemble and link with the system toolchain

## design decisions

### stack-based codegen first

- **why:** correct before fast, easy to debug
- **considered:** ssa ir from day one

### hand-written parser

- **why:** precise errors and full control
- **considered:** parser generators
