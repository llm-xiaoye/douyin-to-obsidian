# douyin-to-obsidian

Turn Douyin videos, image posts, and collections into structured notes in your Obsidian vault. This `/dy` skill runs in **cc-connect with Claude Code**: Python retrieves and validates source material, performs local transcription/OCR, deduplicates works, and commits files. The model in your current session writes the notes.

The repository overview is in English. Skill instructions, runtime messages, generated notes, and interview questions remain in Chinese.

## Features

- Import one work, a share message, multiple links, or new works from explicitly selected collections.
- Transcribe videos locally with MLX Whisper. Extract image text with Apple Vision and have a vision-capable model review every original page.
- Create topic-based learning notes with explanations, evidence, model commentary, and self-tests.
- **Interview question bank:** when the original title, caption, transcript, or OCR contains `面试`, `/dy` also creates or merges interview questions. Similar questions are reviewed before merging; stale target hashes are rejected.
- Save each work's knowledge note, interview questions, image attachments, index, and import log in one transaction. Later failures do not roll back previously completed works.
- Use concise titles (usually 12–36 characters, maximum 60) and exactly five distinct tags.
- Deduplicate by work ID, including notes renamed or moved by the user. Existing notes and personal additions are preserved.
- Track batch progress, incomplete listings, bounded recovery attempts, and retry links.

`/dy` processes only the works or collections submitted in the current request. A single work never triggers an author-wide import. Existing works are skipped; this update does not automatically backfill their interview questions.

This is not an unattended summarization service: running Python alone does not generate knowledge prose. The host needs file reading/writing, command execution, and image viewing capabilities. Platform restrictions, network failures, and account permissions can still prevent access.

## Requirements

| Component | Requirement |
| --- | --- |
| OS | Apple Silicon macOS; Intel Macs, Windows, and Linux are not fully supported or validated |
| Python | Python 3.12, supplied as an absolute interpreter path |
| Node.js | Available locally for F2's JavaScript signing |
| Chrome | Installed with your own profile; private collections require a signed-in Douyin session |
| OCR toolchain | Xcode Command Line Tools, including Swift and xcrun |
| Host | A configured cc-connect workspace using Claude Code |
| Obsidian | An existing writable vault; no additional Obsidian plugin required |

