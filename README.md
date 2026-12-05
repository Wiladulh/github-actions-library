# GitHub Actions Library

Reusable composite actions for caching dependencies across languages and toolchains.

See the actions/ directory for universal, PlatformIO, Python, npm, pnpm, Yarn, Bun, Rust, Go, Gradle, Maven, Composer, NuGet, SwiftPM, and C/C++ ccache actions.

These actions use actions/cache@v6. They cache directories only; they do not install runtimes or dependencies. Add the selected cache action after checkout and runtime setup, before the package manager install/build step.

Example for ESP32 / PlatformIO:

~~~yaml
- uses: actions/checkout@v6
- uses: Wiladulh/github-actions-library/actions/platformio@v1
- run: python -m pip install --upgrade platformio
- run: pio run
~~~

GitHub-hosted runners are fresh for each job. Cache contents are stored by GitHub, restored on later runs, and scoped to the consuming repository. Each repository warms its own cache. Cache is an optimization, not a permanent package mirror; keep normal dependency resolution, tests, and builds enabled. Never cache secrets.

Use universal for custom directories and include OS, architecture, toolchain version, and dependency lockfile hashes in cache keys. See GitHub's official dependency caching documentation for cache scope, eviction, and security behavior.

MIT License.