*This project has been created as part of the 42 curriculum by admoufle.*

# Push_swap

## Description

A sorting program with a deliberately absurd constraint: two stacks, a handful
of allowed operations (`sa`, `sb`, `ss`, `pa`, `pb`, `ra`, `rb`, `rr`, `rra`,
`rrb`, `rrr`), and the goal of producing the **shortest possible** sequence of
instructions that sorts the first stack.

The algorithm is the project: a naive approach sorts, but a good one produces
an instruction count that competes with the reference implementations.

## Build

```sh
make
```

## Usage

```sh
./push_swap 3 1 4 1 5 9 2 6
```

The output is the list of operations, to be piped into the checker:

```sh
./push_swap 3 1 4 1 5 | ./checker_linux 3 1 4 1 5
```

## What is implemented

- input parsing and validation: integers only, no duplicates, within `int`
  range, with an explicit `Error` on stderr otherwise;
- the two-stack structure and the eleven operations;
- the sorting strategy, with an index-compression pass so the algorithm works on
  ranks rather than raw values;
- `checker_linux`, included for verification.

## Notes

The `printf/` directory is a vendored copy of the previous project, used for the
error messages and the operation output.
