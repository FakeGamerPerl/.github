# FakeGamerPerl

Modern, FFI-based Perl bindings for game and graphics libraries.

This organization is the home for my 'FakeGamerPerl' projects: small, independently buildable CPAN distributions that
make useful C libraries available to Perl without writing XS. The goal is to keep the native library, the binding
layer, and the user-facing API cleanly separated—and to make the result easy to install, test, and demo on Windows,
Linux, and macOS.

You'll also find games I've written here.

## Why?

Free will.

Perl is a surprisingly good glue language for games and tools: asset pipelines, editors, mod loaders, visual novels,
prototype engines, and test harnesses all benefit from fast access to native libraries. Most existing Perl game
bindings are old XS wrappers tied to obsolete library versions. I wanted to change that.

## Projects

| Repository | CPAN | Alien provider | What it provides |
| --- | --- | --- | --- |
| [`SDL3.pm`](https://github.com/Perl-SDL3/SDL3.pm) | [`SDL3`](https://metacpan.org/dist/SDL3) | [`Alien::SDL3`](https://github.com/Perl-SDL3/Alien-SDL3.pm) [[CPAN](https://metacpan.org/dist/Alien-SDL3)] | SDL3 plus image, mixer, and TTF bindings |
| [`Raylib`](https://github.com/FakeGamerPerl/Raylib.pm) | [`Raylib`](https://metacpan.org/dist/Raylib) | | A simple and easy-to-use library to enjoy videogames programming |
| [`Game::PhysicsFS`](https://github.com/FakeGamerPerl/Alien-PhysFS) | [`Game::PhysicsFS`](https://metacpan.org/dist/Alien-PhysFS) | | A virtual filesystem for ZIP/7z/GRP/WAD-style asset loading |

## Contributing

Useful contributions include:

- Issue reporting.
- New bindings for small, stable C libraries available from xrepo or elsewhere.
- Documentation.
- Unit tests and short examples that run with or without a game loop.
- Benchmarks comparing equivalent FFI strategies against the same library build.

Please open an issue if you have *any* issues installing or using any of my projects.

PRs should be written by a human being.

## License

Each distribution carries its own license file. The Perl code is generally Artistic 2.0; bundled or downloaded native
libraries keep their upstream licenses.

Unless stated, I am not affiliated with the upstream projects.
