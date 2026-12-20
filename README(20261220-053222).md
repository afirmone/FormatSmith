# FormatSmith

FormatSmith is a local-first file conversion and processing workspace for the command line. It is designed for Termux first, with a TMUX-managed workspace and persistent local records.

This repository is a working foundation release (`0.1.0`), not a claim that every possible file format is supported. Actual conversion is provided by installed engines. The program checks for those engines and reports unavailable routes instead of pretending they work.

## What is implemented

- `fsmith` command-line interface and interactive text dashboard.
- `fsmith start` creates or reconnects to the configured TMUX session (`formatsmith` by default).
- Persistent settings in `~/.config/formatsmith/settings.json`.
- Persistent SQLite database in `~/.local/share/formatsmith/formatsmith.db`.
- Separate cache in `~/.cache/formatsmith/`.
- Command history and conversion job records.
- File detection using known byte signatures plus extension/MIME hints.
- Conversion planning and engine adapters for ImageMagick, FFmpeg and Pandoc when installed.
- Safe output handling: input and output cannot be the same path; existing outputs require explicit overwrite approval; output is written to a temporary file and moved into place after success.
- Storage status, backup, backup verification, restore with a pre-restore safety backup, and cache cleanup preview.
- Offline diagnostics and local support-report export.
- Developer scaffolding for converter and plugin modules.
- Automated basic tests.

## Termux setup

1. Install Termux from a trusted distribution source and open it.
2. Update its package index and packages:

   ```sh
   pkg update && pkg upgrade
   ```

3. Install the required tools:

   ```sh
   pkg install python tmux
   ```

4. Grant shared-storage access when you want FormatSmith to use the shared `FormatSmith` folder:

   ```sh
   termux-setup-storage
   ```

5. Move this project folder onto the device, enter it, and install:

   ```sh
   cd formatsmith_project
   bash install-termux.sh
   ```

6. Check the installation and start the workspace:

   ```sh
   fsmith doctor
   fsmith start
   ```

Optional conversion engines can be installed separately when available for the device. FormatSmith does not silently install external programs. Check availability with:

```sh
fsmith engines
```

## First commands

```sh
fsmith --help and fsmith help
fsmith detect photo.png
fsmith info document.pdf
fsmith plan photo.png --to webp
fsmith convert photo.png --to webp
fsmith history
fsmith storage status
fsmith storage backup
fsmith storage verify ~/storage/shared/FormatSmith/Backups/formatsmith-backup.zip
fsmith support diagnose
fsmith support report
fsmith dev scaffold plugin sample_plugin --into ~/storage/shared/FormatSmith/Projects
```

The default output directory is `~/storage/shared/FormatSmith/Output` when the Termux shared-storage link exists. Otherwise, the workspace falls back to the Termux home directory. Change paths with:

```sh
fsmith config set workspace ~/storage/shared/FormatSmith
fsmith config set output_dir ~/storage/shared/FormatSmith/Output
```

## Persistent data and backups

FormatSmith stores its own settings, command history, job records, and future workflow/profile/plugin metadata locally. It does not automatically copy every source file into its database. Converted outputs are regular files in the chosen output folder.

A backup includes FormatSmith settings and persistent records. It does **not** include the user's source files, converted outputs or temporary cache. Back up important output files separately. Restore asks for the exact word `RESTORE` and first creates a backup of the current application data.

## Current conversion limits

The first engine adapters are deliberately narrow:

- ImageMagick: image-to-image routes for supported formats.
- FFmpeg: audio/video routes supported by the installed FFmpeg build.
- Pandoc: document/markup routes supported by the installed Pandoc build.

PDF operations, office conversion, OCR, archive operations, ebook conversion, fonts, 3D and specialist formats are planned adapters, not implemented by this foundation release. Some conversion pairs are inherently lossy or unsupported. Check each route with `fsmith plan` before running it.

## Design principles

- Local by default; no account or online service is required for core commands.
- No AI chatbot, hidden network calls or automatic upload of files.
- External engines are discovered, not silently installed.
- Original files are preserved by default.
- Destructive actions require an explicit option or confirmation.
- Diagnostics and support reports do not include file contents.
- Plugin code is not automatically trusted or executed just because it exists in the plugins folder.

## Development

Run tests from the project directory:

```sh
python -m unittest discover -s tests -v
```

Create a module scaffold:

```sh
fsmith dev scaffold converter sample_converter --into ./plugins
```

The generated module is a template, not an installed or trusted plugin. Add real capability declarations, path validation, engine checks and tests before integrating it.

## Planned modules

The architecture is intended to grow into dedicated image, PDF, document, audio, video, archive, data, ebook, font, subtitle, 3D, OCR and database modules; batch queues; folder watchers; workflow recipes; file indexing; metadata tools; output verification; plugin manifests; and detailed compatibility tests. These should be added as tested modules rather than advertised as working before they exist.

## License

MIT. See `LICENSE`.
