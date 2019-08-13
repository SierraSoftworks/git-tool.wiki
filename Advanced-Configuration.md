In some situations you may want finer grained control over the way Git Tool behaves. This is accomplished through
the Git Tool configuration file and some of its advanced options.

## Opening

#### Native Cloning (default: `false`)
In some configurations you may find that Git Tool's built in Git client does not work correctly to clone repositories. This can happen as a result of using `ssh-agent` on Windows systems or in environments where you require a specific version of Git to be used.

To address this, you can configure Git Tool to use your native `git` executable to run clone operations for repositories you attempt to open. *Please ensure that `git` is on your `PATH`*.

```yaml
features:
  native_clone: true
```

## Creating

#### Create Remote Repository (default: `true`)
By default Git Tool will, when it recognizes the remote service as one of the supported options, attempt to create the remote repository when you run `gt new`. This enables you to sidestep the requirement to manually create these repositories yourself before pushing, however it may not necessarily align with your workflow.

To disable this behaviour, you can disable Git Tool's automatic creation of remote repositories.

```yaml
features:
  create_remote: false
```