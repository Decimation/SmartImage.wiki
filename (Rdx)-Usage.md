# Usage

![](https://github.com/Decimation/SmartImage/blob/v4/Examples/Rdx%20help.png)

**SmartImage.Rdx** is the cross-platform command-line form of **SmartImage**.

| Argument | Values | Description |
| -- | -- | -- |
| `-h`, `--help` | | Display help info |
| `-v`, `--version` | | Display version info |
| `-e`, `--search-engines` | `<engines...>` | Search engines (comma-delimited) |
| `-p`, `--priority-engines` | `<engines...>` | Priority engines (comma-delimited) |
| `--read-cookies` |  | Reads browser cookies for more reliable search results _(Firefox only)_ _(Windows only)_ |
| `--flaresolverr` | | Use _FlareSolverr_ |
| `--flaresolverr-api` | | _FlareSolverr_ API URL |
| `--keep-open` | | Waits for input before terminating |
| `-f`, `--output-format` | `<format>`: `None`, `Delimited` | Output file format (comma-delimited) |
| `-o`, `--output-file` | `<filename>` | Output file format |
| `-d`, `--output-delim` | `<delimiter>`  | Output file delimiter |
| `--output-fields` | `<fields...>`: `None`, `Name`, `Url`, `Similarity`, `Artist`, `Site` | Output fields (comma-delimited) |
| `--cmd-exe` | `<path>` | Command/executable to invoke upon completion |
| `--cmd-args` | `<args>` | Arguments to pass to command |
| `--interactive` |  | Interactive results |
| `--clipboard` |  | Read query from clipboard _(Windows only)_; input should be an empty string |

# Input

Input can either be a direct image URI or a file path. Standard input piping is also supported, in which case 
the input can either be a file path or binary image data. Parameters are semi-commutative.

# Examples

## Common Usage

- Search by direct image URI, write results to `output.csv`

`./SmartImage "https://i.redd.it/xixxli0axz7b1.jpg" -o output.csv`

- Search by file, use `All` search engines with `Auto` priority engine, display interactive results, read cookies from browser

`.\SmartImage -e All -p Auto 'Valerie XMAS 1-3.png' --interactive --read-cookies`

- Search by clipboard, use `Artwork` search engines with `Auto` priority engine. `''` is passed as a dummy query.

`SmartImage.exe '' --clipboard -e Artwork -p Auto`

## Advanced Usage

- *(Linux)* Store file path in shell variable `cx1` which is piped to **SmartImage**; reads cookies, priority engines is set to
`Auto`, search engines are `Artwork` and `Yandex`.

```bash
cx1="/home/neorenegade/1654086015521.png"
neorenegade@localhost:/mnt/c/Users/Deci/$ echo -nE $cx1 | ./SmartImage --read-cookies -p Auto -e Artwork,Yandex
```

- *(Windows)* Read image bytes into variable `$cx2` which is piped to **SmartImage**; reads cookies, priority engines is set to
`Auto`, search engines are `Artwork` and `Yandex`.

```pwsh
$cx2=[System.IO.File]::ReadAllBytes($(Resolve-Path "..\..\Pictures\Art\Atago_final_1-3.png"))
$cx2|.\SmartImage.exe --read-cookies -p Auto -e Artwork,Yandex
```

### About

**Last updated:** `2026-01-24 v1.2.0`
