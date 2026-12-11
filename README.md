# minishell

A small POSIX-style shell written in C for the 42 curriculum — a simplified
reimplementation of `bash` with its own lexer, parser, expander, and executor.

```console
minishell-1.0$~ echo "hello $USER" | rev > out.txt
minishell-1.0$~ cat << EOF
> $?
> EOF
minishell-1.0$~ exit
```

## Features

- **Interactive prompt** built on GNU Readline, with command history and line editing
- **Full pipeline execution** — any number of commands chained with `|`
- **Redirections** — `<`, `>`, `>>` and heredoc `<<`
- **Heredocs** — quoted delimiter suppresses expansion, unquoted expands `$VARS`
- **Word expansion** — `$VAR`, `$?`, quoted/unquoted semantics, field splitting
- **Quote handling** — `'` (literal) and `"` (expands `$`, keeps spaces)
- **Syntax checking** with `bash`-style error messages and exit status `258`
- **Environment management** — exported, unset, and inherited variables
- **Signal handling** — `Ctrl-C`, `Ctrl-\`, `Ctrl-D` behave like a real shell
- **Exit status propagation** — `$?`, `128 + signal` for killed processes

## Builtins

| Command | Description |
| --- | --- |
| `echo` | Print arguments, with optional `-n` to suppress the newline |
| `cd` | Change the working directory (`cd`, `cd -`, `cd path`) |
| `pwd` | Print the current working directory |
| `export` | Set environment variables; lists them sorted when run bare |
| `unset` | Remove environment variables |
| `env` | Print the current environment |
| `exit` | Exit the shell, validating its numeric argument |

## Requirements

- A C compiler (`cc` / `gcc` / `clang`)
- GNU Readline (`libreadline-dev` on Debian/Ubuntu, `readline` on macOS)
- `make`

## Build & run

```sh
make        # build the minishell binary
./minishell # start the shell
make clean  # remove object files
make fclean # remove object files and the binary
make re     # full rebuild
```

The binary is compiled with `-Wall -Werror -Wextra` and linked against
`libft`, the project's own C standard library, bundled in `libft/`.

## Project layout

```
.
├── src/        # main loop and shell setup
├── parsing/    # lexer, tokenizer, syntax check, variable expansion
├── execute/    # pipes, redirections, heredocs, PATH lookup, wait/status
├── builtins/   # echo, cd, pwd, export, unset, env, exit
├── utils/      # signals, memory cleanup, small helpers
├── includes/   # minishell.h — types and prototypes
└── libft/      # custom libc reimplementation
```

## How it works

1. **Read** a line with `readline()` and record it in the history.
2. **Lex** it into a token list (`COMMAND`, `ARG`, `|`, `<`, `>`, `>>`, `<<`).
3. **Validate** the token stream; report syntax errors like `bash` does.
4. **Expand** variables and quotes, then split into `t_cmd` nodes with their
   redirections attached.
5. **Execute** by forking one process per command, wiring pipes and file
   descriptors, then waiting and storing the exit status for `$?`.

## Authors

- **Hamza Falati** ([@Hamza-fl](https://github.com/Hamza-fl))
- **Abderrahmane Abdoullah**
