<div align="center">

# WinKu

**A multi-model AI agent for university learning, coding, and competitions — on Android and Windows.**

[![Website](https://img.shields.io/badge/Website-winku.top-0E8A4A?style=flat-square)](https://winku.top/)
[![Version](https://img.shields.io/badge/Version-v1.0.1%20Beta-555555?style=flat-square)](https://github.com/Excapesx/WinKu/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Android-555555?style=flat-square)](#download-and-install)
[![License](https://img.shields.io/badge/License-Apache--2.0-555555?style=flat-square)](LICENSE)

[Website](https://winku.top/) · [Download](#download-and-install) · [Quick Start](#quick-start) · [Issues](https://github.com/Excapesx/WinKu/issues) · [Provenance](#provenance)

</div>

---

## About WinKu

WinKu is a multi-model AI agent client for university coursework, programming, and project work. Android and Windows both bundle the dsh engine, bringing model conversations, learning-oriented content rendering, and device tools into one workspace. Connect your own model providers and extend the assistant with Skills and MCP tools as needed.

| Learning and understanding | Coding and practice | Models and tools |
| --- | --- | --- |
| Formulas, code, diagrams, and interactive quizzes make explanations easier to follow | Analyze problems with code and file context to support coursework and competition preparation | Chat Completions, Responses, and Anthropic Messages support, with on-demand extensions and authorized tools |

> **WinKu is currently in v1.0.1 Beta.** You must configure a model service and API key before first use; usage costs and quotas are set by your provider. Android and Windows store sessions and configuration locally and do not yet sync across devices.
>
> **Open-source provenance:** the Android client is derived from [jackwener/DSH-Android](https://github.com/jackwener/DSH-Android) (Apache-2.0) and builds on the open-source dsh engine. See [Provenance](#provenance) for details.

## Download and Install

| Platform | Version | Installer | Release notes and checksums |
| --- | --- | --- | --- |
| **Windows** | v1.0.1 · x64 | [Download Windows installer](https://github.com/Excapesx/WinKu/releases/download/v1.0.1/WinKu-v1.0.1-Windows-x64-setup.exe) | [Release page](https://github.com/Excapesx/WinKu/releases/tag/v1.0.1) |
| **Android** | v1.0.1 · arm64 · Android 10+ | [Download Android APK](https://github.com/Excapesx/WinKu/releases/download/v1.0.1/WinKu-v1.0.1-arm64.apk) | [Release page](https://github.com/Excapesx/WinKu/releases/tag/v1.0.1) |
| iOS | Planned | — | Not released |
| macOS | Planned | — | Not released |
| Linux | Planned | — | Not released |

Installers are distributed through GitHub Releases. See the [website download page](https://winku.top/#download) and [all releases](https://github.com/Excapesx/WinKu/releases) for alternatives. No release dates are set for other platforms.

### In-App Updates

When a new version is available, both platforms show a green download icon next to **Settings** at the bottom of the sidebar. Clicking it downloads the update, verifies it, and installs it. You can also check manually under **Settings → About → Check for Updates** and toggle daily background checks.

Windows users on v1.0 must install v1.0.1 manually once; later versions update in-app. Android may ask you to confirm installation permission. Updating in place preserves local chats, settings, and API keys. If the network or verification fails, retry or download manually from the release page. Maintenance details are in [docs/APP-UPDATES.md](docs/APP-UPDATES.md).

## Quick Start

1. **Install the client** matching your platform and architecture.
2. **Connect a model** under **Settings → Model Services** by entering the provider URL, model name, and API key, then selecting the model to use.
3. **Ask a question** about a course topic, a coding task, or a project goal. Add files, choose a Skill, or configure an MCP extension when needed.

Device actions require authorization when used. Models may miss constraints or produce errors; verify critical calculations, code, and citations.

## Vision and Roadmap

WinKu aims to become a learning workspace that is available whenever you need it, on phone or computer, centered on coursework, academic competitions, and hands-on projects.

- **Personalized support:** suggestions and task assistance that account for major, year, interests, and goals
- **Course learning:** built-in Skills for explanations, study planning, note organization, and exam review
- **Competition support:** assistance for mathematical modeling, programming, innovation, and entrepreneurship contests — from topic selection and research to solution design and presentation
- **Task execution:** break complex goals into actionable steps and track progress
- **Mobile experience:** designed around phone workflows for capturing questions, getting help, and following up

## Skills

Skills are organized by capability area and expanded over time. Android includes Prompt Polish and PPT Master; Humanizer is registered and pending integration.

### Writing and Expression

| Skill | Purpose | Where to use it | Status |
| --- | --- | --- | --- |
| **Prompt Polish** | Clarifies goals, constraints, and expected output while preserving intent and protecting links, commands, and code references | Tap the magic-wand button to the left of the model selector before sending | Built into Android; uses the current model configuration |
| **Humanizer** | Reduces templated phrasing, filler, and mechanical sentence patterns while preserving meaning and facts | Polishing reports, competition documents, and everyday copy | Listed for first-wave integration; not yet callable |

Prompt Polish sends one independent request and never executes the draft prompt. A successful result can be undone; the same draft cannot be polished twice in a row until edited. On timeout, failure, or a result that loses a reference, the original text is kept. A working model service is required; rules ship with the installer.

Example instruction:

> Polish the following course report to sound less AI-generated. Preserve the original meaning, technical terms, and citations, and do not add unverified claims.

### Learning

| Skill | Purpose | Where to use it | Status |
| --- | --- | --- | --- |
| **PPT Master** | Builds editable `.pptx` decks from a prompt and uploaded material, with speaker notes and illustrations | Group presentations, lab reports, defenses, and competition pitches | Built into Android and Windows; selectable from the Skill list |
| **Lecture Notes** | Transcribes recordings on-device and organizes timestamped notes by topic, with optional mind maps | Reviewing lectures, talks, and competition briefings | Built into Android and Windows; downloads an offline model on first use |

In a default session, select `ppt-master`, attach PDFs (with a text layer), DOCX, XLSX, PPTX, or plain text, and specify page count, duration, and focus. WinKu confirms an outline first by default; include "generate directly" in the request to skip that step. JPEG and PNG files can be added as attachments. Generated PPTX files can be opened or shared from the chat. Scanned PDFs need a readable text layer.

### Competitions and Campus Life

Planned areas covering competition topic selection, research, and deliverables, as well as timetables, deadline reminders, and daily campus tasks. Specific Skills will be added over time.

## Current Status

Android has a working client with chat, multi-provider model access, learning content rendering, and device capabilities. The interface and branding are being reworked, and student-focused components such as photo-based problem solving, timetables, deadline tracking, and review cards have not started.

Model runtime is unified behind a multi-provider harness supporting Chat Completions, OpenAI Responses, and Anthropic Messages. Fresh installations preselect no vendor. DeepSeek is one optional provider with no dedicated account, key path, or implicit fallback. The assistant identity is WinKu, built on the open-source dsh engine; web search requires a separately configured extension or MCP server and does not depend on a particular vendor's key.

| Platform | Status | Notes |
| --- | --- | --- |
| **Android** | Working, not yet polished | Kotlin + Compose, bundled Node-based dsh engine, device capabilities |
| **Windows x64** | v1.0 Beta | Tauri + React, bundled Node and dsh, multi-model chat, and learning components |
| iOS | Planned | Client only, no engine; capability set is a subset of Android |
| Web | Planned | Mobile-first web app, also serving as the iOS PWA shell |
| macOS | Planned | Not yet ported |
| Shared packages | Planned | Artifact renderer, design tokens, protocol types |

## Repository Layout

```text
apps/
  android/          Kotlin + Compose client (bundled dsh engine, device capabilities, learning components)
  desktop/          Windows desktop client (macOS planned)
  web/              Planned web client
  ios/              Planned iOS client
packages/           Planned cross-platform packages: artifact rendering, design tokens, protocol
docs/               Architecture, engine contracts, handover notes
```

`apps/android/` is a complete Gradle project and can be opened and built like any standard Android application.

## Build from Source (Android)

Prerequisites: JDK 21, Android SDK (compileSdk 37.2), Python 3.12, and Node.js for rebuilding the engine bundle. The Gradle build validates and packages the [PPT Master v6.8.0](https://github.com/hugohe3/ppt-master/releases/tag/v6.8.0) exporter.

```bash
cd apps/android
./gradlew :app:assembleDebug "-Pdsh.fetchShizuku=false"
```

Notes for Windows:

1. **Quote the `-P` argument**; otherwise PowerShell splits it.
2. Always pass `-Pdsh.fetchShizuku=false`, or the build tries to run `tools/fetch-shizuku.sh`, which requires bash.
3. If `python3.12` is not on `PATH`, set it explicitly with `"-Pdsh.pptMasterPython=C:/path/to/python.exe"`.

The debug APK is written to `apps/android/app/build/outputs/apk/debug/app-debug.apk` for arm64-v8a on Android 10+.

A fresh clone does not build immediately: `toolchains/` (SDK, JDK, prebuilt libnode, `engine.zip`) is not committed. Fetch the missing pieces first:

```bash
cd apps/android
native/prebuilt.sh fetch        # prebuilt native libraries
js/build-engine.sh              # engine bundle (engine.zip)
```

Alternatively, ask the maintainer for a copy of `toolchains/out/`.

## Development Resources

- [ROADMAP.md](ROADMAP.md) — planned work
- [docs/HANDOFF.md](docs/HANDOFF.md) — environment, pitfalls, and code map for new maintainers
- [CONTRIBUTING.md](CONTRIBUTING.md) — how to contribute

## Cross-Platform Strategy

| Platform | Can run the engine | Reason |
| --- | --- | --- |
| Android | Yes | Node is compiled into a `.so` and started via JNI in its own process |
| Windows / macOS | Yes | dsh is a cross-platform Node application |
| iOS | No | JIT and child processes are prohibited, so Node cannot run |

Android and desktop are engine-capable clients; iOS is a pure client with a subset of Android capabilities: chat, camera, files, and calendar, without cross-app automation.

## Provenance

**The Android client was not written from scratch.** It derives from the following open-source project:

| | |
| --- | --- |
| Upstream project | [jackwener/DSH-Android](https://github.com/jackwener/DSH-Android) |
| Upstream authors | jackwener and [contributors](https://github.com/jackwener/DSH-Android/graphs/contributors) |
| License | Apache License 2.0 |
| Relationship | Derivative work with substantial modifications |

The upstream project packages DeepSeek Harness (dsh) into an Android app: Node is cross-compiled into `libnode.so`, launched as a separate engine process via JNI, with device capabilities implemented in Kotlin and bridged to the engine over a socket. That foundation is reused and modified here.

### Changes Relative to Upstream

- Redesigned interface and branding (WinKu palette, icon, and wordmark)
- **Removed the DeepSeek account login system**; model access uses API keys and third-party providers only
- Removed the `plugin-account` plugin from the engine bundle and disabled vendor-specific routes; all models pass through a multi-protocol adapter
- Assistant identity, request User-Agent, and update channel changed to WinKu; invalid selections or initialization failures report explicit errors instead of silently switching models
- Added student-oriented interactive content rendering (charts, formulas, flowcharts, quizzes)
- Restructured the repository for multiple platforms (`apps/android`, with web, iOS, and desktop planned)

### Git History

To provide a clean starting point, upstream commit history and contributor attribution are not present in this repository's Git history. This simplification affects history display only and does not change code provenance or licensing. To compare with upstream:

```bash
git remote add upstream https://github.com/jackwener/DSH-Android.git
git fetch upstream
git diff upstream/main -- apps/android
```

**Do not merge `upstream` directly**, as that would reintroduce the upstream history. When you need an upstream fix, cherry-pick it manually with `git diff` or `git show`.

## License

Apache-2.0 — see [LICENSE](LICENSE). Upstream copyright and license notices are retained. Bundled third-party components (Node.js, dsh, Shizuku, ripgrep, and others) remain under their respective licenses.
