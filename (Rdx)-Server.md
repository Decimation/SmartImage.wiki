# DEPRECATED AS OF 1.2.0

# Server

**SmartImage** can host a listen server using the `server` command.

* Body: Image URI
* Form: `multipart/form-data` binary image

## Example

(PowerShell)

```pwsh
$x = iwr 'http://localhost:25565/search' -Form @{file=get-item "<file>"} `
if ($$) { `
$y = $x.Content | ConvertFrom-Json `
Start-Process $y.Best.Url `
} `
$y
```