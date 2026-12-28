# rixface

My face, drawn by a PlayStation. `face.svg` is the source; `svg2ps1.py face.svg > face.hh` turns it into GPU primitives (flat and Gouraud triangles, semi-transparent quads for the visor glow, lines for the traces), and `rixface.cpp` draws them with [psyqo](https://github.com/pcsx-redux/nugget). The visor snaps from amber to green and the trace lines fill in, tail last.

`screenshot.png` is a capture from a SCPH-1001.

    git submodule update --init --recursive
    make

clangd works without setting anything up: `compile_flags.txt` and `.clangd` have the flags. It needs the submodules,
`mipsel-none-elf-g++` on `PATH` (a link to `mipsel-linux-gnu-g++` with that name will do),
and an editor that passes `--query-driver=**/mipsel-*-g*` to clangd, as `.vscode/` does.
