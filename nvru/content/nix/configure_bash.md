+++
title = "How to Configure Bash"
date = "2026-12-17"
author = "nvru"
description = "A detailed, practical guide to configuring Bash, including PATH, startup files, history, shell options, prompts, aliases, and functions."
tags = ["linux", "bash"]
draft = false
ShowToc = true
TocOpen = false
+++

This guide explains how to configure Bash: startup files, `PATH`, history, shell options, completion, prompts, aliases, functions, and extras. The goal is not just to give you a config to copy, but to make sure you understand **what every line does, why it is there, and how to change it**.

By the end, you should know how to:

- make sure your `.bashrc` is loaded
- control your `PATH`
- configure shell history
- enable and disable Bash options (`shopt`)
- customize your prompt (`PS1`)
- add aliases and functions
- test changes safely

> **Note:** The complete `.bashrc` file is included at the [bottom of this post](#the-complete-bash-configuration). The sections below explain it piece by piece first, so you know what you are copying and how to adapt it.
>
> **Reference:** This guide follows the [GNU Bash Reference Manual](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html). Inline links point to the exact manual sections.

---

## What `.bashrc` Is (and When It Runs)

Bash reads different startup files depending on how it is started. See the manual's [Bash Startup Files](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Bash-Startup-Files) section for the full rules.

- `~/.bashrc` is mainly for **interactive, non-login** shells (for example, opening a new terminal window in most desktop setups).
- `~/.bash_profile` (or sometimes `~/.profile`) is read by **login** shells (for example, logging in on a TTY, or some display manager/SSH setups).

This matters because if you put your configuration only in `~/.bashrc`, a login shell might not read it. That is why we source `~/.bashrc` from `~/.bash_profile` (shown below).

> Rule of thumb: put interactive configuration (prompt, aliases, `shopt`, completion) in `~/.bashrc`. Keep `~/.bash_profile` small and let it load `~/.bashrc`. The manual also documents [Interactive Shells](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Interactive-Shells) and [Interactive Shell Behavior](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Interactive-Shell-Behavior).

---

## Install Bash

Most Linux systems already ship with Bash. If you need to install it (and completion support), use your package manager:

### Void Linux (and derivatives)

```bash
xbps-install -Sy bash bash-completion
```

### Arch Linux (and derivatives)

```bash
pacman -S --needed bash bash-completion
```

### Debian / Ubuntu (and derivatives)

```bash
apt update
apt install bash bash-completion
```

### Alpine Linux

```bash
apk update
apk add bash bash-completion
```

### Chimera Linux

```bash
apk add bash
```

### FreeBSD

```bash
pkg update
pkg install bash
```

### macOS (Homebrew)

```bash
brew install bash
```

### Optional: set Bash as your login shell

You do not need to change your login shell to use Bash. But if you want Bash to be your default login shell:

```bash
chsh -s "$(command -v bash)" "$USER"
```

On macOS and FreeBSD, `chsh` only accepts shells listed in `/etc/shells`. If yours is missing, add it first:

```bash
command -v bash | sudo tee -a /etc/shells
```

This uses `command -v bash` to resolve Bash's actual path on your system (it is not always `/bin/bash`, e.g. on some BSD/macOS setups) and `$USER` to target the current user.

After that, log out and log back in (or open a new login session).

---

## Make Sure `.bashrc` Is Sourced

To make sure your `~/.bashrc` settings also apply in login sessions, source it from `~/.bash_profile`.

If the file does not exist, create it:

```bash
# ~/.bash_profile

# Get the aliases and functions
[ -f "$HOME/.bashrc" ] && . "$HOME/.bashrc"
```

What this means:

- `[ -f "$HOME/.bashrc" ]` checks that the file exists and is a regular file.
- `.` (dot) is the same as `source`: it reads the file into the **current** shell.
- `&&` means "only source it if the file exists".

Before editing your config, back up the current one:

```bash
cp ~/.bashrc ~/.bashrc.bak
```

### How to apply changes

After editing `~/.bashrc`, you have two options:

1. **Reload it in the current shell:**

   ```bash
   source ~/.bashrc
   # or
   . ~/.bashrc
   ```

2. **Open a new terminal** (a fresh interactive Bash will read it).

To check for syntax errors before loading it:

```bash
bash -n ~/.bashrc
```

`bash -n` parses the file without executing it. No output usually means no syntax errors.

---

## Section-by-Section Explanation

### 1. Interactive shell check

```bash
[[ $- != *i* ]] && return
[[ -n $PS1 ]] || return
```

This stops the file early when the shell is **not** interactive.

- `$-` is a string containing the current shell option flags. Interactive Bash includes `i` in it. See [Is this Shell Interactive?](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Is-this-Shell-Interactive_003f) and [Special Parameters](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Special-Parameters).
- `[[ $- != *i* ]] && return` means: if `i` is not present, stop reading this file.
- `[[ -n $PS1 ]] || return` is an extra safety check: if `PS1` (the primary prompt) is empty/unset, also stop.

**Why this matters:** `.bashrc` can be sourced by non-interactive contexts (scripts, remote commands, scp-related shells in some setups). Interactive settings (prompts, aliases, completion) can break or slow down those cases. Returning early avoids that.

> Note: `#!/usr/bin/env bash` at the top is a shebang. Since `.bashrc` is usually *sourced* (not executed), the shebang is not required. It does not hurt, and it makes the file's intended shell explicit.

### 2. PATH setup

`PATH` is an environment variable containing a colon-separated list of directories. When you type a command like `ls`, Bash searches those directories in order and runs the first match. See [Command Search and Execution](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Command-Search-and-Execution) and the [`PATH` variable](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-PATH).

You can see your current PATH with:

```bash
echo "$PATH"
```

To see which executable will run (and all matches):

```bash
type -a ls
command -v python
```

#### Why manage PATH carefully?

- **Order matters.** If two directories contain a command with the same name, the one that appears earlier in `PATH` wins.
- **Duplicates are messy.** Re-sourcing `.bashrc` can append the same directory again and again, making `PATH` long and harder to reason about.
- **Only add directories you trust.** `PATH` controls what code runs when you type a command.

This config keeps your own directories in an array and prepends them to the existing `PATH` (the system directories are normally in it already):

```bash
path_array=(
	"$HOME/bin"
	"$HOME/.local/bin"
)

export PATH="$(
	IFS=:
	echo "${path_array[*]}"
):$PATH"
```

What this does:

- `path_array=( ... )` defines the directories you want at the front of `PATH`. See [Arrays](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Arrays).
- `IFS=:` makes `:` the separator used when joining array elements. See [`IFS`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-IFS).
- `${path_array[*]}` expands the array into a single string separated by the first character of `IFS` (`:`). See [Shell Parameter Expansion](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Shell-Parameter-Expansion).
- `...:$PATH` places those directories **before** the inherited `PATH`, so they take priority. ([`PATH`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-PATH))
- `export PATH=...` applies it to the current shell and passes it to child processes. See [`export`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-export) and [Environment](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Environment).

**How to customize it:** add your own directories to `path_array`. Earlier entries have higher priority. Only put directories there that you trust. Directories that do not exist are removed later by `path_clean`.

### 3. Shell options and history

This section controls how command history behaves and enables useful Bash features. See [Bash History Facilities](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Bash-History-Facilities), [Bash Variables](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Bash-Variables), and [Using History Interactively](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Using-History-Interactively) (the manual may list this as section 9).

#### History settings

```bash
export HISTTIMEFORMAT="%F %T "
export HISTCONTROL='ignoredups:erasedups:ignorespace'
export HISTSIZE=5000
export HISTFILESIZE=5000
PROMPT_COMMAND='history -a'
```

- [`HISTTIMEFORMAT="%F %T "`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-HISTTIMEFORMAT) prefixes each history entry with a timestamp (`YYYY-MM-DD HH:MM:SS`). The format uses `strftime`-style placeholders.
- [`HISTCONTROL`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-HISTCONTROL) controls what gets saved:
  - `ignoredups` ignores a command if it is the same as the previous one.
  - `erasedups` removes older duplicate entries from the history list.
  - `ignorespace` ignores commands that start with a space (useful when you type a sensitive command you don't want saved).
  - (You may also see `ignoreboth`, which means `ignoredups:ignorespace`.)
- [`HISTSIZE`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-HISTSIZE) is how many commands to keep in memory for the current session.
- [`HISTFILESIZE`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-HISTFILESIZE) is how many commands to keep in the history file (usually `~/.bash_history`).
- [`PROMPT_COMMAND='history -a'`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-PROMPT_005fCOMMAND) runs `history -a` before each prompt is shown. `history -a` appends new commands from the current session to the history file immediately. See [Bash History Builtins](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Bash-History-Builtins).

**Why `history -a` is useful:** if you have multiple terminals open, appending often reduces the chance of losing history when a session exits unexpectedly.

#### `shopt` options

```bash
shopt -s histappend 2>/dev/null
shopt -s cdspell 2>/dev/null
shopt -s dirspell 2>/dev/null
shopt -s checkwinsize 2>/dev/null
shopt -s extglob 2>/dev/null
shopt -s autocd 2>/dev/null
```

`shopt` is Bash's built-in for toggling shell options. See [The Shopt Builtin](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#The-Shopt-Builtin) and [Bash Builtin Commands](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Bash-Builtin-Commands).

- `shopt -s NAME` enables an option.
- `shopt -u NAME` disables an option.
- `shopt NAME` shows whether one option is on/off.
- `shopt` (no args) lists options.
- `shopt -p` prints options in a reusable form.

`2>/dev/null` hides errors (for example, if an option does not exist on an older Bash version).

What each option does:

- `histappend` — append to the history file on exit instead of overwriting it. This works well with `history -a`.
- `cdspell` — fixes small typos in directory names when using `cd` (for example, `cd /ect` may be corrected to `/etc`).
- `dirspell` — attempts spelling correction during directory name completion.
- `checkwinsize` — updates `LINES` and `COLUMNS` after each command, so programs wrap correctly after you resize the terminal.
- `extglob` — enables extended glob patterns like `!(pattern)`, `@(a|b)`, `+(pattern)`, etc. Useful in interactive use and scripts.
- `autocd` — lets you type a directory name by itself to `cd` into it (e.g. typing `..` or `/etc` acts like `cd ..` / `cd /etc`).

#### How to try options (enable/disable)

You can try an option immediately in your current shell:

```bash
shopt -s autocd      # enable
shopt -u autocd      # disable
shopt autocd         # check status
```

If you like it, add the `shopt -s ...` line to your `~/.bashrc` so it applies every time.

Bash also has `set` options (for example `set -o vi` for vi-style line editing, or `set -e` in scripts). `set -o` and `shopt` are different option systems; `shopt` is Bash-specific. See [The Set Builtin](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#The-Set-Builtin).

### 4. Completion

```bash
if [[ -f /usr/share/bash-completion/bash_completion ]]; then
	source /usr/share/bash-completion/bash_completion
elif [[ -f /etc/bash_completion ]]; then
	source /etc/bash_completion
fi
```

This loads Bash completion if it is installed. Completion lets you press `Tab` to complete commands, file names, package names, git branches, and more. See [Programmable Completion](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Programmable-Completion) and [A Programmable Completion Example](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#A-Programmable-Completion-Example).

Two paths are checked because different distributions place the completion script in different locations. Only the first file found is sourced, so completion is not loaded twice.

If tab completion does not work, make sure the `bash-completion` package is installed for your system.

### 5. Exports

```bash
export LD_PRELOAD=""
export CLICOLOR=1
export TIMEFORMAT=$'\nreal\t%R\nuser\t%U\nsys\t%S\ncpu\t%P'
```

- [`export`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-export) makes a variable available to child processes. See [Environment](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Environment).
- `LD_PRELOAD=""` clears `LD_PRELOAD` in your shell environment. `LD_PRELOAD` can force-load shared libraries into processes; leaving it unset/empty avoids accidentally inheriting a value you did not intend.
- `CLICOLOR=1` enables colorized output for some tools (notably BSD/macOS `ls`). On GNU/Linux, `ls --color=auto` (used in the aliases below) is the usual control.
- [`TIMEFORMAT`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-TIMEFORMAT) controls how Bash's built-in `time` keyword prints its output. Common specifiers include `%R` (elapsed real time), `%U` (user CPU time), `%S` (system CPU time), and `%P` (CPU percentage). `\n` and `\t` add line breaks and tabs for readability. See [Pipelines](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Pipelines) for the `time` reserved word.

### 6. Prompt (PS1)

The prompt is controlled by the [`PS1`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-PS1) variable (the primary prompt). This is the part most people want to customize. See [Controlling the Prompt](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Controlling-the-Prompt).

```bash
green='\[\e[32m\]'
blue='\[\e[34m\]'
reset='\[\e[0m\]'

[[ $EUID -eq 0 ]] && prompt_symbol='#' || prompt_symbol='$'

PS1="${green}\u${reset} in ${blue}\w${reset} ${prompt_symbol} "
```

#### What the prompt shows

This prompt renders as:

```text
user in ~/current/dir $
```

- `user` in green
- `in` as plain text
- current working directory in blue
- `$` for a normal user, `#` for root

#### PS1 escape sequences

Bash expands these special sequences inside `PS1` (see [Controlling the Prompt](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Controlling-the-Prompt)):

| Escape | Meaning |
|---|---|
| `\u` | current username |
| `\h` | hostname up to the first `.` |
| `\H` | full hostname |
| `\w` | current working directory (`$HOME` shown as `~`) |
| `\W` | basename of current working directory |
| `\$` | `#` if root (UID 0), otherwise `$` |
| `\t` | time in 24-hour `HH:MM:SS` |
| `\T` | time in 12-hour `HH:MM:SS` |
| `\A` | time in 24-hour `HH:MM` |
| `\d` | date |
| `\n` | newline |
| `\j` | number of background jobs |
| `\!` | history number of this command |
| `\e` | escape character (used for colors) |

#### Colors

Colors use ANSI escape codes. Common foreground colors:

| Code | Color |
|---|---|
| `\e[30m` | black |
| `\e[31m` | red |
| `\e[32m` | green |
| `\e[33m` | yellow |
| `\e[34m` | blue |
| `\e[35m` | magenta |
| `\e[36m` | cyan |
| `\e[37m` | white |
| `\e[0m` | reset |

You can also use bold with `\e[1;32m` (bold green), etc.

#### The `\[` and `\]` wrappers (important)

Non-printing characters (like color escape codes) must be wrapped in `\[` and `\]` so Bash/readline can calculate prompt length correctly (see [Controlling the Prompt](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Controlling-the-Prompt)):

```bash
green='\[\e[32m\]'
```

This tells Bash/readline "these characters do not take up space on the screen". Without them, the terminal can miscalculate line length and wrap text incorrectly.

#### How to customize the prompt

Examples:

```bash
# Minimal prompt
PS1='\$ '

# User and directory only
PS1='\u \w \$ '

# Add time
PS1='[\t] \u@\h:\w\$ '

# Two-line prompt
PS1='\u@\h \w\n\$ '

# Red prompt for root, green for normal user
if [[ $EUID -eq 0 ]]; then
	PS1='\[\e[31m\]\u@\h \w #\[\e[0m\] '
else
	PS1='\[\e[32m\]\u@\h \w $\[\e[0m\] '
fi
```

Tip: test a prompt in the current shell by assigning `PS1=...` directly. When you like it, save it in `~/.bashrc`.

### 7. Aliases

Aliases are shortcuts for commands. See [Aliases](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Aliases) and [alias](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-alias).

```bash
alias ll='ls -lh'
```

Useful alias commands:

```bash
alias                 # list all aliases
alias ll              # show what ll does
unalias ll            # remove alias in current shell
```

Notes about the aliases in this config:

- `ls` adds color and grouped directories. `l`, `ll` and `la` reuse it: `l` is a long listing with hidden files, `ll` a long listing without them, and `la` shows hidden files.
- `sl='ls'` is a typo-catcher.
- `lt`, `l2`, `l3` use `tree` (install `tree` if you want them).
- `lnew`/`lold` sort by modification time.
- The options `--color=auto` and `--group-directories-first` are GNU `ls` options (common on Linux). On BSD/macOS, `ls` options differ.

Add your own aliases in `~/.bashrc` or in `~/.bash_aliases` (loaded at the end of this config):

```bash
alias gs='git status'
alias ..='cd ..'
```

Aliases are simple text substitutions; for anything that needs arguments/logic, use a function.

### 8. Functions

Functions are better than aliases when you need logic, multiple steps, or arguments. See [Shell Functions](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Shell-Functions).

#### `path_clean`

```bash
path_clean() {
	local var=${1:-PATH} p
	local -a dirs=()
	local -A seen=()

	IFS=: read -ra dirs <<<"${!var}:"
	local -a clean=()

	for p in "${dirs[@]}"; do
		[[ $p == /* && -d $p ]] || continue
		p=$(cd -- "$p" 2>/dev/null && pwd -P) || continue
		[[ ${seen[$p]} ]] && continue
		seen[$p]=1
		clean+=("$p")
	done

	local IFS=:
	printf -v "$var" '%s' "${clean[*]}"
}
```

How it works:

- `local var=${1:-PATH}` sets the variable name to clean; if no argument is given, it defaults to `PATH`. See [Shell Functions](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Shell-Functions) and [Shell Parameter Expansion](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Shell-Parameter-Expansion).
- `${!var}` is indirect expansion: it reads the value of the variable whose name is stored in `var`. See [Shell Parameter Expansion](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Shell-Parameter-Expansion).
- `local -a dirs=()` and `local -A seen=()` create a local array for the split entries and a local associative array to track duplicates. See [Arrays](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Arrays) and [`local`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-local).
- [`IFS=: read -ra dirs <<<"${!var}:"`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-read) splits the colon-separated value into entries (trailing `:` prevents the last entry from being skipped). See [Here Strings](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Here-Strings).
- The loop keeps only absolute paths that exist (`[[ $p == /* && -d $p ]]`).
- `cd -- "$p" && pwd -P` resolves symlinks to the physical path.
- Duplicates are skipped with `seen`.
- [`printf -v "$var" '%s' "${clean[*]}"`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-printf) writes the cleaned, colon-joined result back into the variable (with `local IFS=:` making the join delimiter `:`).

Run it at the end of `.bashrc` to clean up any duplicates or broken entries introduced while loading the file:

```bash
path_clean
export PATH
```

#### `colordiff`

```bash
colordiff() {
	local red green cyan reset
	red=$(tput setaf 1 2>/dev/null)
	green=$(tput setaf 2 2>/dev/null)
	cyan=$(tput setaf 6 2>/dev/null)
	reset=$(tput sgr0 2>/dev/null)

	diff -u "$@" | awk -v red="$red" -v green="$green" -v cyan="$cyan" -v reset="$reset" '
        /^\-/ { printf("%s", red) }
        /^\+/ { printf("%s", green) }
        /^@/ { printf("%s", cyan) }
        { print $0 reset }'

	return "${PIPESTATUS[0]}"
}
```

How it works:

- `tput setaf N` gets terminal color codes (with fallback to empty if `tput`/terminal is unavailable).
- It runs `diff -u "$@"` (`"$@"` passes all arguments through, so you can use it like normal `diff`). See [Special Parameters](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Special-Parameters).
- `awk` colors lines starting with `-` (removed), `+` (added), and `@` (hunk headers), then resets after each line.
- [`return "${PIPESTATUS[0]}"`](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#index-PIPESTATUS) returns `diff`'s exit code (not `awk`'s). This matters because `diff` uses exit code `1` to mean "files differ", which is normal. See [Pipelines](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Pipelines) and [Exit Status](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Exit-Status).

Usage:

```bash
colordiff file1.txt file2.txt
```

### 9. Extra local files

```bash
[ -f ~/.bash_aliases ] && . ~/.bash_aliases
```

Sourcing `~/.bash_aliases` keeps machine-specific or personal aliases separate from the main config. You can use the same pattern for other local files:

```bash
[ -f ~/.bash_local ] && . ~/.bash_local
```

### 10. Final PATH cleanup

```bash
path_clean
export PATH
```

This final cleanup removes duplicate/invalid `PATH` entries and re-exports the result, leaving you with a clean `PATH` after all earlier sections (including sourced files) have run.

---

## Quick Troubleshooting

- **Config not loading?** Make sure you edited `~/.bashrc` (not just `~/.bash_profile`) and that your terminal starts an interactive Bash. Run `echo $-` and check for `i`.
- **Syntax error?** Run `bash -n ~/.bashrc` to find it.
- **A change didn't apply?** Run `source ~/.bashrc` or open a new terminal.
- **`tree`/`tput` not found?** Install the `tree` / `ncurses` package for your distro (the config still works without them).
- **Prompt looks broken after wrapping?** Make sure non-printing color codes are wrapped in `\[` and `\]`.
- **Want to debug startup?** Run `bash -xirc 'exit'` / `bash -x ~/.bashrc` to trace execution (verbose).

---

## References

All technical details in this guide should be checked against the [GNU Bash Reference Manual](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html). Useful sections:

- [Bash Startup Files](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Bash-Startup-Files)
- [Interactive Shells](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Interactive-Shells)
- [Definitions](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Definitions)
- [Shell Functions](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Shell-Functions)
- [Shell Parameters](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Shell-Parameters)
- [Shell Expansions](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Shell-Expansions)
- [Redirections](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Redirections)
- [Command Search and Execution](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Command-Search-and-Execution)
- [The Set Builtin](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#The-Set-Builtin)
- [The Shopt Builtin](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#The-Shopt-Builtin)
- [Bash Variables](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Bash-Variables)
- [Aliases](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Aliases)
- [Arrays](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Arrays)
- [Controlling the Prompt](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Controlling-the-Prompt)
- [Programmable Completion](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Programmable-Completion)
- [Bash History Facilities](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Bash-History-Facilities)
- [Bash History Builtins](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Bash-History-Builtins)

---

## Final Notes

- Keep `~/.bashrc` focused on interactive shell behavior.
- Add things you understand; remove things you don't use.
- Test after changes (`bash -n ~/.bashrc`, then `source ~/.bashrc`).
- Backups are cheap: keep `~/.bashrc.bak` around before big edits.

This config is a solid base. Once you understand it, you can safely extend it with your own aliases, functions, prompt style, and shell options.

---

## The Complete Bash Configuration

This is the full file referenced throughout the guide. Read the sections above to understand each part, then copy this into your Bash startup configuration (usually `~/.bashrc`) and adjust it to your system and preferences.

```bash
#!/usr/bin/env bash

# =========================
# Interactive shell check
# =========================

[[ $- != *i* ]] && return
[[ -n $PS1 ]] || return

# =========================
# PATH setup
# =========================

path_array=(
	"$HOME/bin"
	"$HOME/.local/bin"
)

export PATH="$(
	IFS=:
	echo "${path_array[*]}"
):$PATH"

# =========================
# Shell options
# =========================

export HISTTIMEFORMAT="%F %T "
export HISTCONTROL='ignoredups:erasedups:ignorespace'
export HISTSIZE=5000
export HISTFILESIZE=5000
PROMPT_COMMAND='history -a'

shopt -s histappend 2>/dev/null
shopt -s cdspell 2>/dev/null
shopt -s dirspell 2>/dev/null
shopt -s checkwinsize 2>/dev/null
shopt -s extglob 2>/dev/null
shopt -s autocd 2>/dev/null

# =========================
# Source
# =========================

if [[ -f /usr/share/bash-completion/bash_completion ]]; then
	source /usr/share/bash-completion/bash_completion
elif [[ -f /etc/bash_completion ]]; then
	source /etc/bash_completion
fi

# =========================
# Exports
# =========================

export LD_PRELOAD=""
export CLICOLOR=1
export TIMEFORMAT=$'\nreal\t%R\nuser\t%U\nsys\t%S\ncpu\t%P'

# =========================
# Prompt
# =========================

green='\[\e[32m\]'
blue='\[\e[34m\]'
reset='\[\e[0m\]'

[[ $EUID -eq 0 ]] && prompt_symbol='#' || prompt_symbol='$'

PS1="${green}\u${reset} in ${blue}\w${reset} ${prompt_symbol} "

# =========================
# Aliases
# =========================

alias ls='ls --color=auto --group-directories-first'
alias l='ls -lah'
alias sl='ls'
alias ll='ls -lh'
alias la='ls -A'
alias lt='tree -a --dirsfirst'
alias l2='tree -a --dirsfirst -L 2'
alias l3='tree -a --dirsfirst -L 3'
alias lnew='ls -laht'
alias lold='ls -lahtr'

# =========================
# Functions
# =========================

path_clean() {
	local var=${1:-PATH} p
	local -a dirs=()
	local -A seen=()

	IFS=: read -ra dirs <<<"${!var}:"
	local -a clean=()

	for p in "${dirs[@]}"; do
		[[ $p == /* && -d $p ]] || continue
		p=$(cd -- "$p" 2>/dev/null && pwd -P) || continue
		[[ ${seen[$p]} ]] && continue
		seen[$p]=1
		clean+=("$p")
	done

	local IFS=:
	printf -v "$var" '%s' "${clean[*]}"
}

colordiff() {
	local red green cyan reset
	red=$(tput setaf 1 2>/dev/null)
	green=$(tput setaf 2 2>/dev/null)
	cyan=$(tput setaf 6 2>/dev/null)
	reset=$(tput sgr0 2>/dev/null)

	diff -u "$@" | awk -v red="$red" -v green="$green" -v cyan="$cyan" -v reset="$reset" '
        /^\-/ { printf("%s", red) }
        /^\+/ { printf("%s", green) }
        /^@/ { printf("%s", cyan) }
        { print $0 reset }'

	return "${PIPESTATUS[0]}"
}

# =========================
# Extra Files
# =========================
[ -f ~/.bash_aliases ] && . ~/.bash_aliases

# =========================
# Final PATH cleanup
# =========================
path_clean
export PATH
```
