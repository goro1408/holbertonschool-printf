# printf in C

A version of the C `printf` function, written as a Holberton School project in
July 2024. (Holberton School, June 2024 to February 2025.)

## What it supports

| Type | Specifiers |
|---|---|
| Characters and strings | `%c` `%s` `%%` |
| Numbers | `%d` `%i` `%u` `%o` `%x` `%X` |
| Addresses | `%p` |
| Extras that `printf` does not have | `%b` binary, `%r` reversed string, `%R` ROT13, `%S` shows hidden characters as hex |

It also handles the `-`, `+`, `0`, `#` and space flags, field width, precision,
and the `l` and `h` sizes. It returns the number of characters it printed.

## Build and run

```sh
gcc -Wall -Wextra -Werror -pedantic -std=gnu89 -Wno-format *.c -o printf_demo
./printf_demo
```

`main.c` prints most lines twice: once with `_printf` and once with the real
`printf`, so you can compare them. Part of the output:

```
Negative:[-762534]
Unsigned hexadecimal:[800003ff, 800003FF]
Reversed:[olleH]
ROT13:[Uryyb]
Binary:[1010]
```

## Where to look

| File | What it does |
|---|---|
| `_printf.c` | Reads the format string and buffers plain text |
| `handle_print.c` | Picks the function for each specifier |
| `get_flags.c`, `get_width.c`, `get_precision.c`, `get_size.c` | Read the options |
| `functions1.c`, `functions2.c`, `print_functions.c` | Convert each type |
| `write_handlers.c` | Adds padding and signs, then writes |
| `man_3_printf` | Manual page. Open it with `man ./man_3_printf` |
