# DOIT Opuscar Import Audit

**Audit date:** 2026-12-02  
**Status:** Remote Git import integrity: PASS. Local runtime, LFS-object inventory, and secret scan: NOT YET VERIFIED.

## 1. Repositories

- Source: https://github.com/lemomo-ai/lemo-opuscar
- Destination: https://github.com/doituznote-cmd/DOIT-CARTOON-OPUSCAR
- Destination is confirmed by GitHub as a fork (`fork: true`) whose `parent` is `lemomo-ai/lemo-opuscar`.
- Destination visibility: public.
- Default branch: `main`.
- The upstream repository was not modified by this import.

## 2. Commit and Git tree identity

- Source `main` HEAD: `439b98af08b04400f8fd8a8dd19cd773c0c96532`
- Destination `main` HEAD: `439b98af08b04400f8fd8a8dd19cd773c0c96532`
- Source root tree SHA: `cf30111e8dd13de5e1a093bfec058073efd85b5c`
- Destination root tree SHA: `cf30111e8dd13de5e1a093bfec058073efd85b5c`
- Recursive tree entries: 4,672 in each repository.
- Recursive tree breakdown: 3,950 blob/file entries and 722 tree/directory entries in each repository.
- Recursive tree response was not truncated.
- Result: PASS. Identical commit SHA and identical recursive Git tree SHA establish that the tracked paths and Git blob identities at the imported `main` snapshot match exactly. The GitHub Fork preserves the shared commit ancestry.

## 3. Branches and tags

Both repositories expose the same two branches and their HEAD commit SHAs:

| Branch | Commit SHA | Result |
|---|---|---|
| `main` | `439b98af08b04400f8fd8a8dd19cd773c0c96532` | identical |
| `directory` | `681d6caddf0b08ea47dd75244df9123af0c4efb7` | identical |

Both repositories expose the same six tags and target object SHAs:

| Tag | Target SHA |
|---|---|
| `assets` | `cfcaa1559ee3b5bdb17af8df12d688b7402210ce` |
| `films` | `cfcaa1559ee3b5bdb17af8df12d688b7402210ce` |
| `site-media` | `9eb7739a0fca4c6990fe966cb8b87b1930f7193a` |
| `thanks` | `e3cb16f63768c68693ff0e15171d6e755457cc32` |
| `v2.0.0` | `2a7b7391fb9c6af5b05d3e4a621f05029ea0faa5` |
| `web` | `cfcaa1559ee3b5bdb17af8df12d688b7402210ce` |

Branch and tag comparisons: PASS.

## 4. File and asset completeness

- Git-tracked file/blob entries: 3,950.
- Git tree/directory entries: 722.
- Recursive tree entries: 4,672.
- The same root tree SHA is present in source and destination, so all tracked paths and blob object IDs at this snapshot are identical.
- GitHub's fork-creation UI separately reported 1,688 files; the recursive Git Trees API provides the reproducible count used in this audit (3,950 blob entries).
- Root-level README blob SHA was also identical: `738eb10249d596d33153663f68095cf6061e5bac`.

No individual file was selectively copied or rewritten by the import.

## 5. Git LFS and secrets

- The checked-in `.gitattributes` contains only the rule `*.sh text eol=lf`; it contains no `filter=lfs` rule.
- This is evidence that the repository does not configure Git LFS through its checked-in attributes at this revision.
- A local `git lfs ls-files` / LFS object download audit has not been run. Therefore LFS-object completeness is marked NOT VERIFIED rather than assumed.
- A dedicated secret-scanning pass over the full repository has not been run. The GitHub Fork operation did not intentionally copy local credentials or inject any secrets, but the repository contents have not yet been certified secret-free.

## 6. License and attribution findings

The repository's `LICENSE`, `LICENSES/`, and `REUSE.toml` are present in the imported tree. The project is not governed by one blanket licence:

1. **Code:** MIT, for the project's licensable code in `core/`, `tools/`, `styleboard/`, `plugin/`, and demo code as scoped by `LICENSE`.
2. **Documentation and style prompts:** CC BY-NC 4.0. A narrow additional permission allows the user and the people working with them on a film (staff, contractors, client) to read, follow, copy and adapt the docs to make their own films, including commercial/client films, and include the docs or adapted versions in that film's project files. This does not permit redistributing those docs/adaptations to others beyond that project team/files or selling them. Other commercial use of the docs requires a commercial licence from LemoLab.
3. **Project demo films, posters, stills and subtitles:** generally CC BY 4.0 for licensable contributions, with third-party elements remaining under their own terms and attribution requirements.
4. **Third-party components and media:** retain their own terms. `REUSE.toml` and each demo's `CREDITS` must be checked before reuse.
5. **Excluded material:** six specified demo voice tracks are not covered by the project's CC BY grant; Anthropic's Clawd character and third-party interfaces, marks, names and logos are not licensed by this project. Reuse requires separate permission or another valid legal basis.
6. **Contributed styles:** Memphis Diorama (EianLu) and Crayon World 3D (2nd1st) carry their respective author attribution and scoped terms.

