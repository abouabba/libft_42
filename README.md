# Libft

A custom C utility library developed as the foundational project of the 1337 / 42 Network curriculum. It reimplements common standard library routines and adds reusable utilities for strings, memory and linked lists.

## Function groups

| Group | Examples |
| --- | --- |
| Character classification | `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint` |
| Memory management | `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_calloc` |
| String operations | `ft_strlen`, `ft_strncmp`, `ft_strdup`, `ft_strlcpy`, `ft_strlcat` |
| Additional utilities | `ft_split`, `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_itoa` |
| File descriptor output | `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd` |
| Linked list bonus | `ft_lstnew`, `ft_lstadd_front`, `ft_lstadd_back`, `ft_lstmap`, `ft_lstclear` |

## Build

```bash
git clone https://github.com/abouabba/libft_42.git
cd libft_42
make
```

The library interface is declared in [libft.h](libft.h). The Makefile handles compilation and library creation.

## Example

```c
#include "libft.h"

int main(void)
{
    ft_putstr_fd("Hello from Libft\n", 1);
    return (0);
}
```

Link your example against the generated static library when compiling it.

## Skills practiced

Pointers, manual memory management, string processing, linked lists, function pointers, modular C code and reusable static libraries.

## Author

[Abdessamad Bouabbadi](https://github.com/abouabba) — 1337 / 42 Network.
