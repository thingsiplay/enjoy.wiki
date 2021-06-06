The config file is created and managed by the user.  It contains all necessary
rules with associated extensions and emulators.  The default location is at
"~/.config/enjoy/default.ini" and will be loaded automatically whenever `enjoy`
is executed.  It is in a common INI format and can be edited with any plain
text editor.

# Sections

Here is a simple and short example file.  Each section and their unique
functionalities will be described below.

```ini
[options]
retroarch = /usr/bin/retroarch
libretro_directory = /home/user/.config/retroarch/cores
fullscreen = 1

[cores]
snes = snes9x
mdwide = /home/user/.config/retroarch/cores/genesis_plus_gx_wide_libretro.so
gb = sameboy_libretro.so
gbc = sameboy

[.smc .sfc]
core = snes

[.gb]
core = gb

[.nes]
core = gb
libretro = mesen_libretro.so

[.n64 .z64]
libretro = mupen64plus_next

[/home/user/roms/psx/]
core = psx
libretro = mednafen_psx_hw_libretro.so
```

## [options] - Main Options

```ini
[options]
retroarch = /usr/bin/retroarch
libretro_directory = /home/user/.config/retroarch/cores
fullscreen = 1
```

These are for the most part the same options from the commandline interface.
To see the full list of options, run the program with `enjoy -h` for a short
overview or `enjoy --help` for a longer description.

There are a few differences when using the same option in the configuration
file.  In example the the option the program accepts multiple games, but in the
config file can only be one game at `game = path` specified.  Flags like
`--fullscreen` needs to be specified with a value of `1` or `true` in file.

Some options are not available in the file, such as `--noconfig` or `--config`.

## [cores] - Core Rules

```ini
[cores]
snes = snes9x
mdwide = /home/user/.config/retroarch/cores/genesis_plus_gx_wide_libretro.so
gb = sameboy_libretro.so
gbc = sameboy
```

These are the user defined aliases which points to the *"libretro"* cores in
*"RetroArch"*.  On the left side `snes` is the custom name and on the right
side of equal sign is the path or filename of a *"libretro"* core, in example
`snes9x`.  The part *"_libretro.so"* is optional and will be added
automatically.  If the path is relative, then the *"libretro-directory"* is
looked up.  If the directory is not specified, then the program tries to optain
it from *"RetroArch"* itself.

Core Rules can be used from commandline option as `--core snes` or are looked
up from the Extension Rules and Directory Rules.

## [.ext1 .ext2] - Extension Rules

```ini
[.smc .sfc]
core = snes

[.gb]
core = gb

[.nes]
core = gb
libretro = mesen_libretro.so

[.n64 .z64]
libretro = mupen64plus_next
```

These rules specify which emulator to run, based on the file extension of the
ROM file.  The section name contains the extensions to associate with.  There
can be multiple extensions per rule, separated by space.  Each of them has to
start with a dot, to be recognized as an Extension Rule.

It can have a rule for a core alias, which would be looked up in section
`[cores]` described above. Alternatively a path to an emulator executable can
be specified directly.  If both are present, then the `libretro` rule has
higher priority.

## [/path/to/directory] - Directory Rules

```ini
[/home/user/roms/psx/]
core = psx
libretro = mednafen_psx_hw_libretro.so
```

Any game in a folder or subfolder specified in these rules are associated
automatically with the given core and have higher priorities over Extension
Rules.  These Directory Rules are useful for extensions that are used with
different kind of ROM formats, like ".iso" or ".chd" in example.
