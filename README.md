<h1 align="center">push_swap</h1>

<p align="center"><b><i>Sorting integers with two stacks and a restricted instruction set.</i></b></p>

<p align="center"><img src="docs/assets/demo.png" alt="Actual emitted instructions and verified replay of both stacks." width="760"></p>

*Actual emitted instructions and verified replay of both stacks. Terminal transcript rendered as PNG.*


## Overview

A 42 algorithm project in C. The program accepts a list of unique integers and prints a sequence of stack operations that sorts them in ascending order. The implementation uses coordinate compression and radix sort for larger inputs, smaller-case sorts, and a circular doubly linked list with a sentinel.

## Build and run

```sh
git clone https://github.com/riceset/push_swap.git
cd push_swap
git clone https://github.com/riceset/libft.git
make
./push_swap 88 543 17 999 42
```

The result is a sequence of operations, one per line. The project links against `libft` from the repository root.

## Example: sorting three numbers

```sh
$ ./push_swap 3 2 1
sa
rra
```

Actual output from the compiled program. The two instructions transform stack A as follows:

| Step | Stack A (top first) |
| --- | --- |
| Initial | 3, 2, 1 |
| `sa` | 2, 3, 1 |
| `rra` | 1, 2, 3 |

## Operations

| Instruction | Meaning |
| --- | --- |
| `sa`, `sb`, `ss` | Swap the first two elements |
| `pa`, `pb` | Move the top element to the other stack |
| `ra`, `rb`, `rr` | Rotate a stack upward |
| `rra`, `rrb`, `rrr` | Rotate a stack downward |

## Implementation

- `sources/cdll/`: circular doubly linked-list primitives
- `sources/operations/`: allowed stack operations
- `sources/coordinate_compression.c`: normalize integer ranks
- `sources/radix_sort.c` and `sources/sort_3.c`: sorting logic

See [sources/](sources/) for the implementation.
