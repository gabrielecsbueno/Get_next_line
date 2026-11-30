<div align="center">

# 📄 get_next_line

### A C function that reads and returns one line at a time from a file descriptor

<br>

<img src="https://skillicons.dev/icons?i=c" height="48" alt="C">

![Função](https://img.shields.io/badge/function-get__next__line-brightgreen?style=flat-square)
![Buffer](https://img.shields.io/badge/BUFFER__SIZE-40-blue?style=flat-square)
![Flags](https://img.shields.io/badge/cc-Wall_Wextra_Werror-A42E2B?style=flat-square)
![Plataforma](https://img.shields.io/badge/platform-Linux_%C2%B7_macOS-lightgrey?style=flat-square&logo=linux&logoColor=white)


**English** · [Português](README.pt.md) · [Español](README.es.md)

</div>

---

## 📌 Description

`get_next_line` is a C function that reads and returns one line at a time from a file descriptor.
Each call advances to the next line, allowing you to iterate over the contents of a file (or standard input) without loading everything into memory at once.

The function has the following signature:

```c
char *get_next_line(int fd);
```

It returns the line read (including the `\n` at the end, when present) or `NULL` upon reaching the end of the file or in case of error. The returned memory must be freed by the caller.

**Language:** C

---

## 🏗️ Project Files

```bash
get_next_line/
│
├── get_next_line.c        # Main function logic
├── get_next_line_utils.c  # String helper functions
├── get_next_line.h        # Header with prototypes and BUFFER_SIZE define
├── main.c                 # Test program
│
├── README.md              # English
├── README.es.md           # Español
└── README.pt.md           # Português
```

---

## 🧠 Implementation Logic

The implementation is based on a **static buffer** (`remainder`) that persists between calls and accumulates bytes read beyond the current line.

### 🔄 Main Flow

1. **`get_next_line`** — public function that orchestrates the process:
   - Validates `fd` and `BUFFER_SIZE`.
   - Calls `ft_search_next_line` to accumulate data in `remainder` until a `\n` is found or the file ends.
   - Extracts the current line with `ft_substr` and updates `remainder` with whatever is left after the `\n`.

2. **`ft_search_next_line`** — reads the file in chunks of `BUFFER_SIZE` bytes and concatenates them to `remainder` via `ft_strjoin`, repeating until a `\n` or EOF is found.

3. **`ft_update_remainder`** — after extracting the line, trims `remainder` so it starts at the character following the `\n`, preserving the beginning of the next line.

4. **`ft_free_remainder`** — frees and nullifies `remainder` in error situations or end of file, preventing memory leaks.

---

### 🧰 Helper Functions (`get_next_line_utils.c`)

| Function | Description |
|---|---|
| `ft_strlen` | Calculates the length of a string |
| `ft_strdup` | Duplicates a string by allocating memory |
| `ft_strjoin` | Concatenates two strings into a new allocation |
| `ft_substr` | Extracts a substring from an index and length |

---

### ⚙️ `BUFFER_SIZE`

The read buffer size is configurable at compile time via the `-D BUFFER_SIZE=N` flag.
The default value defined in the header is `40`.

---

## 💻 Compilation

Compile with the test `main.c`:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main_de_teste.c -o gnl
./gnl filename.txt
```

Compile only the function files (for use as a library):

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 -c get_next_line.c get_next_line_utils.c
```

Check for memory leaks (macOS):

```bash
cc -Wall -Wextra -Werror -g -D BUFFER_SIZE=42 *.c -o gnl
leaks --atExit -- ./gnl file.txt
```

Check for memory leaks (Linux with Valgrind):

```bash
cc -Wall -Wextra -Werror -g -D BUFFER_SIZE=42 *.c -o gnl
valgrind --leak-check=full --show-leak-kinds=all -s --track-origins=yes ./gnl file.txt
```

> 💡 The three flags `-Wall -Wextra -Werror` are mandatory at 42: any warning becomes a compilation error.

---

<div align="center">

### ✨ Note

**get_next_line** project from the [42](https://42.fr) cursus.


![42](https://img.shields.io/badge/42-get__next__line-000000?style=for-the-badge&logo=42&logoColor=white)

</div>
