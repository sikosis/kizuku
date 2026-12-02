# Kizuku

kizuku (japanese: "to notice/to build") is a small native C++ terminal helper
for Haiku. It creates executable interactive build files and optional Git helper
scripts, using `hum` throughout when it is available.

## Requirement

- `hum` for enhanced Kizuku prompts and generated scripts
- `git` for Git update and commit/push operations

see: https://github.com/sikosis/hum/

## Build on Haiku

```sh
make
./kizuku
```

The Makefile compiles each C++ source into an object file before linking the
`kizuku` executable, allowing Shinko to monitor per-file build progress.

The wizard asks for a project name, working directory, output filename and the
update-code, clean, build, test, and run commands to include. When `hum` is in
`PATH`, Kizuku uses its styling, input, confirmation, and directory-picker
commands. Without `hum`, Kizuku falls back to ordinary terminal prompts. The
default project directory is derived from the project name under `/boot/home/`.
Each generated project receives a numeric title colour selected from the full
1–255 terminal palette. Step headings use one of twenty-two grouped themes selected
during generation:

- **Kizuku** — the original amber, orange, and plum palette
- **Coast** — cool cyan, blue, and violet tones
- **Sakura** — pink, magenta, and purple tones
- **Forest** — leaf, moss, and deep evergreen tones
- **Sunset** — gold, orange, red, and violet tones
- **Lavender** — pale lilac through deep purple
- **Slate** — restrained grey-green and blue-grey tones
- **Desert** — sand, terracotta, burnt orange, and brown
- **Neon** — vivid green, aqua, blue, violet, and pink
- **Rosewood** — soft rose through deep muted burgundy
- **Arctic** — ice blue through deep ocean blue
- **Citrus** — lemon, lime, teal, blue-grey, and grapefruit