The copyright notice identifies SecondFirst Pty Ltd, trading as LemoLab, as the holder of Lemomo's copyright since 23 November 2026. Creating this fork does not transfer the original copyright or make the imported code, documentation, artwork, or third-party assets exclusively owned by DOIT.

**Commercial-use caution:** DOIT may use the MIT-licensed code under MIT terms and may use the documented narrow film-making permission for its stated purpose. Do not package, sell, sublicense, or redistribute the CC BY-NC documentation/style prompts or adapted versions as a commercial product/service without a separate commercial licence. Review third-party credits and exclusions for every asset/voice/character used.

## 7. Initial dependency and Windows launch review

The checked-in `package.json`, requirements files, and `plugin/skills/lemo-opuscar/scripts/setup.sh` indicate:

- Node.js: `>=20`; npm is used by the setup script.
- JavaScript packages: `playwright-core` and `three`.
- Browser: Playwright's `chromium-headless-shell` is installed by setup.
- Python core environment: Python 3.11+ or `uv`; core packages include numpy, scipy, soundfile, soxr, pillow and fonttools.
- Voice tier: `kokoro-onnx`, `edge-tts`, `faster-whisper`, and `av&lt;19`; the script comments specify Python 3.11–3.13 for kokoro-onnx.
- Music tier: `numba`; sample libraries are fetched separately when required.
- FFmpeg: the setup script checks for FFmpeg 7+.
- Windows: setup is a POSIX shell script and contains explicit Git Bash/Windows handling. Use Git for Windows' Git Bash; preserve LF for `*.sh` as defined by `.gitattributes`.
- Kokoro is described as offline TTS; Edge TTS is online. Whisper speech checking uses faster-whisper. Voice model assets are fetched only when the voice tier is requested.
- No minimum RAM or GPU requirement is specified in the reviewed manifest/setup files. Do not infer one without testing.
- No paid API has been configured or purchased as part of this import.

Suggested local setup from Git Bash at the cloned repository root:

```bash
git clone https://github.com/doituznote-cmd/DOIT-CARTOON-OPUSCAR.git
cd DOIT-CARTOON-OPUSCAR
git remote add upstream https://github.com/lemomo-ai/lemo-opuscar.git
git remote -v
node --version
npm --version
python --version
ffmpeg -version
sh plugin/skills/lemo-opuscar/scripts/setup.sh deps
```

Optional packages, only when needed:

```bash
sh plugin/skills/lemo-opuscar/scripts/setup.sh deps voice
sh plugin/skills/lemo-opuscar/scripts/setup.sh deps music
```

The `upstream` command above configures the local clone's Git remote; it is not a setting stored on GitHub. The GitHub Fork parent relationship is already confirmed.

## 8. Architecture map (initial)

- Director and creative decisions: `DIRECTOR.md`.
- Technical/rendering/audio guidance: `TECHNIQUE.md`.
- Agent workflow and project conventions: `AGENTS.md`.
- Film styles and style prompts: `styles/&lt;style&gt;/STYLE.md` and each style's demo documentation/source.
- Shared rendering/toolkit: `core/` and `tools/`.
- Gallery/style browser and its build tooling: `styleboard/`.
- Claude Code skill and installation flow: `plugin/skills/lemo-opuscar/`.
- Audio and sound design: `core/audio/`, plus `requirements-music.txt` and sample-library fetch tooling.
- TTS and speech verification: `core/tts/`, `requirements-voice.txt`, and the optional voice-model fetch step.
- Export/muxing: FFmpeg is checked by setup and used by the pipeline documentation/tools.
- A separate dedicated character rig/2D skeletal animation/lip-sync subsystem has not yet been established by this import audit. Whisper is present for speech recognition/checking; do not equate that with a complete character lip-sync rig.

## 9. Outstanding checks before declaring the entire acceptance checklist complete

- Clone locally on the target Windows machine and configure/verify `origin` and `upstream`.
- Run `git lfs ls-files` and fetch any LFS objects if any are listed.
- Run a full secret scan.
- Run the documented setup and a bounded original smoke test; record actual Node/Python/FFmpeg versions, dependency outcomes, and resource use.
- Review all per-style `CREDITS` and REUSE metadata before selecting assets for DOIT's commercial production.
- Produce a more detailed runtime/module map from the full docs and source, without modifying the imported original.

No source code, style files, character assets, package manifests, or original branches were modified during the import audit. Future DOIT adaptation work must remain on separate branches and pull requests.
