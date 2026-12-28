# Serial terminal grid

Read an ANSI serial transcript on stdin and print the visible page at EOF.
The default is 80 columns by 24 rows. A single `COLSxROWS` argument sets
other dimensions up to 160 by 64. Each output row ends with LF. The tool
preserves leading spaces and empty rows, removes trailing spaces and
suppresses concealed cells and terminal control sequences.

Run from the OsEmu checkout. Capture guest UART bytes separately from the
emulator stop report or a QEMU monitor. Use `--until=MARKER` before the
optional dimensions to render an intermediate screen. The marker is 1–128
literal bytes on the wire, including any control sequences. The reader
stops at the first match and includes the matching bytes in the page.
If EOF arrives first, the command exits with status 2 and no page output.

```
omega run tools/terminal/build.omg < guest.serial
omega run tools/terminal/build.omg -- 80x25 < ver.serial
omega build --build-dir build/terminal tools/terminal/build.omg
build/terminal/terminal_grid 100x40 < guest.serial
build/terminal/terminal_grid '--until=Shell> ' 80x25 < edk.serial
build/terminal/terminal_grid $'--until=\x1b[10;19H\x1b[?25h' < subiquity.serial
build/terminal/terminal_grid --ppm $'--until=\x1b[10;19H\x1b[?25h' < subiquity.serial > language.ppm
omega build --compare-tests tools/terminal/core/build.omg
omega build --compare-tests tools/terminal/build.omg
```

The last example uses Bash or Zsh quoting for Subiquity's cursor move
and cursor show sequence at the language chooser. This compares the same
screen even when two machines emit different amounts of boot output.

Place `--ppm` first to emit a binary P6 image. The default page is
960 by 480 pixels. The [rasterizer](core/raster.omg) uses a built-in
12 by 20 pixel font with ASCII, Cyrillic, selected Latin accents, arrows,
blocks and line drawing. Unsupported scalars use a placeholder. The
cursor inverts the current cell. Bold can select bright colors, faint
dims the foreground, and blink and italic have no visual effect. Use
`raster::draw` with exactly one page of packed opaque ARGB pixels or
`raster::row` with one scan line. These functions share the text reader's
parser and need no installed fonts.

## Embedding the parser

The `osemu_terminal` package at [core](core/build.omg) requires no host
services or allocation. Each UART needs a parser, a screen and a private
buffer with at least `grid::required(columns, rows)` cells for the primary
and alternate pages. Zero indicates unsupported dimensions. A screen
constructed with insufficient storage has zero rows. Keep the parser
across reads, including partial escape sequences and UTF-8 characters.

```omega
use {osemu_terminal}/grid.omg;
use {osemu_terminal}/terminal.omg;
use {osemu_terminal}/plain.omg;

mutable cells: [|grid|::Cell; 3840];
mutable page: |grid|::Screen = |grid|::create(@mutable cells[..], 80u64, 24u64);
mutable parser: |terminal|::Parser = |terminal|::Parser { .. };

|terminal|::byte(@mutable parser, @mutable page, 27u8);
|terminal|::feed(@mutable parser, @mutable page, "[2;3Hready");
let first: |grid|::Cell = |grid|::get(@page, 2u64, 1u64);
mutable line: [u8; 320];
let length: u64 = |plain|::row(@page, 1u64, @mutable line[..]);
```

Use `terminal::finish` only at EOF. It replaces any unfinished UTF-8
character and discards incomplete control sequences. Read cells through
`grid::get` because a full-page scroll rotates the row origin. Coordinates
and `page.cursor.x` and `page.cursor.y` start at zero. `page.visible`
controls cursor display. Each cell carries a Unicode scalar and a style
word. The low byte holds the foreground palette index, the next byte
holds the background, and the upper bits hold the named flags in
[grid.omg](core/grid.omg). RGB requests map to the 256-color palette.
A plain row buffer needs four bytes per column.

The parser implements cursor positioning, delayed wrap, insertion,
erasure, scrolling margins, alternate screens, DEC line drawing and
common SGR attributes. It discards OSC and other string controls.
Each scalar occupies one cell. Combining characters, wide characters,
terminal query replies, resizing, scrollback and graphics protocols are
outside this profile. The parser never sends input to the guest.

The ARM64 lab checked EDK2 shell prompts, GRUB and Ubuntu Server 24.04.5
Subiquity. The native reader and `omega run` produced the same 80 by 24
language chooser from QEMU's serial output, including multilingual labels.
