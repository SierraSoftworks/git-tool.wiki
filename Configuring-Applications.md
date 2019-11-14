Git Tool has the ability to launch applications within the context of your repositories. This is useful when you want to
quickly open a shell or your favourite editor and start working, however you can also add a wide range of other applications
there.

## Example Application Configurations

#### Bash
```yaml
apps:
  - name: bash
    command: bash
```
#### zsh
```yaml
apps:
  - name: zsh
    command: zsh
```

#### PowerShell

##### Windows
```yaml
apps:
  - name: shell
    command: powershell.exe
```

##### Linux/MacOS
```yaml
apps:
  - name: shell
    command: pwsh
```

##### Windows (Admin)
```yaml
apps:
  - name: admin
    command: powershell.exe
    args:
      - "Start-Process"
      - "powershell.exe"
      - "-Verb runas"
      - "-ArgumentList"
      - "@('-NoExit', '-Command', 'Set-Location ''{{ .Target.Path }}''')"
```

#### Visual Studio Code

##### Linux/MacOS
```yaml
apps:
  - name: code
    command: code
    args:
      - .
```

##### Windows
```yaml
apps:
  - name: code
    command: code.cmd
    args:
      - .
```

##### Linux/MacOS (Insiders Edition)
```yaml
apps:
  - name: code-insiders
    command: code-insiders
    args:
      - .
```

##### Windows (Insiders Edition)
```yaml
apps:
  - name: code-insiders
    command: code-insiders.cmd
    args:
      - .
```

#### Windows Explorer
```yaml
apps:
  - name: explorer
    command: explorer.exe
    args:
      - .
```

#### Visual Studio PowerShell Command Prompt
If you wish to launch the Visual Studio PowerShell command prompt, you can use the following.
You will need to install the `VSSetup` module before you can use this command, to do so run

```
Install-Module VSSetup -Scope CurrentUser
```

```yaml
apps:
  - name: vs
    command: powershell.exe
    args:
      - "-NoExit"
      - "-Command"
      - "& { Import-Module VSSetup; $vs = Get-VSSetupInstance | Select-VSSetupInstance -Latest; Import-Module (Join-Path $vs.InstallationPath '\\Common7\\Tools\\Microsoft.VisualStudio.DevShell.dll'); Enter-VsDevShell -VsInstallPath $vs.InstallationPath -StartInPath '{{ .Target.Path }}' }"
```