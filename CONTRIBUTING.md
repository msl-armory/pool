# Contributing

Thanks for helping with Pool. Everyone who takes part follows the [code of conduct](CODE_OF_CONDUCT.md).

## Report a bug or ask for a feature

Open an [issue](https://github.com/msl-armory/pool/issues). For a bug, give the package version, what you did, what you expected and what happened. The smallest code that shows it helps most. Questions are welcome as issues too.

Report a security flaw through [SECURITY.md](SECURITY.md), never in a public issue.

## Propose a change

For anything larger than a small fix, open an issue first, so we can agree on the design before you write the code. Then send a pull request against `main`. Write its title in the imperative and say what changes, such as "Fix the retry timeout".

## Build and test

You need the .NET SDK version that [global.json](global.json) names.

```sh
dotnet build Pool.slnx
dotnet test Pool.slnx
dotnet format Pool.slnx --severity info --verify-no-changes
```

The last command checks formatting. Drop `--verify-no-changes` to fix what it finds.

The SMTP sample's tests are in `samples/Smtp.Pool.slnx`. CI doesn't run them, so run them yourself if you change the sample. Its integration tests start a mail server in a container, so they need Docker.

## What a pull request needs

CI must pass before a pull request merges:

- **Formatting**: `dotnet format` finds nothing to change.
- **Build**: Debug and Release both build. Analyzer warnings are errors.
- **Tests**: they pass in both configurations. The library's tests must cover 95% of lines, 90% of branches and 95% of methods.
- **CodeQL**: the analysis of the C# code completes.
- **Issue**: the description has a `Fixes` line, as described below.

## Link the issue

Each pull request's description needs a line that names the issue it fixes, so that GitHub closes the issue on merge:

```text
Fixes #123
```

Write `Fixes N/A` if there is no issue. The `issue` check enforces this. The commit-msg hook asks for the same line in each commit message. Turn the hooks on once per clone:

```sh
git config core.hooksPath .githooks
```

The pre-commit hook checks the formatting of staged C# files.

## Tests

Tests come with the change. New behavior gets tests of that behavior, and a bug fix gets a test that fails without the fix.

## Code and docs

- If users will see the change, update the [README](README.md).
- Give a reason for each new dependency in the pull request. Package versions go in `Directory.Packages.props`, and the updated `packages.lock.json` files are part of the change.
- Never commit a key, a token or a password, even one used only in tests.

## License

Pool is licensed under the [MIT License](LICENSE). By sending a pull request, you agree that your contribution is licensed under the same terms.
