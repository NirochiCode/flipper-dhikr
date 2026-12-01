# Development

How to build, test and work on **Flipper Dhikr v1.0.3**, a native `.fap` application for the
Flipper Zero written in C.

| Topic                                         | Document                                     |
| --------------------------------------------- | -------------------------------------------- |
| Using the app                                 | [USER_GUIDE.md](USER_GUIDE.md)               |
| Modules, navigation, design decisions, format | [ARCHITECTURE.md](ARCHITECTURE.md)           |
| Hardware test checklists and results          | [HARDWARE_TESTS.md](HARDWARE_TESTS.md)       |
| Release history                               | [CHANGELOG.md](CHANGELOG.md)                 |
| Planned work                                  | [ROADMAP.md](ROADMAP.md)                     |
| Screenshot capture checklist                  | [SCREENSHOT_CHECKLIST.md](SCREENSHOT_CHECKLIST.md) |
| Screenshot files and checksums                | [screenshots/README.md](../screenshots/README.md) |
| Apps Catalog texts                            | [catalog-description.md](catalog-description.md), [catalog-changelog.md](catalog-changelog.md) |

## Requirements

- macOS or Linux with Python 3.8+
- [uFBT](https://github.com/flipperdevices/flipperzero-ufbt)
- A C compiler with AddressSanitizer/UBSan support for the host tests (`cc`, see
  `tests/Makefile`)
- Pillow, only for `scripts/check_screenshots.py`

## Supported SDKs and firmware

| Target   | SDK / firmware      | API  | Build                              | Hardware                              |
| -------- | ------------------- | ---- | ---------------------------------- | ------------------------------------- |
| Momentum | `mntm-012`          | 87.1 | ✅ no warnings, APPCHK passed      | ✅ tested (core functions)            |
| Official | `1.5.1`             | 88.2 | ✅ no warnings, APPCHK passed      | ❌ not yet tested on hardware         |

Runtime compatibility: Momentum `mntm-012` (or newer with API 87.x), or official `1.5.x`
(API 88) with the matching build. A `.fap` only runs on firmware whose API major version
matches the SDK it was built with.

## Build

```bash
python3 -m venv .venv
.venv/bin/pip install --upgrade ufbt

scripts/build.sh            # Momentum + official (SDKs go to .ufbt-momentum/, .ufbt-official/)
scripts/build.sh momentum   # only one
scripts/build.sh official
```

`scripts/build.sh` uses `.venv/bin/ufbt` if present, otherwise `ufbt` from `PATH`. Each SDK
is downloaded once (release channel) into a project-local `UFBT_HOME` (`.ufbt-momentum/`,
`.ufbt-official/`), so the global `~/.ufbt` is never modified. The Momentum SDK is fetched
from the Momentum update index (`https://up.momentum-fw.dev/firmware/directory.json`).

**Output** (one folder per app version, older builds are kept):

```
dist/v1.0.3/momentum-mntm-012/flipper_dhikr.fap   (+ BUILD_INFO.txt)
dist/v1.0.3/official-1.5.1/flipper_dhikr.fap
```

The folder name is `dist/v<app version>/<sdk>-<sdk version>/`. The app version is read from
`DHIKR_APP_VERSION` in `include/dhikr_app.h`. `BUILD_INFO.txt` records `app_version`, `sdk`,
`version`, `api` and the UTC build time. `dist/` is not tracked in git (`.gitignore`).

**Versioning:** `application.fam` sets `fap_version="1.0"`, because FAP metadata only stores
major.minor; the full version (`1.0.3`) is `DHIKR_APP_VERSION`. The Apps Catalog version 1.0
corresponds to the GitHub release v1.0.3 (see [catalog-changelog.md](catalog-changelog.md)).

**Release assets** on GitHub are named per firmware, e.g.
`flipper_dhikr-v1.0.3-momentum-mntm-012.fap` and `flipper_dhikr-v1.0.3-official-1.5.1.fap`.

### Run on the device

Install via uFBT over USB (close qFlipper first):

```bash
UFBT_HOME=$PWD/.ufbt-momentum .venv/bin/ufbt launch
```

Other installation methods (qFlipper, SD card reader) are in
[USER_GUIDE.md](USER_GUIDE.md#installation).

## Tests

```bash
make -C tests     # 74 host unit tests, AddressSanitizer + UBSan
make -C tests clean
```

- The host tests build the hardware-independent modules (`counter`, `profiles`, `confirm`,
  `feedback`, `settings_codec`, `storage`, `counter_input`, `menu`) without the Flipper SDK.
- Flags: `-std=c11 -Wall -Wextra -Werror -Wshadow -Wconversion`, ASan + UBSan.
- 74/74 pass, including all 16 feedback switch combinations.
- Screens and scene transitions are not executed on the host; they are covered by the
  hardware checklist in [HARDWARE_TESTS.md](HARDWARE_TESTS.md).

Details on test coverage and requirement IDs: [ARCHITECTURE.md](ARCHITECTURE.md#testing-and-checks).

## Static analysis

- clang `--analyze` over the logic modules: no findings.
- GCC `-fanalyzer` over all firmware sources (with the real uFBT compile flags): no findings.

## Asset scripts

| Script                        | Purpose                                                                                                     |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `scripts/build.sh`            | Momentum + official builds (see [Build](#build))                                                            |
| `scripts/generate_icon.py`    | Generates the 10×10, 1-bit app icon (crescent and star) from a fixed pixel matrix and validates the file    |
| `scripts/check_screenshots.py`| Checks qFlipper screenshots: PNG, 512×256, only the two qFlipper colours. Read-only. Requires Pillow.       |

```bash
python3 scripts/check_screenshots.py    # default: screenshots/catalog and screenshots/qflipper
```

## Project layout

```
application.fam      app manifest (appid flipper_dhikr)
src/, include/       C sources and headers (logic, storage, feedback, views, scenes)
assets/              10x10 app icon (crescent and star, see scripts/generate_icon.py)
screenshots/         unmodified qFlipper screenshots (catalog/ = Apps Catalog set)
tests/               host unit tests (make -C tests)
scripts/             build.sh (Momentum + official builds), icon and screenshot checks
docs/                USER_GUIDE, DEVELOPMENT, ARCHITECTURE, ROADMAP, CHANGELOG,
                     HARDWARE_TESTS, SCREENSHOT_CHECKLIST,
                     catalog-description.md, catalog-changelog.md (Apps Catalog texts)
```

Module responsibilities and the screen graph are in [ARCHITECTURE.md](ARCHITECTURE.md).

## Development status

| Area                                  | Status                                                                                  |
| ------------------------------------- | --------------------------------------------------------------------------------------- |
| v1.0 features                         | ✅ tested on hardware (Momentum) by the user                                            |
| v1.0.1 features                       | ✅ the 9 prioritised hardware tests passed (Momentum)                                   |
| v1.0.2 independent feedback           | ✅ 9/9 prioritised hardware tests passed (Momentum); extended checklist still open      |
| v1.0.3 menu, profile details, reset   | ✅ 9/9 prioritised release checks passed (Momentum); 15 extended single tests open      |
| v1.0.3 app icon                       | ✅ 10×10, 1-bit, pixel-checked; recognisable in the app menu (Momentum)                 |
| Build, Momentum `mntm-012` (API 87.1) | ✅ no warnings, APPCHK passed                                                           |
| Build, official `1.5.1` (API 88.2)    | ✅ no warnings, APPCHK passed                                                           |
| Host unit tests                       | ✅ 74/74 (ASan + UBSan), including all 16 switch combinations                           |
| Static analysis                       | ✅ clang `--analyze` (logic) and GCC `-fanalyzer` (all firmware sources): no findings   |
| Screenshots                           | ✅ 17 qFlipper captures of v1.0.3 (`scripts/check_screenshots.py`: 512×256, 2 colours) |
| Official firmware on hardware         | ❌ not yet tested                                                                       |
| Apps Catalog                          | Submission being prepared                                                               |

## Known limitations (development)

- In the settings file and the source code, completed sets are still called `rounds`
  (unchanged format v3).
- Host tests cover the logic, menu contents and texts, not the screens themselves; screen
  layout and navigation are checked on the device ([HARDWARE_TESTS.md](HARDWARE_TESTS.md)).

User-facing limitations are listed in [USER_GUIDE.md](USER_GUIDE.md#known-limitations).

## License

[MIT](../LICENSE)
