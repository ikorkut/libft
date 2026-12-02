# libft

My own C standard library, the first project of the 42 curriculum. It re-implements common libc functions and adds extra utilities that I reused in later projects such as ft_printf, get_next_line and so_long.

## Contents

- **Character checks** – `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower`
- **Memory** – `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`
- **Strings** – `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup`, `ft_atoi`
- **Extra** – `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_itoa`, `ft_strmapi`, `ft_striteri`, `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`

## Usage

```bash
make
cc main.c libft.a
```

## What I learned

Pointers and memory handling, string manipulation, writing Makefiles and building static libraries.
