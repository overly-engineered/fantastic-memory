# n

Quick notes in the terminal.

## Install

From the repo folder:

```sh
mkdir -p ~/.local/bin && ln -s "$PWD/n" ~/.local/bin/n
```

## Usage

Write your note. Add a tag with #<string> to text content.

## Options

| Command | What it does |
|---|---|
| `n` | Write a new note |
| `n -l` | Show all notes |
| `n -h` | Help |

## Config

Notes live in `~/notes`. Change it with `$NOTES_DIR` or in `~/.config/n/config`:

```
dir = ~/Dropbox/notes
```
