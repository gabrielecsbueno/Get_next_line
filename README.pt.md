<div align="center">

# 📄 get_next_line

### Função em C que lê e retorna uma linha por vez a partir de um file descriptor

<br>

<img src="https://skillicons.dev/icons?i=c" height="48" alt="C">

![Função](https://img.shields.io/badge/fun%C3%A7%C3%A3o-get__next__line-brightgreen?style=flat-square)
![Buffer](https://img.shields.io/badge/BUFFER__SIZE-40-blue?style=flat-square)
![Flags](https://img.shields.io/badge/cc-Wall_Wextra_Werror-A42E2B?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-Linux_%C2%B7_macOS-lightgrey?style=flat-square&logo=linux&logoColor=white)


**Português** · [English](README.md) · [Español](README.es.md)

</div>

---

## 📌 Descrição

`get_next_line` é uma função em C que lê e retorna uma linha por vez a partir de um file descriptor.
A cada chamada, a função avança para a próxima linha, permitindo iterar sobre o conteúdo de um arquivo (ou da entrada padrão) sem carregar tudo na memória de uma vez.

A função tem a seguinte assinatura:

```c
char *get_next_line(int fd);
```

Retorna a linha lida (incluindo o `\n` ao final, quando presente) ou `NULL` ao atingir o fim do arquivo ou em caso de erro. A memória retornada deve ser liberada pelo chamador.

**Linguagem:** C

---

## 🏗️ Arquivos do projeto

```bash
get_next_line/
│
├── get_next_line.c        # Lógica principal da função
├── get_next_line_utils.c  # Funções auxiliares de string
├── get_next_line.h        # Header com protótipos e define de BUFFER_SIZE
├── main.c                 # Programa de teste
│
├── README.md              # English
├── README.es.md           # Español
└── README.pt.md           # Português
```

---

## 🧠 Lógica de implementação

A implementação é baseada em um **buffer estático** (`remainder`) que persiste entre chamadas e acumula os bytes lidos além da linha atual.

### 🔄 Fluxo principal

1. **`get_next_line`** — função pública que orquestra o processo:
   - Valida o `fd` e o `BUFFER_SIZE`.
   - Chama `ft_search_next_line` para acumular dados no `remainder` até que um `\n` seja encontrado ou o arquivo termine.
   - Extrai a linha atual com `ft_substr` e atualiza o `remainder` com o que sobrou após o `\n`.

2. **`ft_search_next_line`** — lê o arquivo em blocos de `BUFFER_SIZE` bytes e os concatena ao `remainder` via `ft_strjoin`, repetindo até encontrar um `\n` ou EOF.

3. **`ft_update_remainder`** — após extrair a linha, recorta o `remainder` para que comece no caractere seguinte ao `\n`, preservando o início da próxima linha.

4. **`ft_free_remainder`** — libera e anula o `remainder` em situações de erro ou fim de arquivo, evitando vazamentos de memória.

---

### 🧰 Funções auxiliares (`get_next_line_utils.c`)

| Função | Descrição |
|---|---|
| `ft_strlen` | Calcula o comprimento de uma string |
| `ft_strdup` | Duplica uma string alocando memória |
| `ft_strjoin` | Concatena duas strings em uma nova alocação |
| `ft_substr` | Extrai uma substring a partir de índice e tamanho |

---

### ⚙️ `BUFFER_SIZE`

O tamanho do buffer de leitura é configurável em tempo de compilação via a flag `-D BUFFER_SIZE=N`.
O valor padrão definido no header é `40`.

---

## 💻 Compilação

Compilar com o `main.c` de teste:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main_de_teste.c -o gnl
./gnl nome_do_arquivo.txt
```

Compilar apenas os arquivos da função (para uso como biblioteca):

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 -c get_next_line.c get_next_line_utils.c
```

Verificar vazamentos de memória (macOS):

```bash
cc -Wall -Wextra -Werror -g -D BUFFER_SIZE=42 *.c -o gnl
leaks --atExit -- ./gnl arquivo.txt
```

Verificar vazamentos de memória (Linux com Valgrind):

```bash
cc -Wall -Wextra -Werror -g -D BUFFER_SIZE=42 *.c -o gnl
valgrind --leak-check=full --show-leak-kinds=all -s --track-origins=yes ./gnl arquivo.txt
```

> 💡 As três flags `-Wall -Wextra -Werror` são obrigatórias na 42: qualquer warning vira erro de compilação.

---

<div align="center">

### ✨ Nota

Projeto **get_next_line** do cursus da [42](https://42.fr).


![42](https://img.shields.io/badge/42-get__next__line-000000?style=for-the-badge&logo=42&logoColor=white)

</div>
