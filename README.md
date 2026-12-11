# bytes 0.1.0

Menedżer pakietów dla **H#** i **HackerScript**, napisany w H#.

## Budowanie

    bit build --release
    sudo cp cache/build/release/bytes /usr/local/bin/

Potrzebne: `h#` 1.0, `bit`, `g++`, `curl`, `tar`, `git`.

## Użycie

    bytes new app                 # H#
    bytes new app2 --lang hs      # HackerScript
    bytes run -- arg1 arg2        # język wykrywany automatycznie
    bytes add colors              # zależność z indeksu bit
    bytes remove colors
    bytes toolchain install h#@1.0
    bytes toolchain list
    bytes doctor

## Cross-kompilacja (przez Zig)

    bytes targets
    bytes build --release --target aarch64-linux
    bytes build --release --all-targets     # lista z [cross]
    bytes cc --target riscv64-linux -- main.c -o main
    eval "$(bytes env aarch64-linux)"       # CC, CXX, AR dla innych narzędzi

Zig: z `BYTES_ZIG`, z PATH, z `python3 -m ziglang` albo pobierany z ziglang.org.

## Manifest `Bytes.hk` (ma pierwszeństwo przed `Bit.hk`)

    [package]
    -> name => app
    -> version => 0.1.0
    -> lang => h#            ! h#, hs lub auto

    [toolchain]
    -> h# => 1.0
    -> zig => 0.15.2

    [cross]
    -> targets => [x86_64-linux-musl, aarch64-linux-musl]

    [dependencies]
    -> colors => newest
    -> mylib
    --> path => ../mylib

    [commands]
    -> hello => echo hello

    [hooks]
    -> pre-build => echo start

Zmienne: `BYTES_HOME`, `BYTES_HSHARP`, `BYTES_HACKERC`, `BYTES_ZIG`, `BYTES_INDEX`.

## Ograniczenia

- H# 1.0 nie buduje programów dla Windows (runtime POSIX); na Windows użyj WSL.
- H# i HackerScript są pobierane tylko dla Linux x86_64.
- `[system-dependencies]`, workspace i `publish` z bit nie są zaimplementowane.
- Pobrane kompilatory nie mają publikowanych sum; bytes zapisuje własną przy instalacji.
- `--isolated` (root, Linux) i cross HackerScript nie były testowane.

## Poprawki bibliotek w `vendor/`

- `git`: dodany `src/oid.h#` (kopia `old.h#`) — w repozytorium go brakuje.
- `container`: zmienione nazwy kolidujących funkcji w `src/lib.h#`.
