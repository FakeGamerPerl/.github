# FakeGamerPerl

This organization is where I'll build Perl based game related projects. From wrappers of popular game libraries to actual games, you'll find them all here.

## Why?

Free will.

Perl is a surprisingly good glue language for games and tools: asset pipelines, editors, mod loaders, visual novels, prototype engines, and test harnesses all benefit from fast access to native libraries. Most existing Perl game bindings are old XS wrappers tied to obsolete library versions. I wanted to change that.

## Projects

| Repository                                                         | CPAN                                                        | ...what?                                                    |
| ------------------------------------------------------------------ | ----------------------------------------------------------- | ----------------------------------------------------------- |
| [`Raylib.pm`](https://github.com/FakeGamerPerl/Raylib.pm)          | [`Raylib`](https://metacpan.org/dist/Raylib)                | A simple and easy-to-use library to for game dev            |
| [`SDL3.pm`](https://github.com/FakeGamerPerl/SDL3.pm)              | [`SDL3`](https://metacpan.org/dist/SDL3)                    | SDL3 core plus image, mixer, and TTF bindings               |
| [`Alien::PhysicsFS`](https://github.com/FakeGamerPerl/Alien-PhysFS) | [`Alien::PhysicsFS`](https://metacpan.org/dist/Alien-PhysFS) | A virtual filesystem for ZIP/7z/GRP/WAD-style asset loading |

---

### Raylib.pm

Perl bindings for [Raylib](https://www.raylib.com/), the easy to use game library.

About 100 full examples are in the repo for the project or get started with the synopsis.

#### Getting Started

Install from CPAN:

```sh
cpanm Raylib
```

...and write something:

```perl
use v5.40;
use Raylib qw[:all];
use constant {
    WIDTH  => 800,
    HEIGHT => 450,
    RADIUS => 28,
    BG     => { r => 24,  g => 24,  b => 36,  a => 255 },
    BALL   => { r => 230, g => 80,  b => 120, a => 255 },
    TEXT   => { r => 230, g => 230, b => 240, a => 255 }
};
InitWindow( WIDTH, HEIGHT, 'Xeno + Affix + raylib' );
SetTargetFPS(60);
my ( $x, $y ) = ( WIDTH / 2, HEIGHT / 2 );
my ( $vx, $vy ) = ( 260, 190 );

while ( !WindowShouldClose() ) {
    my $dt = GetFrameTime();
    $x += $vx * $dt;
    $y += $vy * $dt;
    $vx = -$vx if $x - RADIUS <= 0 || $x + RADIUS >= WIDTH;
    $vy = -$vy if $y - RADIUS <= 0 || $y + RADIUS >= HEIGHT;
    BeginDrawing();
    ClearBackground(BG);
    DrawCircle( int($x), int($y), RADIUS, BALL );
    DrawText( 'Press ESC or close window to quit', 20, HEIGHT - 36, 20, TEXT );
    DrawFPS( 20, 20 );
    EndDrawing();
}
CloseWindow();
```

<p align="center">
    <img src="https://raw.githubusercontent.com/FakeGamerPerl/.github/refs/heads/main/screenshots/raylib_synopsis.gif" alt="Mesmerizing... wait, a ball can *never* fully bounce into a corner! :(" />    
</p>

---

### SDL3.pm

Perl bindings for [SDL 3](https://www.libsdl.org/), the cross-platform development library that provides low level access to audio, keyboard, mouse, joystick, and graphics hardware.

A few of the demos in the [`eg/` directory of SDL3.pm](https://github.com/FakeGamerPerl/SDL3.pm), captured live:

**[Synopsis](https://github.com/FakeGamerPerl/SDL3.pm/blob/main/eg/basics/synopsis.pl)** - the module's synopsis: a bouncing box driven by SDL3's callback-based `:main` app framework, in `basics/synopsis.pl`.

<p align="center">
    <img src="https://raw.githubusercontent.com/FakeGamerPerl/.github/refs/heads/main/screenshots/sdl3_synopsis.gif" alt="Bouncing Box Demo from SDL3's Synopsis" />    
</p>

**[Tetris](https://github.com/FakeGamerPerl/SDL3.pm/blob/main/eg/games/tetris.pl)** - a complete tetromino game with next-piece preview, landing shadow, and scoring, in `games/tetris.pl`.

<p align="center">
    <img src="https://raw.githubusercontent.com/FakeGamerPerl/.github/refs/heads/main/screenshots/sdl3_tetris.gif" alt="Tetris - A True Classic" />    
</p>

**[Particle waterfall](https://github.com/FakeGamerPerl/SDL3.pm/blob/main/eg/basics/particle_waterfall.pl)** - 1,000 particles that flow between five overlapping windows, hopping from one to the next based on SDL3 window z-order, in `basics/particle_waterfall.pl`.
<p align="center">
    <img src="https://raw.githubusercontent.com/FakeGamerPerl/.github/refs/heads/main/screenshots/sdl3_particle_waterfall.gif" alt="Particle Waterfall!!!" />    
</p>

#### Getting Started

Install from CPAN:

```sh
cpanm SDL3
```

...and write something:

```perl
use v5.40;
use SDL3 qw[:all :main];
my ( $x, $y, $dx, $dy, $ren ) = ( 300, 200, 5, 5 );

sub SDL_AppInit( $app, $ac, $av ) {
    state $win;
    SDL_Init(SDL_INIT_VIDEO);
    SDL_CreateWindowAndRenderer( 'Bouncing Box', 640, 480, 0, \$win, \$ren );
    SDL_SetRenderVSync( $ren, 1 );
    SDL_APP_CONTINUE;
}

sub SDL_AppEvent( $app, $ev ) {
    $ev->{type} == SDL_EVENT_QUIT ? SDL_APP_SUCCESS : SDL_APP_CONTINUE;
}

sub SDL_AppIterate($app) {
    $dx *= -1 if $x <= 0 || $x >= 620;
    $dy *= -1 if $y <= 0 || $y >= 460;
    $x  += $dx;
    $y  += $dy;
    SDL_SetRenderDrawColor( $ren, 20, 20, 30, 255 );
    SDL_RenderClear($ren);
    SDL_SetRenderDrawColor( $ren, int($x) % 255, int($y) % 255, 200, 255 );
    SDL_RenderFillRect( $ren, { x => $x, y => $y, w => 20, h => 20 } );
    SDL_RenderPresent($ren);
    SDL_APP_CONTINUE;
}
sub SDL_AppQuit { }
```

## Contributing to Any of These Projects

Questions and feedback are welcome as are useful contributions including:

- Issue reporting.
- Filling gaps in my wrappers.
- Documentation.
- Unit tests and short examples that run with or without a game loop.

Please open an issue if you have _any_ issues installing or using any of these projects.

PRs should be written by a human being. See [CONTRIBUTING.md](https://github.com/FakeGamerPerl/.github/blob/main/CONTRIBUTING.md) how to learn abouty the process to report bugs, set up a development environment, and submit changes.

## License

Code in this organization is generally licensed under the [Artistic License 2.0](LICENSE). Documentation, original demos, screenshots, and other non-software content is licensed under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Individual repositories may carry their own conditions so make sure you check each repository's `LICENSE` file.
