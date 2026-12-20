# FormatSmith product specification

## Product definition

FormatSmith is a local-first file conversion, processing and organization workspace controlled through a command-line interface. Its first deployment target is Termux on Android. TMUX provides a reconnectable working session; specialist command-line engines perform the actual conversions.

It is intentionally not an AI assistant. The product uses explicit commands, documented rules, capability checks, offline help, testable workflows and user-approved operations. It does not invent conversion routes, silently upload files or claim unsupported features are available.

## Product rules

1. Keep source files unless a user explicitly requests a destructive operation.
2. Never silently overwrite an output.
3. Show the selected engine and planned output before long-running or batch work.
4. Check format compatibility and required engines before execution.
5. Keep settings and job records between sessions.
6. Separate persistent records from caches and temporary work.
7. Prefer offline operation; external services are opt-in extensions only.
8. Use a consistent command grammar and plain-text output that works over SSH and in Termux.
9. Offer JSON output for scripts and automation as the CLI grows.
10. Treat plugins as untrusted until reviewed, tested and explicitly enabled.

## Main work areas

### Convert

- Inspect a proposed conversion route before running it.
- Convert one file or a folder.
- Choose output folder and filename.
- Choose engine-specific quality, codec and metadata options when supported.
- Preserve original files by default.
- Verify output existence and basic integrity.
- Save an operation record and repeatable recipe.

### Process

Planned tools are grouped by file family rather than mixed into one oversized command:

- Images: resize, crop, rotate, flip, recompress, format conversion, thumbnails, contact sheets, frame extraction, watermarks and metadata inspection.
- PDF: merge, split, rotate, reorder, extract pages, add page labels, compress, inspect metadata, render pages and extract text.
- Documents: convert supported office and markup files, inspect document properties, extract text, compare documents and normalize text.
- Audio: transcode, trim, join, split, normalize, inspect streams, change sample rate and extract metadata.
- Video: transcode, trim, join, extract audio, render thumbnails, extract frames, inspect streams and work with subtitles.
- Archives: create, list, test and selectively extract supported archive types.
- Data: validate, format, minify and convert structured text formats; inspect SQLite databases.
- E-books: inspect metadata, convert supported book formats and manage covers when the installed engine supports it.
- Fonts: inspect metadata and convert only between formats supported by the selected engine.
- 3D: inspect, convert and simplify supported mesh files through optional specialist engines.
- Specialist: optional OCR, subtitle, scientific image and medical image adapters.

### Library

A local catalogue can be enabled by the user. It should support:

- Search by path, filename, extension, size, date, detected type and user tags.
- Saved collections such as `school`, `photos`, `documents` and `projects`.
- Bookmarks and favorite folders.
- Duplicate detection using hashes.
- Optional similarity detection for selected media types.
- File inventory export.
- Index refresh and removal of records for files that no longer exist.

Indexing must be opt-in and scoped to folders selected by the user. By default, FormatSmith stores job metadata and does not scan the entire device.

### Workflows

A workflow is a saved, inspectable sequence of operations. It should support:

- Named steps and clear input/output paths.
- Conditions based on extension, size or detected type.
- Dry-run preview.
- Per-step success and failure states.
- Retry rules for safe repeatable steps.
- Output manifests.
- Import and export in a documented text format.
- Versioned workflow definitions.

A workflow must not execute arbitrary shell text from an imported file. Each operation should map to a registered, validated command.

### Job desk

- Queue, start, pause, resume and cancel operations where the engine allows it.
- Show progress, elapsed time, output path and recent log lines.
- Limit concurrency based on configured device resources.
- Record completed, failed, cancelled and interrupted jobs.
- Restart interrupted jobs only when the operation is safe to repeat.
- Keep a job receipt that records source fingerprint, engine, version, options and output fingerprint.

### Support center

The built-in support center is deterministic and offline-first:

- First-run setup checklist.
- Installation and storage-permission checks.
- Engine discovery and capability explanations.
- Error-code catalogue with likely causes and tested remedies.
- Guided command builder that displays the command before execution.
- Tutorials with sample files and expected results.
- Self-checks and a local diagnostic report.
- Backup and restore walkthrough.
- Developer handbook and extension templates.
- Report export that excludes file contents and asks the user to inspect it before sharing.

### Developer workshop

- Scaffold a plugin or converter module.
- Define a capability manifest with formats, operations, engine requirements and limits.
- Validate module metadata.
- Run unit tests and sample-file tests.
- Run engine compatibility checks.
- Generate command and format documentation.
- Produce a development report.
- Keep extensions disabled until explicitly enabled.

## Distinctive features

These are intended to distinguish the product through practical engineering rather than marketing claims.

### Conversion receipt

Every successful operation receives a stored receipt containing:

- Source path and source fingerprint.
- Output path and output fingerprint.
- Requested operation and options.
- Engine name and version.
- Start time, finish time and duration.
- Verification result and warnings.

Receipts make work repeatable and make it easier to explain why two outputs differ.

### Capability map

The format registry should show actual routes available on the current device. It should distinguish:

- Supported and tested.
- Supported by an installed engine but not yet tested by FormatSmith.
- Optional engine missing.
- Unsupported route.
- Lossy or feature-limited route.

### Preview plan

Before execution, show expected inputs, output path, required engine, known limitations, overwrite behavior and estimated resource requirements when measurable. Estimates must be labeled as estimates.

### Safe staging

Batch outputs should be written into a staging location. After validation, they can be moved into the final output folder. Failed jobs should not leave misleading final files.

### Device profile

A device report records the installed engines, architecture, available storage and configurable resource limits. It supports local troubleshooting and compatibility decisions without uploading device information.

### Work journal

File operations that can be reversed, such as rename, move and tag changes, should create a journal entry with an undo action. Conversion itself is not automatically reversible; the source is retained instead.

## Interface design

- Plain, readable terminal layout.
- Optional compact and expanded dashboard modes.
- Color is optional and must not carry meaning by itself.
- No fake assistant persona, animated AI branding or exaggerated status labels.
- Keyboard-first navigation with a normal command-line fallback.
- Clear prompts before destructive actions.
- Progress messages that remain understandable without a full-screen terminal.

## Release criteria

A feature is not marked stable until it has:

1. A declared input and output format range.
2. An engine/dependency check.
3. Tests using valid, invalid and edge-case files.
4. Output verification appropriate to the format.
5. A documented behavior for failure and interruption.
6. A help entry with examples and known limitations.
7. Tests on the target Termux environment when the feature is advertised for Android.
