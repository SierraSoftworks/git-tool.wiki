## `gt --help`
```
NAME:
   gt - Manage your git repositories

USAGE:
   git-tool.exe [global options] command [command options] [arguments...]

VERSION:
   1.2.13+1

DESCRIPTION:
   A tool which helps manage your local git repositories and development folders.

AUTHOR:
   Benjamin Pannell <benjamin@pannell.dev>

COMMANDS:
     info, i            Gets the information pertaining to a specific repository.
     open, run, o       Opens the requested repository in a specific command.
     new, create, n     Creates a new repository with the provided name.
     list, ls, ll       Lists the repositories in your local development environment.
     apps               Lists the applications which can be launched with the open command.
     services           Lists the services which are known to host git repos.
     gitignore, ignore  Generates a .gitignore file for the provided languages.
     scratch, s         Opens your scratch space for the current week.
     help, h            Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --config value, -c value  specify the path to your configuration file [%GITTOOL_CONFIG%]
   --verbose                 enable verbose logging
   --help, -h                show help
   --version, -v             print the version

COPYRIGHT:
   Copyright © Sierra Softworks 2019
```

## `gt info --help`
```
NAME:
   git-tool.exe info - Gets the information pertaining to a specific repository.

USAGE:
   git-tool.exe info [repo]
```

## `gt open --help`
```
NAME:
   git-tool.exe open - Opens the requested repository in a specific command.

USAGE:
   git-tool.exe open [app] [repo]
```

## `gt new --help`
```
NAME:
   git-tool.exe new - Creates a new repository with the provided name.

USAGE:
   git-tool.exe new repo
```

## `gt list --help`
```
NAME:
   git-tool.exe list - Lists the repositories in your local development environment.

USAGE:
   git-tool.exe list [command options] [filter]

OPTIONS:
   --quiet, -q  show only the fully qualified repository names
   --full       show all available information about each repository
```

## `gt ignore --help`
```
NAME:
   git-tool.exe gitignore - Generates a .gitignore file for the provided languages.

USAGE:
   git-tool.exe gitignore [languages...]
```

## `gt scratch --help`
```
NAME:
   git-tool.exe scratch - Opens your scratch space for the current week.

USAGE:
   git-tool.exe scratch [app] [week]
```