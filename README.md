# HPC Releases

This repository is the archive of HPC firmware releases and release candidates.
Each release consists of three binaries (HMI, control, and iot) plus the HMI assets.
The binaries are kept here uncompressed, so a checkout can be copied onto an HMI as-is.

To update HMIs from a USB drive, copy this whole checkout onto a FAT32 drive as `hpc-releases/`: the panel offers
the release `CURRENT` names, the stable release (HPC_Firmware `hmi_provisioning/QUICKSTART_UPGRADE.md`). HMIs set up with a kit from
before 2026-11-24 look for a `releases/` folder instead, until a current kit is run on them.

Releases are created by `tools/create_release.sh` in the
[HPC_Firmware](https://github.com/NyleWaterHeatingSystems/HPC_Firmware) repository; nothing here builds anything.

## Directory Structure

```
hpc-releases/
├── CURRENT                       # Text file naming the stable release, e.g. v2.0.8
├── TESTING                       # Text file naming the release under test, e.g. v2.1.0-RC1
├── README.md                     # This document
└── versions/                     # All releases, including release candidates
    ├── v2.0.8/
    │   ├── manifest.json         # Checksums, source commit and version metadata
    │   ├── notes.txt             # Release notes
    │   ├── hmi_v2.0.8.bin        # Linux HMI binary (aarch64)
    │   ├── iot_v2.0.8.bin        # Embedded IOT chip binary
    │   ├── control_v2.0.8.bin    # Embedded control chip binary
    │   ├── assets/               # HMI assets (audio, fonts, images)
    │   ├── hmi.service, hmi-networkmanager.rules  # HMI systemd unit and polkit rule (v2.0.11 and later)
    │   ├── hpc-usb-update.py     # USB updater, installed with the app by a USB update (v2.0.18 and later)
    │   └── debs/bookworm-arm64/  # Optional: app dependency packages for that Debian release/architecture
    ├── v2.1.0-RC1/               # Release candidates are suffixed with '-RC[Candidate Index]'
    └ ...
```

A release folder is never changed after it is published. A fix gets a new version.

## manifest.json

| Field | Meaning |
|---|---|
| `release_version` | Release name (matches its folder and `CURRENT`), e.g. `v2.0.8` or `v2.1.0-RC1` |
| `release_datetime` | UTC time the release was created |
| `source_repo`, `source_commit`, `source_branch`, `source_tag` | Exactly what the binaries were built from. `source_tag` is a tag in HPC_Firmware |
| `source_provenance` | Only on releases made before source tracking (v2.0.10 and earlier): how the source commit was inferred |
| `requires_setup` | Setup the release needs, or `null`. Any value makes USB updates refuse it and ask for a full kit |
| `os` | `target`: the golden image's Debian release the app and debs are built for (`bookworm`, `trixie`). `tested_on`: `{os, image}` where it was tested on hardware, `image` being an `hpc-images` ID or `null`; `null` for an RC not yet tested. Releases before v2.0.22 have no `os` |
| `breaking_changes` | From v2.0.12-RC2: all of HPC_Firmware's `BREAKING_CHANGES.json` up to this release. A USB update warns about each change between the installed release and this one, either way, and refuses a `full_kit` one |
| `debs` | Bundled packages (target, folder, and each file's package, version, architecture and SHA-256), or `null` |
| `components` | File name and SHA-256 of each binary, plus a combined SHA-256 of the `assets/` folder. From v2.0.18, `updater` is the USB updater (`hpc-usb-update.py`), which a USB update installs along with the app |

Releases up to v2.0.8 have no assets hash, and their source commit was inferred after the fact.
Each manifest's `source_provenance` field and the release's notes say how confident that match is.
v2.0.9 and v2.0.10 were rebuilt from their tags on 2026-11-04, so their source is exact, but they are not the original binaries.

## Creating a Release

In HPC_Firmware:

1. Bump `VERSION`, commit, and push to `main`. Add an entry to `BREAKING_CHANGES.json` for anything that breaks
   across releases, in the commit that makes the change; the script checks the file and copies it into the manifest.
2. Build the HMI (aarch64), control, and iot from that commit. For the HMI, run
   `LinuxHMI/HPC_LinuxGUI/scripts/build-cross.sh`.
3. Run `tools/create_release.sh` for a final release, or `tools/create_release.sh <RC-Number>` for a release candidate.
   Add `--requires-setup <ver>` if the release needs a newer setup; USB updates then refuse it and ask for a full kit.
   Add `--debs <dir>` to bundle the app's dependency `.deb` files (see below).
   A final release needs `--tested-on <os>[:<image ID>]`, e.g. `--tested-on trixie:golden-trixie-2026-12-10`: the OS
   and golden image (its `hpc-images` ID) the release was tested on.
   The script expects this repository checked out next to HPC_Firmware; otherwise set `HPC_RELEASES_DIR` or pass `--releases-dir`.

The script refuses to run if:

- the working tree has uncommitted or untracked changes
- the release tag already exists, locally or on origin
- a final release is not on `main` in sync with `origin/main` (release candidates may come from any branch)
- `VERSION` does not match the requested version, or a binary is older than the current commit

It writes `versions/<release>/`, drafts `notes.txt` from the commits since the previous tag, points `TESTING` at the
new release, and tags the source commit in HPC_Firmware. For a final release it also offers to point `CURRENT` at it.
Then:

4. Complete `notes.txt` (see below).
5. Push the tag from HPC_Firmware: `git push origin <release>`.
6. Commit and push the new folder here, with `TESTING` (and `CURRENT`, if it changed).

## Choosing the Release in Use

Two one-line text files each hold the name of a folder in `versions/`:

- `CURRENT`, e.g. `v2.0.8`: the stable release, for the field. It is the default for `make-usb-kit.py` and
  `hpc-ssh-update.py`, and what a copy of this checkout on a USB drive installs (the panel's updater reads only
  `CURRENT`). `create_release.sh` offers to move it after a final release, never after a release candidate.
- `TESTING`, e.g. `v2.1.0-RC1`: the release under test. `create_release.sh` points it at every release it makes, so
  after a final release it names that release until the next candidate.

To try a release candidate on one unit without changing what the field gets, use `TESTING` from HPC_Firmware's
`hmi_provisioning/`:

```
./hpc-ssh-update.py 192.168.0.3 --release testing                    # over SSH
./make-usb-kit.py /run/media/$USER/<USB> --release testing --update-only   # a test USB drive
```

A test drive gets its own `CURRENT` naming the candidate, so label it: any HMI it is plugged into offers that release.

A release candidate normally reaches the field as the final release made from it. To put any release in the field by
hand, an RC included, or to roll back, point `CURRENT` at it and commit:

```
echo v2.0.8 > CURRENT
```

`CURRENT` and `TESTING` are plain files rather than a symlink because this repository travels on USB sticks, and FAT/exFAT
cannot store symlinks. For the same reason, do not rely on file permissions surviving a copy: the installer must
mark the HMI binary executable itself.

## Bundled Dependencies

A release can carry the `.deb` packages the app needs that are not already in the golden image, so it installs
offline from USB. Install them on the HMI with:

```
sudo apt install ./versions/<release>/debs/bookworm-arm64/*.deb
```

- Bundle only app dependencies (e.g. `libpaho-mqtt1.3`). System packages and configuration belong to `hmi_provisioning/` in HPC_Firmware.
- Bundle runtime packages, not `-dev` packages.
- Include the full set the app needs beyond the golden image; `apt` resolves dependencies among the local files.
- Packages are tied to the Debian release and architecture in the folder name. A release for a new Debian release
  needs a new golden image or setup (`requires_setup`).

## Release Notes

Release notes should include:

- The date of the release
- A summary of features and fixes made since the last release (changelog)
- The supported units of that release
