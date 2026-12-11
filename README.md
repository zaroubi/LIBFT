# LIBFT

A custom C library implemented as part of the 42 curriculum. It recreates common libc functions and includes helper utilities and linked-list operations for reuse across later projects.

## Implemented features

- Character checks and conversions
- Memory operations
- String operations
- Integer and file-descriptor output helpers
- Dynamic string utilities
- Bonus singly-linked list helpers

## Build

Requirements: `cc`, `make`, and standard C headers.

```bash
make
```

This creates `libft.a`. Include `libft.h` and link the archive:

```bash
cc main.c -L. -lft -I. -o program
```

Available targets are `make`, `make bonus`, `make clean`, `make fclean`, and `make re`.
