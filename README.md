# so_long

> A small 2D game built on MiniLibX — and then a raycaster on top of it.

**Final grade: 120%**

A tile-based 2D game: the player navigates a map, collects every collectible,
and reaches the exit in as few moves as possible. Rendering, sprites, event
handling and the game loop are built directly on MiniLibX, which provides
little beyond a window and a pixel buffer.

## Build

```sh
make          # produces ./so_long
make bonus    # produces ./so_long_bonus
make fclean
```

MiniLibX is vendored under `includes/` and builds as part of the target. On
Linux it needs the X11 development headers:

```sh
sudo apt install libx11-dev libxext-dev
```

## Usage

```sh
./so_long <map.ber>
```

Move with `W` `A` `S` `D`, quit with `ESC` or the window close button. The move
counter is printed to the terminal on each step.

## Maps

Maps are `.ber` text files made of five tile characters:

| Char | Meaning     |
|------|-------------|
| `1`  | Wall        |
| `0`  | Floor       |
| `P`  | Player      |
| `C`  | Collectible |
| `E`  | Exit        |

A map must be rectangular, fully enclosed by walls, and contain exactly one
player and one exit with at least one collectible. Invalid maps are rejected
with an error rather than crashing. Sample maps live in `includes/maps/`.

## Bonus

The bonus build adds animated sprites, an on-screen move counter, enemy
patrols, and a Pac-Man style mode with its own maps and graphics.