Configure your model provider and channel using the [cc-connect documentation](https://github.com/chenhg5/cc-connect) first. This installer only configures the skill, command, and routing hook. If needed, install the macOS tools with `xcode-select --install`.

## Download

Use Code → Download ZIP on GitHub, or clone the repository:

```sh
git clone https://github.com/llm-xiaoye/douyin-to-obsidian.git
cd douyin-to-obsidian
```

[Tagged releases](https://github.com/llm-xiaoye/douyin-to-obsidian/releases) provide versioned snapshots. Changes on `main` are available by cloning or downloading `main`; publishing a commit does not update an older release archive.

## Install

Identify your cc-connect project's actual working directory, your Obsidian vault, and the Chrome profile used for Douyin. Open `chrome://version` in that Chrome profile and copy **Profile Path**, including `Default` or `Profile 1`, not just the parent user-data directory.

Replace these paths with your own absolute paths. Keep the quotes:

```sh
DY_PYTHON="/absolute/path/to/python3.12"
DY_WORKSPACE="/absolute/path/to/cc-connect-workspace"
DY_VAULT="/absolute/path/to/YourVault"
DY_PROFILE="$HOME/Library/Application Support/Google/Chrome/Default"

"$DY_PYTHON" -B scripts/install.py \
  --workspace "$DY_WORKSPACE" \
  --vault "$DY_VAULT" \
  --browser-profile "$DY_PROFILE"
```

Optional arguments:

```text
--browser-cache-dir "/absolute/path/to/Chrome/Cache_Data"
--cache-dir "/absolute/path/to/dy-runtime-cache"
```

A custom Chrome user-data directory requires the matching `Cache_Data` path. The installer does not create a Chrome profile, copy cookies, or ask you to export credentials. The default runtime cache is `~/Library/Caches/douyin-to-obsidian`. Dependencies and the first transcription model download require disk space and network access.

The installer creates:

```text
workspace/.claude/
├── skills/douyin-to-obsidian/    # skill, isolated .venv, local config.json
├── commands/dy.md               # command generated for your paths
└── settings.json                # merged UserPromptSubmit hook
```

Existing settings are preserved and backed up before the first change. Repeating an identical installation does not duplicate the hook. Conflicting unmanaged installations, symbolic links, or manually modified commands cause installation to stop; back them up and inspect the conflict before proceeding.

For a fresh vault, the installer initializes `知识总索引.md` and `导入总日志.md` only when both are absent. Valid existing catalogs are preserved. A missing counterpart, symlink, or incompatible format blocks installation rather than overwriting your index. Initialization does not scan or migrate existing notes.

An interrupted dependency installation remains on disk for diagnosis. Save the error and move the incomplete installation to a backup location before reinstalling; it is not treated as a completed installation.

## Verify and start

Run the `doctor_command` printed by the installer:

```sh
"$DY_WORKSPACE/.claude/skills/douyin-to-obsidian/.venv/bin/python" -B \
  "$DY_WORKSPACE/.claude/skills/douyin-to-obsidian/scripts/doctor.py"
```

`ok: true` verifies local dependencies, paths, and integration. Doctor does not read cookies, download works, write notes, or prove that Douyin authentication and network access are working.

Start a **new cc-connect session** using that workspace. Allow the required tools; plan-only mode cannot complete imports. macOS may request permission to control Chrome or access local credentials. The skill reports results in Chinese; tool-status visibility is controlled by the host.

## Usage

| Message | Action |
| --- | --- |
| `/dy <work URL>` | Import the specified video or image post |
| `/dy <URL 1> <URL 2>` | Process only the supplied works, deduplicating repeated IDs |
| Share text containing `复制打开抖音` and a complete link | Route to the same incremental import flow |
| `/dy <collection name>` | Match the exact collection name and import new works |
| `/dy <collection 1>,<collection 2>` | Process multiple collections with cross-collection deduplication |
| `/dy 收藏夹ID:<numeric ID>` | Select a collection by ID when names are ambiguous |
| `/dy --list` | List collection names, IDs, and counts without importing |

Keep link requests and collection requests separate. Failure reports include the stage, full work URL, and a copyable retry command; retries are your decision. Empty audio, missing image pages, or a title alone do not qualify as successfully imported knowledge.

Interview questions are stored under `知识库/面试题库/<topic>/<subtopic>/`. Required question drafts must be complete before the corresponding knowledge note can be committed. Merge operations preserve personal additions and record covered source IDs. See the [interview-writing instructions](skills/douyin-to-obsidian/references/interview-notes.md) and [knowledge-note instructions](skills/douyin-to-obsidian/references/knowledge-notes.md) for the Chinese output formats.

## Configuration

The installed `config.json` contains local paths. `config.example.json` is a template; do not publish your personal configuration.

| Key | Purpose / default |
| --- | --- |
| `vault` | Obsidian vault generated from `--vault` |
| `python` | Installed `.venv/bin/python` |
| `cache_dir` | Batches, media, transcripts, OCR, and recovery records |
| `browser`, `browser_profile` | Chrome and the complete profile directory |
| `browser_cache_dir` | The matching profile's Cache_Data directory |
| `notes_dir` | `知识库`, required by the current topic/catalog contract |
| `attachments_dir` | `附件`, with images grouped by note |
| `review_state_file` | `.dy-review-state.json` |
| `unified_only` | `true`, using the current index and import log |
| `asr_model` | `mlx-community/whisper-small-mlx` |
| `prepare_workers` | `2`, supported range 1–3; model writing and commits remain sequential |
| `auto_browser_recovery` | `true`, bounded browser recovery after detail retrieval fails |
| `background_detail_first` | `true`, background retrieval first |
| `prefer_browser_media` | `false` |
| `close_opened_tabs` | `true`, only attempts to close matching tabs opened by this run |
| `browser_recovery_wait_seconds` | `8`, range 0–20 |
| `browser_media_timeout_seconds` | `40`, range 0–40 |

Configuration changes apply to new batches; existing batches retain their snapshots. Run doctor after changes. Avoid renaming contract-defined catalog and root folders.

## Privacy and limitations

Cookies stay in the local request process and are not exported. Audio transcription and OCR run locally, with media and recognition results retained in the runtime cache by default. Your host model reads source text and images; whether they go to a cloud provider depends on your model configuration. Original images, source links, and verified author metadata are saved in your vault.

This project adds no telemetry or separate model service. Dependencies and model weights are downloaded from their configured package, GitHub, and model repositories. Redact paths, source records, and private material before sharing diagnostics. Only process content you are authorized to access; the skill does not bypass login, verification challenges, or permissions.

## Troubleshooting

- **No `/dy` response:** confirm the workspace, open a new session, and run doctor.
- **Share text is not routed:** inspect the UserPromptSubmit hook and try explicit `/dy`.
- **Private collections fail:** check the configured Chrome profile's login; public-video access does not prove private-collection access.
- **Fresh cookies or DETAIL_UNAVAILABLE:** inspect the actual recovery stage; these errors alone do not prove an expired login.
- **Missing interview draft:** follow `interview_required` and complete `interview.json` before committing.
- **Merge conflict:** reread the question and regenerate its full merged body using the current SHA-256; never overwrite personal changes blindly.

See [validation notes](docs/validation.md), [recovery instructions](skills/douyin-to-obsidian/references/recovery.md), and [LICENSE](LICENSE).
