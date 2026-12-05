# Pustaka Cache GitHub Actions

**Tambahkan satu langkah, lalu biarkan GitHub menggunakan cache pada build berikutnya.**

Pustaka ini menyediakan 26 reusable GitHub Actions untuk menyimpan cache dependency dan data build berbagai bahasa pemrograman serta toolchain. Anda cukup memanggil action yang diperlukan dari workflow repository Anda sendiri.

- Dokumentasi utama: [README bahasa Inggris](README.md)
- Daftar action: [Lihat semua action](#daftar-action)
- Contoh workflow siap salin: [Folder examples](examples/)

## Cara paling cepat menggunakan

1. Buka repository GitHub Anda.
2. Buat file `.github/workflows/build.yml` (atau edit workflow yang sudah ada).
3. Tambahkan langkah cache yang sesuai.
4. Commit file. Jalankan workflow seperti biasa.

### Contoh 1 — Python

Salin contoh berikut ke `.github/workflows/python.yml`:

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

### Contoh 2 — ESP32 / PlatformIO

```yaml
name: ESP32 Build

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

### Contoh 3 — Node.js / npm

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

**Selesai.** Tidak perlu mengubah perintah install atau build yang sudah digunakan proyek Anda. Action cache hanya membantu mengambil kembali data yang pernah disimpan.

## Daftar action

Pilih action sesuai bahasa, package manager, atau toolchain proyek Anda.

| Action | Data yang disimpan | Untuk |
|---|---|---|
| [universal](actions/universal/action.yml) | Folder pilihan Anda | SDK atau tool khusus |
| [platformio](actions/platformio/action.yml) | Paket PlatformIO dan cache unduhan pip | ESP8266 / ESP32 |
| [arduino-cli](actions/arduino-cli/action.yml) | Data Arduino CLI | Arduino |
| [python](actions/python/action.yml) | Cache pip | Python |
| [node](actions/node/action.yml) | Cache npm | Node.js / npm |
| [pnpm](actions/pnpm/action.yml) | Store pnpm | Node.js / pnpm |
| [yarn](actions/yarn/action.yml) | Cache Yarn | Node.js / Yarn |
| [bun](actions/bun/action.yml) | Cache paket Bun | Bun |
| [deno](actions/deno/action.yml) | Cache Deno | Deno |
| [rust](actions/rust/action.yml) | Registry dan sumber Git Cargo | Rust |
| [go](actions/go/action.yml) | Cache modul dan build Go | Go |
| [gradle](actions/gradle/action.yml) | Dependency dan wrapper Gradle | Java / Kotlin / Android |
| [maven](actions/maven/action.yml) | Repository lokal Maven | Java |
| [composer](actions/composer/action.yml) | Cache paket Composer | PHP |
| [bundler](actions/bundler/action.yml) | Folder Bundler yang dikonfigurasi | Ruby |
| [nuget](actions/nuget/action.yml) | Paket global NuGet | .NET |
| [swift](actions/swift/action.yml) | Data SwiftPM | Swift / Xcode |
| [dart](actions/dart/action.yml) | Cache paket Pub | Dart / dependency Flutter |
| [ccache](actions/ccache/action.yml) | Hasil kompilasi ccache | C / C++ |
| [conan](actions/conan/action.yml) | Cache paket Conan 2 | C / C++ |
| [vcpkg](actions/vcpkg/action.yml) | Arsip binary vcpkg | C / C++ |
| [terraform](actions/terraform/action.yml) | Plugin provider Terraform | Terraform |
| [elixir](actions/elixir/action.yml) | Dependency/build Hex, Rebar, Mix | Elixir |
| [cabal](actions/cabal/action.yml) | Data paket Cabal | Haskell |
| [stack](actions/stack/action.yml) | Paket dan data build Stack | Haskell |
| [renv](actions/renv/action.yml) | Library/cache paket renv | R |

## Jika tool Anda tidak ada dalam daftar

Gunakan action `universal`. Tentukan folder yang ingin disimpan dan cache key-nya.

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

Input action universal:

| Input | Wajib? | Fungsi |
|---|---|---|
| `name` | Ya | Nama/label cache |
| `path` | Ya | Satu atau beberapa folder/file yang akan dicache |
| `key` | Ya | Kunci cache; sebaiknya memuat OS, arsitektur, dan identitas dependency/toolchain |
| `restore-keys` | Tidak | Prefix untuk mencari cache cadangan |
| `enable-cross-os-archive` | Tidak | Default `false`; aktifkan hanya untuk data yang portabel lintas OS |

## Urutan langkah yang benar

Untuk kebanyakan proyek, gunakan urutan ini:

1. Checkout source code.
2. Setup runtime/toolchain yang diperlukan (Python, Node.js, Java, .NET, dan sebagainya).
3. Panggil action cache dari library ini.
4. Jalankan perintah install dependency seperti biasa.
5. Jalankan test, compile, atau build.

Runtime atau tool tertentu harus tersedia lebih dulu jika action perlu membaca versi atau lokasi tool tersebut.

## Konfigurasi khusus

Beberapa action memerlukan konfigurasi tambahan:

- **ccache:** install dan konfigurasi ccache. Isi `cache-key` dengan identitas compiler, SDK, flags, dan konfigurasi build.
- **vcpkg:** arahkan `VCPKG_DEFAULT_BINARY_CACHE` ke folder yang sama dengan input `cache-directory`.
- **Terraform:** arahkan `TF_PLUGIN_CACHE_DIR` ke folder yang sama dengan input `cache-directory`.
- **Bundler:** atur `BUNDLE_PATH` atau `bundle config path` agar sama dengan input `cache-path`.
- **Swift:** gunakan runner macOS.
- **Dart:** yang dicache adalah paket Pub, bukan Flutter SDK.
- **PlatformIO:** yang dicache adalah paket PlatformIO dan unduhan pip, bukan Python.

Sebagian besar action ekosistem memiliki input opsional `cache-version`. Naikkan nilainya jika ingin membuat ruang cache baru setelah perubahan konfigurasi yang tidak kompatibel.

## Cache dan hasil build tersimpan di mana?

Ini bagian penting:

- Workflow berjalan di runner milik repository yang memanggil action.
- Cache disimpan dalam cakupan GitHub Actions milik repository pemanggil.
- Hasil compile/build berada di workspace runner tersebut, kecuali workflow pemanggil mengunggah atau menerbitkannya.
- Library ini tidak menerima source code, hasil build, cache, atau artifact dari repository pengguna.
- Penggunaan menit GitHub Actions dan penyimpanan cache mengikuti akun/plan repository pemanggil.

**Tidak ada cache lintas repository** yang dibagikan oleh library ini.

## Pemecahan masalah

| Masalah | Yang perlu diperiksa |
|---|---|
| Build pertama belum lebih cepat | Normal. Cache biasanya baru dibuat pada run pertama. Periksa run berikutnya. |
| Cache selalu miss | Pastikan lockfile tersedia sebelum action dijalankan dan key tidak berubah tanpa alasan. |
| Dependency tetap diunduh | Normal jika paket belum ada, versi berubah, atau package manager perlu memverifikasi paket. |
| Build gagal setelah cache hit | Naikkan `cache-version` untuk membuat cache baru, lalu jalankan build lagi. |
| Action tidak menemukan tool | Setup/install runtime atau tool sebelum action dipanggil. |

## Batasan dan keamanan

- Action hanya menyimpan file/folder. Action tidak memasang compiler, SDK, runtime, atau dependency proyek.
- Runner GitHub-hosted bersifat sementara. Cache tidak membuat runner atau filesystem menjadi permanen.
- GitHub dapat menghapus cache karena batas penyimpanan atau tidak aktif. Cache bukan backup atau mirror paket permanen.
- Cache key harus membedakan OS, arsitektur, compiler, SDK, dan konfigurasi build yang tidak kompatibel.
- Jangan menonaktifkan proses install dependency, pemeriksaan integritas, test, atau compile hanya karena cache berhasil dipulihkan.
- **Jangan pernah menyimpan password, token, signing key, credential, atau file environment rahasia ke cache.**
- Perlakukan isi cache sebagai input yang tidak tepercaya, terutama pada workflow yang memproses pull request dari fork. Baca [panduan keamanan cache resmi GitHub](https://docs.github.com/en/actions/concepts/workflows-and-actions/dependency-caching).

## Versi

Gunakan `@v1` untuk versi mayor saat ini:

```yaml
uses: Wiladulh/github-actions-library/actions/python@v1
```

Referensi `v1` adalah branch mayor yang dapat diperbarui. Untuk build yang harus benar-benar reproducible, pin ke full commit SHA yang sudah Anda tinjau.

## Contoh lainnya

Lihat workflow siap pakai di folder [examples](examples/).

## Lisensi

MIT. Lihat [LICENSE](LICENSE).
