# Homebrew tap for qemu-manage

This tap provides the [qemu-manage](https://github.com/bradsjm/qemu-manage) formula for Apple Silicon Macs.

```sh
brew install bradsjm/tap/qemu-manage
```

## Workflows

- `Update qemu-manage` runs on `ubuntu-latest` to check for new `qemu-manage` releases, update `Formula/qemu-manage.rb`, and open a pull request.
- `Test qemu-manage` runs via `workflow_dispatch` against a selected trusted ref to install and test the formula on macOS. Its `runner_label` input defaults to `macos-15`.
