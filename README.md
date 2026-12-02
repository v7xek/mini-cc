<div align="center">

# mini-cc

**a c-subset compiler that emits real x86-64 assembly**

![status](https://img.shields.io/badge/status-planning-e0af68?style=flat-square) ![next](https://img.shields.io/badge/next-m1-7aa2f7?style=flat-square) ![license](https://img.shields.io/badge/license-mit-9ece6a?style=flat-square)

</div>

## the idea

mini-cc compiles a meaningful subset of c (ints, pointers, arrays, structs, functions, control flow) into x86-64 assembly that links with the system toolchain and runs. the pipeline is hand-written end to end: lexer, recursive-descent parser, ast, semantic checks, and a code generator that follows the system v calling convention.

## the problem

most compiler courses stop at an interpreter or a toy stack machine. emitting real machine code that links against libc and follows the abi is where the hard lessons are: stack frames, register usage, pointer arithmetic, alignment.

## why build it

- compiles real programs that call printf and malloc
- proves understanding of the system v abi and stack frames
- the compiler should eventually compile parts of itself

## how it works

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

## features

- int, char, pointers, arrays, structs, enums
- functions with system v calling convention, variadic calls to libc
- if, while, for, do, switch, break, continue, return
- pointer arithmetic and address-of
- global and local variables, string literals
- helpful error messages with line and column
- a test suite of c programs with expected output

## stack

`c` `x86-64 assembly` `nasm/gas` `system v abi`

## roadmap

- [ ] **m1, return 42**: lexer, parser, single expression codegen
- [ ] **m2, control flow**: locals, if/while/for
- [ ] **m3, functions**: calls, abi, recursion
- [ ] **m4, memory**: pointers, arrays, structs
- [ ] **m5, real programs**: libc calls, register allocation

## docs

| document | what's inside |
|:--|:--|
| [PRD.md](PRD.md) | goals, users, requirements, metrics, milestones, risks |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | components, data flow, design decisions |

---

<sub>by [v7xek](https://github.com/v7xek) · mit license</sub>
