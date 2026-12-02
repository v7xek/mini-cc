# mini-cc: product requirements

| | |
|:--|:--|
| **status** | draft |
| **owner** | vivek dhamale ([@v7xek](https://github.com/v7xek)) |
| **updated** | 2026-12-02 |

## 1. summary

mini-cc compiles a meaningful subset of c (ints, pointers, arrays, structs, functions, control flow) into x86-64 assembly that links with the system toolchain and runs. the pipeline is hand-written end to end: lexer, recursive-descent parser, ast, semantic checks, and a code generator that follows the system v calling convention.

## 2. problem

most compiler courses stop at an interpreter or a toy stack machine. emitting real machine code that links against libc and follows the abi is where the hard lessons are: stack frames, register usage, pointer arithmetic, alignment.

## 3. goals

- compile and run a 200-program test suite
- link with glibc and call printf, malloc, strlen
- self-host a subset of its own source (stretch)

## 4. non-goals

- the preprocessor beyond #include of local files
- floating point in v1
- optimisation beyond simple register allocation

## 5. users

- students learning compilers
- systems developers curious about codegen

## 6. user stories

- as a user, i want clear errors pointing at the exact column so that fixing code is fast
- as a developer, i want each pass to dump its output so that i can see exactly where a bug appears

## 7. functional requirements

| id | requirement | priority |
|:--|:--|:--|
| FR-01 | lexer for the c subset with source locations | P0 |
| FR-02 | parser producing a typed ast | P0 |
| FR-03 | codegen for expressions, statements and functions | P0 |
| FR-04 | system v calls into libc | P0 |
| FR-05 | structs, arrays, pointer arithmetic | P1 |
| FR-06 | linear-scan register allocation | P1 |
| FR-07 | switch statements and enums | P2 |
| FR-08 | self-hosting stretch goal | P2 |

<sub>P0 = needed for the first usable version · P1 = next · P2 = later</sub>

## 8. non-functional requirements

| id | requirement |
|:--|:--|
| NFR-01 | each pass is a separate module with a dump flag |
| NFR-02 | compiles its test suite in under 5 seconds |
| NFR-03 | no memory leaks under valgrind |

## 9. success metrics

- test suite pass rate
- generated code runs correctly for all tests
- binary size and speed compared to gcc -O0

## 10. milestones

| milestone | scope |
|:--|:--|
| m1, return 42 | lexer, parser, single expression codegen |
| m2, control flow | locals, if/while/for |
| m3, functions | calls, abi, recursion |
| m4, memory | pointers, arrays, structs |
| m5, real programs | libc calls, register allocation |

## 11. risks

| risk | mitigation |
|:--|:--|
| c's grammar ambiguities (declarations) | restrict the subset and document it |
| abi bugs that only crash sometimes | 16-byte stack alignment checks in every call path |

## 12. open questions

- emit intel or at&t syntax?
- introduce an ir before codegen, or go ast to assembly directly?
