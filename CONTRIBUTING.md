# Contributing to FakeGamerPerl

First off, thanks for taking the time to contribute. The FakeGamerPerl organization maintains pure-Perl FFI wrappers and gamedev related projects. This file applies to all repositories in the organization; individual repositories may extend it.

## Code of Conduct

Everyone interacting with the project — maintainers, contributors, and users is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Reporting Bugs

1. Search the issue tracker first — someone may have already reported it.
2. Use the issue template and fill in every field that applies.
3. Include, at minimum:
   - Perl version (`perl -v`) and platform (`$^O`)
   - The exact error output (from `STDERR` / the SDL log / etc.)
   - A minimal, runnable script that reproduces the problem

## Requesting features

The FFI wrappers attempt to mirror the upstream API so most "features" are a matter ofexporting the right functions, types, and constants. Before asking for features, be sure to check the upstream project's documentation to see if the underlying functionality already exists.

## Setting up a Development Environment

The wrappers here are pure Perl over [Affix](https://metacpan.org/pod/Affix).

```sh
# From a checkout of SDL3.pm
cpanm --installdeps .
perl Build.PL
./Build
./Build test
```

To run the demos against a working checkout instead of an installed module:

```sh
# Windows (Strawberry Perl)
$env:PERL5LIB = "path\to\SDL3.pm\lib;path\to\SDL3.pm\blib\lib"
perl eg/basics/synopsis.pl
```

## Style

- Perl 5.40 features (`use v5.40`) are preferred in new code.
- Follow the existing style; `perltidy` with the repository's `.tidyallrc` should produce a clean diff.
- Add comments where the FFI plumbing is non-obvious — marshalling structs, pointer lifetimes, and platform quirks deserve an explanation.
- Keep the `Changes.md` file updated for user-visible changes.

## Pull requests

1. Fork the repository and create a branch off `main`.
2. Make focused changes; a pull request should do one thing.
3. Run the test suite (`./Build test`) and add tests for new behavior.
4. Keep the commit message descriptive:
   `Short summary of the change`.

   ```text
   Bind SDL_RenderReadPixels and friends

   Exposes the render target read-back functions under the :render tag,
   including a test for surface round-tripping.
   ```

5. Open the pull request against `main` and fill out the template.

Small, well-scoped contributions are reviewed and merged faster than large rewrites. If you are unsure whether an idea fits, open an issue first and ask.

## Licensing

By contributing, you agree that your contributions are licensed under the organization's licenses (see [LICENSE](LICENSE)) and the license of the individual repository you are contributing to.