Kizuku also includes ten popular four-colour palettes from
[Coolors](https://coolors.co/palettes/popular/4%20colors):

- **Meadow Sunflower Glow**
- **Candy Floss Dreams**
- **Fiery Ice Cream Delight**
- **Golden Autumn Twilight**
- **Midnight Sun Dance**
- **Seaside Serenity**
- **Cherry Blossom Sky**
- **Cotton Candy Skies**
- **Ocean Sunset Vibes**
- **Cherry Blossom Dream**

Four-colour themes cycle their first colour back onto the fifth build role;
five-colour themes continue to assign one distinct colour to every role.

When `hum` is available the theme is selected with `hum choose`; the terminal
fallback accepts the theme name. Selecting **Random Theme** chooses one of the
built-in palettes and displays its name before continuing. The palettes are kept
together as theme data so more choices can be added without changing the step
generator.

Generated build scripts can optionally launch
`/boot/home/config/non-packaged/apps/Shinko` to display native build progress.
Kizuku passes the current project directory to Shinko, records the launched
team ID, and installs an exit trap that stops only that Shinko instance when
the build script finishes. If Shinko is not installed, the generated script
silently skips the progress overlay and continues normally. The Shinko option
defaults to No.

Build scripts can also include optional **TTFX Output**. Kizuku asks for the
text, checks `/boot/home/projects/ttfx-haiku/ttfx`, and pipes the safely escaped
text into `--random-effect`. The TTFX option defaults to No.

Choose **Add Custom Title** to enter a title and have Kizuku render it locally
with the seven-row DiamFont ASCII font. The generated multiline title is safely
quoted in an `echo` command and piped to TTFX with `--random-effect`. This works
offline and does not require FIGlet to be installed. New-build generation also
offers the custom-title option, defaulting its text to the project name.

## Edit an existing script

Choose **Edit an existing script** from Kizuku's opening menu. Kizuku can insert
configured `hum confirm`, `hum choose`, `hum input`, `hum file`, `hum style`,
`hum write`, or `hum spin` blocks into an existing script. The ready-made
**Git Pull Basic** template adds a styled Update Code heading, a configurable
default response, and a guarded `git pull` command. **Fancy Git Pull** runs
an existing standalone `git pull` inside a Hum spinner and then displays the
last commit's changed files. It lets you select which matching source line to
replace, preserves its indentation, and uses a configurable spinner title that
defaults to `Updating Git`.
**Git Last Commit Show** adds `git show --name-status --oneline` at the selected
source position. Generated Hum file pickers resolve the script's own directory
and open there, so they continue to work when the project is moved. The
**All or Nothing** template
collects the commands from existing styled `==> Step` blocks and copies them
into one confirmation block, allowing every command to run together or none to
run. In directory pickers, the right-arrow key opens the highlighted folder and
Enter selects it.
Hum input defaults are displayed as placeholders, so they do not need to be
deleted before typing. Hum confirm blocks ask whether **Yes** or **No** should
be the default response, with **No** selected by default. After the block is
configured, the insertion picker shows the current script as a navigable list.
Selecting a source line inserts the block immediately before that line; **End
of script** appends it, and **Cancel** leaves the file alone. Without Hum, the
same insertion points are shown as a numbered list.

Pass a script directly on the command line to skip the opening menu and file
picker:

```sh
kizuku ./build.sh
```

After each successful change, Kizuku shows an end-of-edit menu. **Edit script**
opens the changed file in Nano, waits for the editor to close, and returns to
the same menu. **Run script** replaces Kizuku with the executable script, and
**Close** exits normally. When
`/boot/system/non-packaged/bin/wombat` is executable, **Wombat script** is also
shown. It runs Wombat interactively with the edited script, waits for Wombat to
finish, and then returns to the same end-of-edit menu. Developers can override
the detected executable with `KIZUKU_WOMBAT_PATH` when testing another build.

Kizuku previews the block and asks for confirmation before editing. It writes
through a temporary file, atomically replaces the original, and preserves the
original file permissions.

Choose **Check Hum Confirm Status** to list each source line containing a
`hum confirm`, including its current default status. Select a line and choose
**Yes** or **No** to add `--default=yes` or `--default=no`, or replace the
existing default option. Kizuku previews the exact before-and-after lines before
changing the script.

Choose **Update Script Version** to list version text such as `v0.2` with its
source line and column. Select an occurrence, then increment or decrement it by
exactly `0.1`. Decimal arithmetic is performed without floating-point rounding,
the selected line is previewed before writing, and versions cannot be reduced
below zero.

Choose **Update Title** to find styled Hum titles ending in `Builder v<version>`.
Select a matching title and enter a new project name; the current name is shown
as the placeholder and is retained when Enter is pressed. Kizuku changes only
the project-name portion, preserving the Hum styling, `Builder` label, and
version.

Choose **Output to Log** to enter a log filename and select a command line to
redirect with `> <log-file> 2>&1`. The filename prompt defaults to `output.log`
when Enter is pressed, and names containing spaces or shell characters are
safely quoted. Blank lines and comments are omitted from the selector, and
Kizuku previews the changed line before updating the script.

Choose **Add Shinko** to insert the complete Shinko lifecycle into an existing
build script at a selected source position. When the Shinko executable is
available, the block launches it against the script's current project
directory, records its team ID, and adds an exit trap that stops only that
instance. A missing Shinko installation does not interrupt the build.

Choose **TTFX Output** to enter text and insert a checked TTFX random-effect
command at a selected source position. Kizuku preserves the entered text as a
literal shell value, including characters such as `$`, quotes, and backticks.

Choose **Add Custom Title** to generate a multiline DiamFont title and insert
its checked TTFX command at a selected source position. The title is previewed
before the script is updated.

## Restyle an existing script

Choose **Restyle an existing script**, select a shell script and then choose any
built-in theme. In Edit, choose **Retheme Script** to use the same workflow on
the selected file. Kizuku replaces HTML-style hex colours throughout the script,
including in variables, Hum options, and embedded markup. It supports three,
four, six, and eight hex digits and preserves alpha values. It also finds `==> Step N:`
headings and renumbers them sequentially from one in source order. This
renumbering still works when a script uses numeric colours and has no theme
colours to replace. Known generated steps keep their semantic theme roles;
other repeated colours are mapped consistently through the selected palette.
Kizuku reports both update counts and asks before atomically replacing the
original file.

Kizuku can also generate a standalone POSIX shell script that stages all Git
changes, gathers a commit title and optional details with `hum`, commits them,
and optionally pushes the current branch. The Git script is located relative to
itself, so place it in the repository it should manage.

Install it for the current Haiku installation with:

```sh
make install
```

Use `DESTDIR` when creating a package staging tree.

## Build an HPKG for GitHub

Run the packaging command on Haiku:

```sh
make hpkg
```

This reuses an up-to-date executable or builds it if needed, runs the test suite,
and stages the executable and documentation. Haiku's native `package` command
creates the HPKG, and the script also writes its checksum.

```text
dist/kizuku-<version>-1-<architecture>.hpkg
dist/kizuku-<version>-1-<architecture>.hpkg.sha256
```

If tests fail after a successful build, packaging reports a warning and
continues. Running `make test` directly still returns a failing status.

The architecture is detected with `getarch -p`. The package installs Kizuku as
`/boot/system/bin/kizuku`. Upload the HPKG and its checksum to the matching
GitHub release; this workflow does not require a HaikuPorts recipe.

Set a higher package revision when rebuilding the same application version, or
override the packager identity if needed:

```sh
PACKAGE_REVISION=2 PACKAGER="Your Name <you@example.com>" make hpkg
```

Generated release files are kept in `dist/` and are ignored by Git.

## Test

```sh
make test
```

The tests drive the wizard, check that its generated build file is executable,
validate its Bash syntax, and exercise the HPKG staging and metadata workflow
with a test package command.

## Author

- Designed by Sikosis
- Creation Date: 3rd October, 2026
