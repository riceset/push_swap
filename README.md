<h1 align="center">push_swap</h1>

<p align="center"><b><i>Sorting integers with two stacks and a restricted instruction set.</i></b></p>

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



![image](https://github.com/riceset/push_swap/assets/48802655/ba5606d3-586a-43ae-a8a3-2f8bc03078d3)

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
