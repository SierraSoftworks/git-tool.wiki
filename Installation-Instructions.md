## Installation Guide
#### Step 1: Download the latest Release
Make sure you download the latest [release][] for your platform and place it in a directory on your `$PATH`.

#### Step 2: Ensure that you can run `git-tool`

```
λ git-tool --version
gt version 1.2.13+1
```

#### Step 3: Configure your Installation
Add a `git-config.yml` file somewhere and fill it in with the following (modifying your directory to match your chosen development folder).

```yaml
---
directory: /home/bpannell/dev
services:
  - domain: github.com
    website: "https://{{ .Service.Domain }}/{{ .Repo.FullName }}"
    httpUrl: "https://{{ .Service.Domain }}/{{ .Repo.FullName }}.git"
    gitUrl: "git@{{ .Service.Domain }}:{{ .Repo.FullName }}.git"
    default: true
    pattern: "*/*"
apps:
  - name: shell
    command: bash
    default: true
  - name: code
    command: code
    args:
      - .
```

Then update your environment to inform `git-tool` of your config file. While you're at it, enable autocomplete.

##### Windows
```powershell
notepad $PROFILE.CurrentUserAllHosts
```

Then add the following and save.

```powershell
# The path to your git-tool config file.
$env:GITTOOL_CONFIG = "C:\dev\git-tool.yml"

# This adds an alias for Git-Tool so you can simply type "gt"
New-Alias -Name gt -Value "git-tool.exe"

# This sets up autocomplete support for git-tool and "gt"
Register-ArgumentCompleter -CommandName gt, git-tool, git-tool.exe -ScriptBlock {
    param([string]$commandName, [string]$wordToComplete, [int]$cursorPosition)

    git-tool.exe complete --position $cursorPosition "$wordToComplete" | ForEach-Object {
        [System.Management.Automation.CompletionResult]::new($_, $_, 'ParameterValue', $_)
    }
} -Native
```

##### Linux
```bash
vi ~/.bashrc
```

Then add the following:

```bash
#! /bin/bash

_gittool_bash_autocomplete() {
    local word=${COMP_WORDS[COMP_CWORD]}

    local completions
    completions="$(git-tool complete --position "${COMP_POINT}" "${COMP_LINE}" 2>/dev/null)"
    if [ $? -ne 0 ]; then
        completions=""
    fi

    COMPREPLY=( $(compgen -W "$completions" -- "$word") )
}

complete -F _gittool_bash_autocomplete gt git-tool
```

##### MacOS
```zsh
vi ~/.zshrc
```

Then add the following:

```zsh
_gittool_zsh_autocomplete() {
  local completions=("$(git-tool complete "$words")")

  reply=( "${(ps:\n:)completions}" )
}

compdef _gittool_zsh_autocomplete gt git-tool
```

[release]: https://github.com/SierraSoftworks/git-tool/releases