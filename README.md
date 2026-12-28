<p align="center">
  <img src="assets/svg/game-mods-logo.svg" alt="game-mods logo" width="160" height="160">
</p>

<h1 align="center">game-mods</h1>

<p align="center"><strong>Game mods, trainers, and scripts with tested release builds.</strong></p>

<p align="center">
  <a href="https://github.com/edbfi/game-mods/blob/main/LICENSE"><img src="https://img.shields.io/badge/original%20code-AGPL--3.0--or--later-blue?style=flat" alt="Original code: AGPL-3.0-or-later (see licensing exceptions)"></a>
  <a href="https://github.com/rust-lang/rust" title="Rust source"><img src="https://img.shields.io/badge/Rust-000000?style=flat&amp;logo=rust&amp;logoColor=white" alt="Rust"></a>
  <a href="https://github.com/lua/lua" title="Lua team's official development mirror, updated irregularly"><img src="https://img.shields.io/badge/Lua-2C2D72?style=flat&amp;logo=lua&amp;logoColor=white" alt="Lua"></a>
  <a href="https://github.com/edbfi/game-mods/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/edbfi/game-mods/ci.yml?branch=main&amp;event=push&amp;label=CI&amp;style=flat" alt="CI"></a>
</p>

Mods for games I play. One folder per game, one subfolder per mod.

| Game | Mod | Kind | Status | Release | Nightly | Nightly scan |
| --- | --- | --- | --- | --- | --- | --- |
| Metro 2033 Redux | [trainer](metro-2033-redux/trainer/) | Windows trainer with a terminal dashboard | Experimental | [releases](https://github.com/edbfi/game-mods/releases?q=metro-2033-redux%2Ftrainer&expanded=true) | [download](https://nightly.link/edbfi/game-mods/workflows/nightly/main/metro-2033-redux-trainer-nightly.zip) | [VirusTotal][vt-metro-2033-redux-trainer] |
| Dawn of War – Definitive Edition | [munitorum-logistics](dawn-of-war-de/munitorum-logistics/) | Always-on wincondition script | Playable | [releases](https://github.com/edbfi/game-mods/releases?q=dawn-of-war-de%2Fmunitorum-logistics&expanded=true) | [download](https://nightly.link/edbfi/game-mods/workflows/nightly/main/dawn-of-war-de-munitorum-logistics-nightly.zip) | [VirusTotal][vt-dawn-of-war-de-munitorum-logistics] |

## Download

A **release** is a version of one mod picked to keep, with a version number. A **nightly** is the latest build of
`main`: every change, built and checked by the mod's tests, but not necessarily tried in-game. Each mod's README says how to install it.

Nightly downloads go through [nightly.link](https://nightly.link). If it fails, open the
[latest successful nightly run](https://github.com/edbfi/game-mods/actions/workflows/nightly.yml?query=branch%3Amain+is%3Asuccess)
and download the mod under **Artifacts** (this needs a GitHub sign-in).

Every download is submitted to VirusTotal: a release's report links are in its notes, a nightly's in the table
above and in its run's summary. A memory-patching trainer can still trip heuristic detections.

Releases from December 28, 2026 are also signed. To check one, get the `.mldsa87.sig` file next to the zip and the
[release public key](keys/release-mldsa87.pub.pem). With OpenSSL 3.5 or newer, use the release's tag and file name,
for example for the Metro 2033 Redux trainer:

```sh
openssl pkeyutl -verify -rawin -pubin -inkey release-mldsa87.pub.pem -pkeyopt context-string:edbfi/game-mods/metro-2033-redux/trainer/vX.Y.Z/metro-2033-redux-trainer-X.Y.Z.zip -in metro-2033-redux-trainer-X.Y.Z.zip -sigfile metro-2033-redux-trainer-X.Y.Z.zip.mldsa87.sig
```

<!-- The nightly workflow rewrites the links between these markers after each scan. -->
<!-- nightly-virustotal:start -->
[vt-dawn-of-war-de-munitorum-logistics]: https://www.virustotal.com/gui/file/e85c94db78bf2b8030f81eaac380653d08ecca157a1a809f593df56a02773d2e/detection
[vt-metro-2033-redux-trainer]: https://www.virustotal.com/gui/file/3532069215ac6f1d7d7f8c6d1d39c8f7929e42979497084c8ac54fda5de82054/detection
<!-- nightly-virustotal:end -->

## Develop

Each mod has a `justfile` with `test`, `build` and `package <version>`. From the repo root, `just test` and
`just build` run them for every mod. Put [uv](https://docs.astral.sh/uv/) on `PATH` for packaging and the
workflow hook. The hooks and `just ci` require prek 0.5.0 or newer.

## License

Original code by edbfi, except the Munitorum Logistics sources noted below, is licensed under the
[GNU Affero General Public License](LICENSE), either version 3 or (at your option) any later version
(`AGPL-3.0-or-later`), © edbfi.

The [Munitorum Logistics sources](dawn-of-war-de/munitorum-logistics/src/) retain their existing licensing
and provenance notices, including the template's `AGPL-3.0-only` grant, game-derived catalogs and
[Easy Reinforcement credit](dawn-of-war-de/munitorum-logistics/README.md).
The bundled [REA skill](.agents/skills/reverse-engineer-anything/) remains under its
[MIT license](.agents/skills/reverse-engineer-anything.LICENSE), © 2026 morluto.
Dependencies retain their own licenses.
