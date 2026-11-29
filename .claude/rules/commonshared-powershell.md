---
paths:
  - "**/*.{ps1,psm1,psd1}"
  - "**/*.cmd"
---
<!-- managed by __CommonShared/rules/stack/powershell.md; sha256:63ee23b08c32a15e; edit it there, put project rules in project-*.md -->
# PowerShell rules

Shared defaults from CommonShared. The project's own `.claude/rules/project-*.md`, AGENTS.md,
DESIGN.md and PRODUCT.md win on conflict.

## Encoding and files
- Stay compatible with the inbox Windows PowerShell 5.1 unless the project targets pwsh 7 only; keep `.ps1`/`.psm1` ASCII-only, comments included, non-ASCII as `[char]0x..`. (docs/05 §1, docs/07 §4a, L-WIN)
- Write text with `[IO.File]::WriteAllText($p, $s, (New-Object Text.UTF8Encoding $false))`; never `Set-Content -Encoding utf8` (BOM). (L-WIN)
- Never write files others parse with `Tee-Object`: 5.1 writes UTF-16. (L-WIN)
- Decode native output as UTF-8 when it is valid UTF-8, else in the console code page. (L-WIN)
- Keep `.cmd`/`.bat` CRLF; `.ps1` follows the repo's `.gitattributes` (LF default), one ending per extension. (docs/12 §2)

## Pipeline and types
- Return a collection as `, $obj`; wrap only other call sites in `@()` (`$x = @(if (...) { ... })`): `@()` around a `, $obj` call nests the list. (docs/07 §4a, §5, L-WIN)
- Give every value-returning `if` an `else`: AutomationNull serialises as `{}` in `ConvertTo-Json`. (L-WIN)
- A function returns all its output: prefix every call whose output is not the result with `$null =`. (docs/07 §4a)
- Names ignore case: never name a local like a parameter in another case (`$files` vs `[string[]]$Files`). (docs/07 §4a)
- Write `"${name}:"` in strings; `"$name:"` parses as a scope qualifier. (L-WIN)
- Cast to `[double]` before division or `[Math]::Max/Min`; integer division and an int first argument give Int32. (docs/07 §4a)
- Assign `ConvertFrom-Json` output before iterating; in a pipeline a JSON array arrives as one object. (docs/07 §4a)
- `-like` treats `[` as a wildcard: match `## [x.y.z]` with `.StartsWith()` or `Select-String -SimpleMatch`. (docs/05 §9)
- Check text for `"<>|` before `[IO.Path]` calls; `IsPathRooted` throws on them. (L-WIN)
- A stand-in object carries every field the code reads; a missing list is `$null` and `@($null).Count` is 1. (docs/07 §4a)
- Under StrictMode, guard optional properties of parsed JSON: `$o.PSObject.Properties['x']`. (docs/07 §4a)
- A parameter with a fixed list of names uses `[ValidateSet()]` or fails on an unknown one; a run that did nothing says so. (docs/07 §4a)

## Native commands and pwsh 7
- Never mix `$ErrorActionPreference = 'Stop'` with redirected native stderr; use an `Invoke-Native` wrapper on `$LASTEXITCODE`. (L-WIN)
- When pwsh 7 may start the script, reset `$env:PSModulePath` to the Machine value (plus user Modules) first. (docs/07 §4a)
- Hash with `[Security.Cryptography.SHA256]`, not `Get-FileHash`, in scripts 5.1 may run under pwsh 7's module path. (L-WIN, docs/16 §4)
- Pass lists to `powershell -File` as one `;`-joined string; never an inline `-Command` holding `$` or quotes. (docs/07 §4a)
- Call `tar` as `$env:SystemRoot\System32\tar.exe`: started from Git Bash, GNU tar comes first on `PATH` and reads `C:\` as a host. (docs/07 §4)
- Open URLs with `Start-Process`, not `cmd /c start`. (L-WIN)
- Stop a process with its tree (`taskkill /T /F`). (L-WIN)
- Read a file another process writes through a `FileStream` opened with `FileShare.ReadWrite`, keeping only complete lines; `[IO.File]::ReadAllLines` makes the writer throw. (docs/07 §4)

## Layout, launchers, GUI
- Entry `<slug>.ps1` holds parameters and I/O; pure functions live in `lib/*.psm1` under `Set-StrictMode -Version 2.0`. (docs/05 §1)
- Ship a `Start <Name>.cmd` launcher running `powershell -NoProfile -ExecutionPolicy Bypass -File <slug>.ps1`. (docs/05 §1)
- Keep user data in `%LOCALAPPDATA%\<App>`, never beside the scripts. (docs/05 §1)
- If the project lives under OneDrive: tell real junctions from OneDrive reparse marks, and retry saves for about 1 s. (L-WIN)

## Tests and release
- A test names every script parameter and every launcher in the README or the agent doc. (docs/07 §5)
- Write Pester 3.4 (inbox) syntax: `Should Be`, `Should Throw`; CI pins `-RequiredVersion 3.4.0` with `shell: powershell`. (docs/04 §1)
- Pester 3.4: no `Should` inside value-returning helpers; `Mock` can't see `Describe` variables. (L-TEST)
- `tools/run-tests.ps1` runs Pester and fails on non-ASCII bytes in any `.ps1`/`.psm1`; tests send state and logs to `%TEMP%`. (docs/04 §1, L-TEST)
- Release with one script (e.g. `tools/build-release.ps1 -Version vX.Y.Z`): clean tree, bump the version, test, tag, zip, SHA256SUMS, publish. (docs/05 §6)
- Zip with `git archive` or `tar`, never `Compress-Archive` or `CreateFromDirectory` (backslash entries). (L-GIT)
- Run `git fetch --tags` after `gh release create`, so the local copy has the tag. (L-GIT)
