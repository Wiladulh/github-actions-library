# GitHub Actions Library

Reusable composite actions for dependency caching across languages, package managers, and build toolchains.

## Included actions

| Action | Cached data | Ecosystem |
|---|---|---|
| universal | User-selected directories | Any custom toolchain |
| platformio | ~/.platformio and pip cache | ESP8266, ESP32, PlatformIO |
| arduino-cli | Arduino CLI data directory | Arduino CLI boards and libraries |
| python | pip download and wheel cache | Python, pip |
| node | npm cache | Node.js, npm |
| pnpm | pnpm content-addressable store | Node.js, pnpm |
| yarn | Yarn Classic/Berry cache | Node.js, Yarn |
| bun | Bun package cache | Bun |
| deno | Deno cache | Deno |
| rust | Cargo registry and git sources | Rust |
| go | Go module and build caches | Go |
| gradle | Gradle dependencies and wrapper | Java, Kotlin, Android Gradle |
| maven | Maven local repository | Java |
| composer | Composer package cache | PHP |
| bundler | Configured vendor/bundle path | Ruby, Bundler |
| nuget | NuGet global packages | .NET |
| swift | SwiftPM checkouts/build products | Swift, Xcode |
| dart | Pub package cache | Dart, Flutter dependencies |
| ccache | Compiler outputs | C/C++ and embedded native code |
| conan | Conan 2 package cache | C/C++ |
| vcpkg | vcpkg binary archives | C/C++ |
| terraform | Terraform provider plugins | Terraform |
| elixir | Hex, Rebar, Mix deps/build | Elixir, Erlang |
| cabal | Cabal package downloads/store | Haskell |
| stack | Stack packages and build data | Haskell |
| renv | R package library/cache | R |

All actions use actions/cache@v6. They cache files only. They do not install runtimes, SDKs, compilers, package managers, or project dependencies.

## Quick start: ESP32 / PlatformIO

Place the cache step after checkout and before installing PlatformIO or building firmware:

~~~yaml
- uses: actions/checkout@v6

- name: Cache PlatformIO packages
  uses: Wiladulh/github-actions-library/actions/platformio@main

- name: Install PlatformIO
  run: python -m pip install --upgrade platformio

- name: Build firmware
  run: pio run
~~~

The cache includes PlatformIO's package directory and pip's download cache. Keep the normal install and build commands: they will resolve packages not present in a partial cache and verify the environment.

## Quick start: Python

~~~yaml
- uses: actions/checkout@v6
- uses: actions/setup-python@v6
  with:
    python-version: '3.12'
- uses: Wiladulh/github-actions-library/actions/python@main
- run: python -m pip install -r requirements.txt
- run: python -m pytest
~~~

## Quick start: Node.js / npm

~~~yaml
- uses: actions/checkout@v6
- uses: actions/setup-node@v6
  with:
    node-version: '22'
- uses: Wiladulh/github-actions-library/actions/node@main
- run: npm ci
- run: npm test
~~~

## Other actions

Use the same pattern for other package managers. Place the selected action after checkout and after setting up the relevant runtime/toolchain, but before the dependency install/build command.

~~~yaml
- uses: Wiladulh/github-actions-library/actions/pnpm@main
- uses: Wiladulh/github-actions-library/actions/yarn@main
- uses: Wiladulh/github-actions-library/actions/bun@main
- uses: Wiladulh/github-actions-library/actions/deno@main
- uses: Wiladulh/github-actions-library/actions/rust@main
- uses: Wiladulh/github-actions-library/actions/go@main
- uses: Wiladulh/github-actions-library/actions/gradle@main
- uses: Wiladulh/github-actions-library/actions/maven@main
- uses: Wiladulh/github-actions-library/actions/composer@main
- uses: Wiladulh/github-actions-library/actions/nuget@main
- uses: Wiladulh/github-actions-library/actions/swift@main
- uses: Wiladulh/github-actions-library/actions/dart@main
- uses: Wiladulh/github-actions-library/actions/conan@main
- uses: Wiladulh/github-actions-library/actions/vcpkg@main
- uses: Wiladulh/github-actions-library/actions/terraform@main
- uses: Wiladulh/github-actions-library/actions/elixir@main
- uses: Wiladulh/github-actions-library/actions/cabal@main
- uses: Wiladulh/github-actions-library/actions/stack@main
- uses: Wiladulh/github-actions-library/actions/renv@main
~~~

