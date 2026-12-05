# GitHub Actions Cache Library

**One small step in your workflow. Faster dependency setup on later runs.**

A collection of reusable GitHub Actions composite actions that cache dependencies and build-tool data for common languages and toolchains. Use one action from this repository in your own workflow; your workflow, runner, build output, and cache remain in **your repository**.

- [Indonesian documentation](README.id.md)
- [All available actions](#available-actions)
- [Copy-and-use examples](#quick-start)
- [Examples folder](examples/)

## Quick start

1. Open or create `.github/workflows/build.yml` in your repository.
2. Add checkout, your language/toolchain setup, this library's cache action, then your normal install and build commands.
3. Commit the workflow. The first run may download dependencies; later runs can restore the cache.

### Python

Copy this workflow and adjust the test command if needed:

```yaml
name: Python CI

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"

      - name: Cache Python packages
        uses: Wiladulh/github-actions-library/actions/python@v1

      - name: Install dependencies
        run: python -m pip install -r requirements.txt

      - name: Run tests
        run: python -m pytest
```

### ESP32 / PlatformIO

```yaml
name: ESP32 CI

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Cache PlatformIO packages
        uses: Wiladulh/github-actions-library/actions/platformio@v1

      - name: Install PlatformIO
        run: python -m pip install --upgrade platformio

      - name: Compile firmware
        run: pio run
```

### Node.js / npm

```yaml
name: Node CI

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: "22"

      - name: Cache npm downloads
        uses: Wiladulh/github-actions-library/actions/node@v1

      - run: npm ci
      - run: npm test
```

**That's it.** Keep your normal dependency installation and build commands. The cache action restores files; it does not replace package installation, compilation, or tests.

## Available actions

Use the action matching your project's package manager or toolchain. Each row links to its implementation and metadata.

| Action | What it caches | Typical use |
|---|---|---|
| [universal](actions/universal/action.yml) | Any directories you specify | Custom SDKs and tools |
| [platformio](actions/platformio/action.yml) | PlatformIO packages and pip download cache | ESP8266 / ESP32 |
| [arduino-cli](actions/arduino-cli/action.yml) | Arduino CLI data | Arduino projects |
| [python](actions/python/action.yml) | pip cache | Python |
| [node](actions/node/action.yml) | npm cache | Node.js / npm |
| [pnpm](actions/pnpm/action.yml) | pnpm store | Node.js / pnpm |
| [yarn](actions/yarn/action.yml) | Yarn cache | Node.js / Yarn |
| [bun](actions/bun/action.yml) | Bun package cache | Bun |
| [deno](actions/deno/action.yml) | Deno cache | Deno |
| [rust](actions/rust/action.yml) | Cargo registry and Git sources | Rust |
| [go](actions/go/action.yml) | Go module and build caches | Go |
| [gradle](actions/gradle/action.yml) | Gradle dependencies and wrapper | Java / Kotlin / Android Gradle |
| [maven](actions/maven/action.yml) | Maven local repository | Java |
| [composer](actions/composer/action.yml) | Composer package cache | PHP |
| [bundler](actions/bundler/action.yml) | Configured Bundler path | Ruby |
| [nuget](actions/nuget/action.yml) | NuGet global packages | .NET |
| [swift](actions/swift/action.yml) | SwiftPM data | Swift / Xcode |
| [dart](actions/dart/action.yml) | Pub package cache | Dart / Flutter dependencies |
| [ccache](actions/ccache/action.yml) | ccache compiler outputs | C / C++ |
| [conan](actions/conan/action.yml) | Conan 2 package cache | C / C++ |
| [vcpkg](actions/vcpkg/action.yml) | vcpkg binary archives | C / C++ |
| [terraform](actions/terraform/action.yml) | Terraform provider plugins | Terraform |
| [elixir](actions/elixir/action.yml) | Hex, Rebar, Mix dependencies/build data | Elixir |
| [cabal](actions/cabal/action.yml) | Cabal package data | Haskell |
| [stack](actions/stack/action.yml) | Stack packages and build data | Haskell |
| [renv](actions/renv/action.yml) | renv package library/cache | R |

## Where does the cache and build output go?

This library is only a set of reusable action definitions. When another repository calls an action:

- GitHub runs the workflow on the **calling repository's** runner.
- The cache is saved in the **calling repository's** GitHub Actions cache scope.
- Build output stays in that runner's workspace unless that workflow uploads or publishes it.
- This library does not receive the other repository's source code, build files, cache contents, or artifacts.
- GitHub Actions minutes and cache storage are charged/allocated according to the calling repository's account and plan.

There is no cross-repository shared cache in this library.

## Use the universal action for anything else

If your tool is not listed above, select the directories and cache key yourself:

```yaml
- name: Cache custom SDK
  uses: Wiladulh/github-actions-library/actions/universal@v1
  with:
    name: custom-sdk
    path: |
      ~/.custom-sdk/cache
      ~/.cache/code-generator
    key: ${{ runner.os }}-${{ runner.arch }}-custom-sdk-${{ hashFiles('**/sdk.lock') }}
    restore-keys: |
      ${{ runner.os }}-${{ runner.arch }}-custom-sdk-
```

Universal inputs:

| Input | Required | Meaning |
|---|---:|---|
| `name` | Yes | Descriptive cache label |
| `path` | Yes | One or more files/directories to cache |
| `key` | Yes | Exact cache key; include OS, architecture, and dependency/toolchain identity where relevant |
| `restore-keys` | No | Optional fallback key prefixes |
| `enable-cross-os-archive` | No | Defaults to `false`; enable only for portable data |

## Correct step order

For most workflows, use this order:

1. `actions/checkout`
2. Set up the required runtime/toolchain (for example Python, Node, Java, or .NET).
3. Call the cache action.
4. Install dependencies using the normal package-manager command.
5. Test, compile, or build.

Some actions discover paths or versions using tools that must already be installed. Read the action's metadata if your setup is unusual.

## Special configuration

A few actions need matching configuration in your workflow:

- **ccache:** install and configure ccache; pass a `cache-key` that identifies compiler version, SDK, flags, and build configuration.
- **vcpkg:** set `VCPKG_DEFAULT_BINARY_CACHE` to the same directory as the action's `cache-directory`.
- **Terraform:** set `TF_PLUGIN_CACHE_DIR` to the same directory as the action's `cache-directory`.
- **Bundler:** configure `BUNDLE_PATH` (or `bundle config path`) to match `cache-path`.
- **Swift:** use a macOS runner.
- **Dart:** caches Pub packages, not the Flutter SDK.
- **PlatformIO:** caches PlatformIO packages and pip downloads, not Python itself.

Most ecosystem actions accept an optional `cache-version` input. Increment it when you intentionally need a new cache namespace after an incompatible change.

## Troubleshooting

| Symptom | What to check |
|---|---|
| First run is not faster | Normal: the first run usually creates the cache. Compare the next run. |
| Cache miss on every run | Check the lockfile exists at the time the action runs and that OS/architecture/key inputs are stable. |
| Dependencies still download | Expected for missing packages, changed versions, or package-manager validation. |
| Build fails after a cache hit | Treat cache data as an optimization, not truth. Clear/invalidate it by incrementing `cache-version`, then run the build again. |
| Action cannot find a tool | Set up/install that runtime or tool before calling the action. |

## Important limitations and security

- These actions cache files only. They do not install compilers, SDKs, runtimes, or project dependencies.
- GitHub-hosted runners are temporary. A cache does not preserve a runner or its full filesystem.
- Cache entries can be evicted by GitHub due to inactivity or storage limits. Cache is not a permanent package mirror or backup.
- Cache keys should distinguish incompatible OS, architecture, compiler, SDK, and build configurations. The ccache action requires particular care here.
- Keep dependency installation, integrity checks, tests, and compilation enabled. A cache hit does not prove that a build is correct.
- **Never cache secrets, access tokens, signing keys, credentials, or private environment files.**
- Treat restored cache contents as untrusted input, especially when workflows process pull requests from forks. Follow GitHub's [dependency caching security guidance](https://docs.github.com/en/actions/concepts/workflows-and-actions/dependency-caching).

## Versioning

Use `@v1` for the current major version:

```yaml
uses: Wiladulh/github-actions-library/actions/python@v1
```

The `v1` reference is a moving major-version branch. For strict reproducibility and supply-chain control, pin the action to a reviewed full commit SHA instead.

## Examples

Ready-to-copy workflows are available in the [examples directory](examples/).

## License

MIT. See [LICENSE](LICENSE).
