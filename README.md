# Libft

A C static library written for 1337’s 42 curriculum. It reimplements common C library routines and adds helpers for string transformations and file-descriptor output.

| Area | Examples |
| --- | --- |
| Memory | `ft_memcpy`, `ft_memmove`, `ft_calloc` |
| Strings and parsing | `ft_strlen`, `ft_split`, `ft_strtrim`, `ft_atoi` |
| Character handling | `ft_isalpha`, `ft_isdigit`, `ft_toupper` |
| Output | `ft_putstr_fd`, `ft_putnbr_fd` |

## Build and link

You’ll need GCC, GNU Make and `ar`. Run `make` to produce `libft.a`. Include `libft.h` in your C code and link the archive after the caller.

```sh
make
cc -Wall -Wextra -Werror example.c libft.a -o example
```

For a quick check, call `ft_strlen("libft")` and assert that it returns `5`. Use `make clean` to remove object files or `make fclean` to remove the archive as well.

The default build covers the core routines. Linked-list bonus sources are not included in the current checkout. Educational implementation with no bundled test suite; review allocation and edge-case behavior before using it in another project.
