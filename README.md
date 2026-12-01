# Worlds Downgrader

Open newer **Adobe After Effects** projects and presets in an older version of After Effects.

AE refuses to open a project saved by a newer release ("… was created with After Effects version XX and cannot be opened with this version."). **Worlds Downgrader** rewrites the project so an older install will open it — the internal version stamp plus the data whose binary layout changed between releases — while leaving everything else byte-for-byte intact. Your original file is never modified.

Supports **`.aep`** projects, **`.aepx`** (XML) projects, and **`.ffx`** animation presets.

![Worlds Downgrader — drop projects and presets anywhere](docs/screenshot-empty.png)

Drag a batch in, pick a target on the version ladder, and convert — each file keeps its own From → To:

![Worlds Downgrader — batch conversion with per-file status](docs/screenshot-run.png)

## Features

- Drag **multiple files or whole folders** onto the window — it finds every `.aep`, `.aepx`, and `.ffx` inside.
- Pick a target from the version ladder: After Effects **2026 → 2020**.
- Batch conversion with per-file status; one bad file never stops the batch.
- Warns when a project uses a feature the older version doesn't have (3D model layers, newer track-matte picks, etc.).
- Never overwrites the original — writes a new file next to it (or to a folder you choose).

## Download

Grab **`Worlds Downgrader vX.X.X.zip`** from the [Releases](../../releases) page, unzip, and run `Worlds Downgrader.exe`. No install needed (Windows).

## How it works

After Effects decides compatibility from the `head` chunk of the RIFX project container (file-format major/minor + a build word). Worlds Downgrader stamps the exact values that AE's own *Save a Copy As (older)* produces, and — when going back to AE 2022 or earlier — trims the per-layer record from its 164-byte (2023+) form to the 160-byte form older releases expect. The result is validated by re-parsing before anything is written.

## Caveats

- A project can only be simplified so far: effects, layer types, or assets that **don't exist** in the older version will be missing or come in disabled. Worlds Downgrader flags these.
- **Keep your original.** Once you open the downgraded file in the older AE and save, anything it couldn't read is gone.
- After Effects 2021/2020 targets are experimental — test before relying on them.

## Disclaimer

Not affiliated with or endorsed by Adobe. "After Effects" is a trademark of Adobe Inc. Use at your own risk.
