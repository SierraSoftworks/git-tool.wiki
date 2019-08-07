# Configuring Services
Git Tool has been written to support a wide range of Git servers and allows you to add your own via the config file.
This enables you to interact with most common hosted Git services as well as your own on-premise ones.

## Example Services

#### GitHub
```yaml
services:
  - domain: github.com
    website: "https://{{ .Service.Domain }}/{{ .Repo.FullName }}"
    httpUrl: "https://{{ .Service.Domain }}/{{ .Repo.FullName }}.git"
    gitUrl: "git@{{ .Service.Domain }}:{{ .Repo.FullName }}.git"
    pattern: "*/*"
```

#### Azure DevOps
```yaml
services:
  - domain: dev.azure.com
    website: "https://{{ .Service.Domain }}/{{ .Repo.Namespace }}/_git/{{ .Repo.Name }}"
    httpUrl: "https://{{ .Service.Domain }}/{{ .Repo.Namespace }}/_git/{{ .Repo.Name }}"
    gitUrl: "git@ssh.{{ .Service.Domain }}:v3/{{ .Repo.FullName }}.git"
    pattern: "*/*/*"
```

#### BitBucket
```yaml
services:
  - domain: bitbucket.org
    website: "https://{{ .Service.Domain }}/{{ .Repo.FullName }}"
    httpUrl: "https://{{ .Service.Domain }}/{{ .Repo.FullName }}.git"
    gitUrl: "git@{{ .Service.Domain }}:{{ .Repo.FullName }}.git"
    pattern: "*/*"
```

#### GitLab
```yaml
services:
  - domain: gitlab.com
    website: "https://{{ .Service.Domain }}/{{ .Repo.FullName }}"
    httpUrl: "https://{{ .Service.Domain }}/{{ .Repo.FullName }}.git"
    gitUrl: "git@{{ .Service.Domain }}:{{ .Repo.FullName }}.git"
    pattern: "*/*"
```

## Adding a custom service
When adding a custom service, you will need to ensure that you provide the various templates necessary for generating URLs
as well as the glob `pattern` which will be used to identify repositories within the service's development directory. In
the case of most Git services, this will be `*/*` (corresponding to the organization name and repository name); however some
services like Azure DevOps make use of different patterns.