For C/C++ compiler caching, provide a key that includes the compiler/toolchain identity and relevant build configuration:

~~~yaml
- uses: Wiladulh/github-actions-library/actions/ccache@main
  with:
    cache-key: gcc-14-release-target-esp32
~~~

## Universal action for anything else

~~~yaml
- uses: Wiladulh/github-actions-library/actions/universal@main
  with:
    name: custom-sdk
    path: |
      ~/.custom-sdk/cache
      ~/.cache/code-generator
    key: ${{ runner.os }}-${{ runner.arch }}-custom-sdk-${{ hashFiles('**/sdk.lock') }}
    restore-keys: |
      ${{ runner.os }}-${{ runner.arch }}-custom-sdk-
~~~

## Inputs

Most ecosystem actions accept cache-version. Increment it to force a fresh cache namespace after an incompatible cache layout/toolchain change. The universal action accepts name, path, key, restore-keys, and enable-cross-os-archive. The ccache action additionally requires cache-key. vcpkg and Terraform actions allow a custom cache directory.

## Important behavior and limitations

- GitHub-hosted runners are fresh for each job. GitHub restores selected cached files; it does not preserve the runner, create a persistent disk, or create symlinks between jobs.
- Each consuming repository has its own cache scope. This library centralizes reusable action definitions; it does not make cache contents globally shared between repositories.
- First use is a cache miss and downloads dependencies normally. A successful run saves the cache for later runs.
- Exact keys restore exact caches. Restore prefixes can restore an older cache after dependency manifests change; package managers must still fetch missing/changed packages.
- Cache entries are immutable. A changed key creates a new cache entry; increment cache-version to invalidate a namespace deliberately.
- Cache keys include OS and architecture to avoid restoring incompatible binaries. Some build caches also need compiler, SDK, flags, and toolchain versions included in the key.
- Keep dependency installation, verification, tests, compilation, and security checks enabled. A cache hit is not proof of correctness.
- Do not cache secrets, credentials, signing keys, tokens, private environment files, or generated release credentials.
- Cache entries can be evicted by GitHub due to storage limits or inactivity. Cache is an optimization, not a permanent package mirror or backup.
- Runtime-specific commands (for example npm, pnpm, dotnet, composer, conan, and deno) must be available before their corresponding action runs. Set up the runtime/toolchain first.
- The Swift action is intended for macOS runners. The vcpkg action caches binary archives; set VCPKG_DEFAULT_BINARY_CACHE to the same directory in the build job. The Terraform action requires TF_PLUGIN_CACHE_DIR to point at its configured directory. The ccache action requires ccache to be installed and configured in the build job.
- The Dart action caches pub packages, not the Flutter SDK. The PlatformIO action caches packages and pip downloads, not Python itself. The Bundler action expects the workflow to configure BUNDLE_PATH or bundle config path to the same directory as its cache-path input.

## Security

Treat restored cache contents as untrusted input. Do not store secrets in caches. Be especially careful with cache write permissions for workflows triggered by untrusted pull requests. See GitHub's official [dependency caching documentation](https://docs.github.com/en/actions/concepts/workflows-and-actions/dependency-caching).

## Versioning

The examples currently reference @main so they work immediately without a release tag. After validating the library, create a v1 release tag and change consumers to @v1. For supply-chain reproducibility, pin consumers to a full commit SHA.

## License

MIT. See LICENSE.
