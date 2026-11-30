<div align="center">

# 📄 get_next_line

### Función en C que lee y devuelve una línea a la vez a partir de un descriptor de fichero

<br>

<img src="https://skillicons.dev/icons?i=c" height="48" alt="C">

![Función](https://img.shields.io/badge/funci%C3%B3n-get__next__line-brightgreen?style=flat-square)
![Buffer](https://img.shields.io/badge/BUFFER__SIZE-40-blue?style=flat-square)
![Flags](https://img.shields.io/badge/cc-Wall_Wextra_Werror-A42E2B?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-Linux_%C2%B7_macOS-lightgrey?style=flat-square&logo=linux&logoColor=white)


**Español** · [English](README.md) · [Português](README.pt.md)

</div>

---

## 📌 Descripción

`get_next_line` es una función en C que lee y devuelve una línea a la vez a partir de un descriptor de fichero.
Con cada llamada, la función avanza a la siguiente línea, permitiendo iterar sobre el contenido de un fichero (o de la entrada estándar) sin cargar todo en memoria de una vez.

La función tiene la siguiente firma:

```c
char *get_next_line(int fd);
```

Devuelve la línea leída (incluyendo el `\n` al final, cuando esté presente) o `NULL` al alcanzar el fin del fichero o en caso de error. La memoria devuelta debe ser liberada por el llamador.

**Lenguaje:** C

---

## 🏗️ Ficheros del proyecto

```bash
get_next_line/
│
├── get_next_line.c        # Lógica principal de la función
├── get_next_line_utils.c  # Funciones auxiliares de cadena
├── get_next_line.h        # Cabecera con prototipos y define de BUFFER_SIZE
├── main.c                 # Programa de prueba
│
├── README.md              # English
├── README.es.md           # Español
└── README.pt.md           # Português
```

---

## 🧠 Lógica de implementación

La implementación se basa en un **búfer estático** (`remainder`) que persiste entre llamadas y acumula los bytes leídos más allá de la línea actual.

### 🔄 Flujo principal

1. **`get_next_line`** — función pública que orquesta el proceso:
   - Valida el `fd` y el `BUFFER_SIZE`.
   - Llama a `ft_search_next_line` para acumular datos en `remainder` hasta que se encuentre un `\n` o el fichero termine.
   - Extrae la línea actual con `ft_substr` y actualiza `remainder` con lo que queda tras el `\n`.

2. **`ft_search_next_line`** — lee el fichero en bloques de `BUFFER_SIZE` bytes y los concatena a `remainder` mediante `ft_strjoin`, repitiéndolo hasta encontrar un `\n` o EOF.

3. **`ft_update_remainder`** — tras extraer la línea, recorta `remainder` para que comience en el carácter siguiente al `\n`, preservando el inicio de la siguiente línea.

4. **`ft_free_remainder`** — libera y anula `remainder` en situaciones de error o fin de fichero, evitando fugas de memoria.

---

### 🧰 Funciones auxiliares (`get_next_line_utils.c`)

| Función | Descripción |
|---|---|
| `ft_strlen` | Calcula la longitud de una cadena |
| `ft_strdup` | Duplica una cadena reservando memoria |
| `ft_strjoin` | Concatena dos cadenas en una nueva reserva de memoria |
| `ft_substr` | Extrae una subcadena a partir de un índice y una longitud |

---

### ⚙️ `BUFFER_SIZE`

El tamaño del búfer de lectura es configurable en tiempo de compilación mediante el indicador `-D BUFFER_SIZE=N`.
El valor predeterminado definido en el fichero de cabecera es `40`.

---

## 💻 Compilación

Compilar con el `main.c` de prueba:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main_de_teste.c -o gnl
./gnl nombre_del_fichero.txt
```

Compilar únicamente los ficheros de la función (para uso como biblioteca):

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 -c get_next_line.c get_next_line_utils.c
```

Verificar fugas de memoria (macOS):

```bash
cc -Wall -Wextra -Werror -g -D BUFFER_SIZE=42 *.c -o gnl
leaks --atExit -- ./gnl fichero.txt
```

Verificar fugas de memoria (Linux con Valgrind):

```bash
cc -Wall -Wextra -Werror -g -D BUFFER_SIZE=42 *.c -o gnl
valgrind --leak-check=full --show-leak-kinds=all -s --track-origins=yes ./gnl fichero.txt
```

> 💡 Las tres flags `-Wall -Wextra -Werror` son obligatorias en 42: cualquier warning se convierte en error de compilación.

---

<div align="center">

### ✨ Nota

Proyecto **get_next_line** del cursus de [42](https://42.fr).


![42](https://img.shields.io/badge/42-get__next__line-000000?style=for-the-badge&logo=42&logoColor=white)

</div>
