# PipePipeD

**PipePipeD** is a personal, signed fork of [PipePipe](https://github.com/InfinityLoop1308/PipePipe)
(a NewPipe-based Android client) that adds **DeArrow** support and a reproducible Nix/CI
**signed-release** pipeline. It installs **alongside** the official app (distinct application ID
`wtf.pipepiped.release`, app name "PipePipeD") and tracks upstream `InfinityLoop1308/PipePipe`, staying
current by rebasing.

> This top portion documents only how **PipePipeD** differs from upstream. The complete, unmodified
> upstream PipePipe README begins at [**"PipePipe (upstream)"**](#pipepipe-upstream) further down.
>
> Maintainers: keep the *changes from upstream* list in sync with `docs/progress.md` whenever fork
> behavior changes (see `CLAUDE.md`).

## About this fork

PipePipe is a thin meta-repo: the real code lives in submodules (`PipePipeClient` is the app,
`PipePipeExtractor` is the extractor library). PipePipeD follows a **fork-only-what-we-modify**
strategy — only `PipePipeClient` is forked (to `HritwikSinghal/PipePipeClient`, branch `patch`);
the extractor stays pinned to upstream. This meta-repo's `patch` branch repoints the client
submodule at the fork and is the default branch.

The goal is to stay a thin, rebase-friendly layer on top of PipePipe: `git fetch upstream` + rebase
keeps the fork current, and all fork build changes are additive so upstream's build stays
byte-for-byte unchanged when the fork properties are absent (preserving F-Droid reproducibility).
DeArrow itself is implemented entirely in the client at the **view layer**, resolved at render time
with a fall-back to the original on any miss — it never mutates extractor models.

## PipePipeD — changes from upstream

Everything in this section is what differs from upstream; the rest of this README (below) is
upstream's, unchanged.

### DeArrow — crowdsourced de-clickbait titles & thumbnails (YouTube)
- **Replaces upstream's DeArrow.** Upstream PipePipe ships its own DeArrow from v5.5.0; PipePipeD
  removes it (one `revert(dearrow)` commit in the client) and keeps the implementation below. Both
  use the same preference keys (`dearrow_enable`, `dearrow_replace_titles`,
  `dearrow_replace_thumbnails`), so existing settings carry over. Differences that matter: ours is
  **on by default**, covers the player and the queue, keeps the original thumbnail until a
  replacement loads (upstream blanks it to a placeholder), and caches to disk.
- **Replacement titles** from the DeArrow community on every surface: feed/lists, video detail, the
  player, the now-playing queue, and info dialogs. Optional auto-formatting of SHOUTING titles.
  (Upstream removed its experimental Compose list UI in December 2026, and the fork's Compose
  DeArrow layer went with it; every list now uses the classic rows, which DeArrow covers.)
- **Replacement thumbnails** on lists and video detail (tablet landscape layout included). The
  original is always kept until a DeArrow frame actually loads, so a not-yet-generated frame never
  leaves a blank thumbnail.
- **Interactive toggle badge** — a star on each thumbnail flips that row between the DeArrow and the
  original title + thumbnail; replaced titles can also be marked with a small icon.
- **Settings -> DeArrow**: enable DeArrow, replace titles, auto-format titles, mark replaced titles,
  replace thumbnails, and "use random video frames" (random-frame fallback for videos with no
  community submission; off by default — a random frame is often less representative than the
  channel's own thumbnail), plus **clear the DeArrow cache** and links to the DeArrow site &
  privacy policy. Changing any of these takes effect on what is **already on screen**, rather than
  only on the next time a row is rebuilt.
- **Searchable replacements** — the filter box in playlists, watch history, and the subscription
  feed matches the DeArrow title a row is showing as well as the original stored one, so typing
  what you can see finds it.
- **Persistent two-tier cache** (memory -> on-disk, survives restart) with stale-while-revalidate,
  404-only negative caching, bounded transient retries, rate-limit backoff, and ahead-of-bind
  prefetching. Independent of the image cache: *Settings -> Advanced -> Download thumbnails* clears
  thumbnails only and no longer discards downloaded DeArrow titles.
- **Polite to the DeArrow API.** Every request to the single volunteer-run host goes through one of
  two fixed thread pools -- 3 for what a visible row is waiting on, 1 low-priority for background
  revalidation -- so no scroll, page load or cold start can burst it. Refreshing a stale bucket
  sends `If-None-Match`, so an unchanged bucket costs a few hundred bytes of headers instead of
  re-downloading ~17 KB. Requests are k-anonymous (hash-prefix buckets, no cookies) and identify
  the app by User-Agent.

### Instant video detail page
- Tapping a video from the feed, search, history, or a playlist renders the **thumbnail, title,
  channel, duration, and view count immediately** from the item you tapped, instead of a blank page
  for ~2 s while the full video info loads. The description, related videos, comments, and play
  controls fill in as soon as the fetch returns.

### Portrait thumbnails in lists
- Portrait thumbnails (YouTube Shorts) are **letterboxed instead of cropped** in video lists, feed,
  playlists and history, whether DeArrow is on or off. Upstream v5.7.0 added this inside its own
  DeArrow, which PipePipeD replaces, so the fork carries its own version.

### Build, packaging & release
- **Nix toolchain** for reproducible builds and a one-command signed release (see *Building &
  installing* below): `nix run .#build` / `.#debug` / `.#install`.
- **Installs alongside** the official app — distinct `applicationId` and **PipePipeD** app name.
- **Signed GitHub Actions release** (`workflow_dispatch`, keystore via repo secrets) with parallel
  debug+release builds and an auto-generated commit changelog.
- **Single universal APK** (no per-ABI splits), **R8 disabled** on the fork release, and Gradle
  build-cache stabilization for faster, more predictable CI.
- **Non-debuggable `benchmark` variant** for performance work — `nix run .#benchmark` builds
  `wtf.pipepiped.benchmark`, which installs alongside debug and release. It exists because ART
  refuses to AOT-compile a *debuggable* package: on the debug build `cmd package compile -m speed`
  reports success and silently leaves the compiler filter at `verify`, so every benchmark number
  is interpreted+JIT. The variant is added by an additive `-PforkBenchmark` block and a
  benchmark-only source-set manifest, leaving upstream's build and manifest untouched.
- **Automated performance rig** — `nix run .#emulator` boots a pinned, headless x86_64 API-36
  emulator (KVM, swiftshader, animations off, background dexopt and doze disabled) that is
  reproducible enough to A/B against, and `tools/perf/` holds the measurement harness. The
  emulator is a **separate** Nix SDK composition, so `nix run .#build` is byte-for-byte
  unaffected. See [`docs/perf-automation-plan.md`](docs/perf-automation-plan.md).

### Project layout
- Fork-only submodules: the app (`PipePipeClient`) tracks this fork's `patch` branch; the extractor
  (`PipePipeExtractor`) stays pinned to upstream. Only what we change is forked.
- Currently tracking upstream **v5.7.0**. Keeping current is a documented procedure --
  see [`docs/upstream-sync-runbook.md`](docs/upstream-sync-runbook.md).

## Building & installing (PipePipeD fork)

This fork builds via a reproducible Nix flake (Android SDK 37 + Temurin JDK 25, pinned). Clone
recursively, check out `patch`, and run the commands below from the meta-repo root with submodules
checked out (`git submodule update --init PipePipeClient PipePipeExtractor`):

| Command | What it does |
| --- | --- |
| `nix run .#build` | Build the **signed release** universal APK (PipePipeD identity). Signs when the `KEY_PATH` / `KEY_STORE_PASSWORD` / `KEY_ALIAS` / `KEY_PASSWORD` environment variables are all set; otherwise emits an unsigned release. |
| `nix run .#debug` | Build a debug-key-signed APK for fast local iteration. |
| `nix run .#install` | Install the already-built APK(s) onto a connected ADB device. |
| `nix develop` | Drop into a dev shell with the toolchain on `PATH`. |

APKs land in `PipePipeClient/app/build/outputs/apk/{release,debug}/`.

**`nix run .#install`** does not build — run `.#build` and/or `.#debug` first. It installs the
newest APK from each of the release and debug output dirs (whichever variant(s) are present) via
`adb install -r` (reinstall, keeps app data). With multiple devices connected, pick one with
`ANDROID_SERIAL=<serial>` (`adb devices` lists them). Extra flags are forwarded to `adb install`,
e.g. `nix run .#install -- -g` (grant runtime permissions) or `nix run .#install -- -d` (allow a
version downgrade).

A fresh clone:

```sh
git clone --recursive git@github.com:HritwikSinghal/PipePipe.git
cd PipePipe && git checkout patch && git submodule update --init
nix run .#build          # first run ~10-40 min (downloads the toolchain)
```

---

<hr>
<p align="center"><img src="assets/logo.png" width="150"></p> 
<h2 align="center"><b>PipePipe (upstream)</b></h2>
<h4 align="center">
An open-source Android streaming client that puts you in control.</h4>
<p align="center">Enjoy YouTube, BiliBili and NicoNico out of the box, and discover more services through <a href="https://github.com/InfinityLoop1308/awesome-pipepipe-plugins">plugins</a>.</p>
<p align="center"><a href="https://f-droid.org/packages/InfinityLoop1309.NewPipeEnhanced/"><img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png" alt="Get it on F-Droid" width="207" /></a>
<a href="https://github.com/InfinityLoop1308/PipePipe/releases/latest"><img src="assets/GitHub.png" alt="Download the latest release from GitHub" width="207" /></a>
<a href="https://apt.izzysoft.de/fdroid/index/apk/InfinityLoop1309.NewPipeEnhanced"><img src="assets/IzzyOnDroid.png" alt="Get it on IzzyOnDroid" width="207" /></a></p>
<hr>

## Features

#### Enjoy the content, skip the distractions

* Watch ad-free and skip sponsored segments on YouTube and BiliBili with SponsorBlock
* Replace clickbait titles and thumbnails on YouTube with DeArrow
* See original, untranslated YouTube titles and bring back dislike counts with Return YouTube Dislike
* Sign in to watch age-restricted and members-only videos you have access to

#### Make the player feel like yours

* Customize gestures for seeking, playback speed, volume, brightness and more
* Fine-tune fullscreen behavior, screen rotation and player controls
* Choose your preferred video quality, audio language and aspect ratio
* Pinch to zoom, lock the screen or set a sleep timer

#### Control what you see

* Block unwanted videos by keyword, channel name or channel ID
* Hide Shorts and paid content
* Filter comments by keyword, username or like count
* Refine keyword filters with regular expressions

#### Your history, yours to keep

* Keep your complete watch and search history on your device
* Filter your watch history by date to find a video you saw years ago
* Schedule automatic backups of your entire database
* Take your library and settings with you when you switch devices

#### A place for everything, in your own order

* Organize subscriptions into groups and build your own playlists
* Search, sort and filter lists throughout your library
* Drag and drop to reorder items or select several at once to manage them in bulk

#### Watch anywhere, listen anytime

* Listen in the background, switch to music mode or watch in a floating player
* View live chat and danmaku over the video or in a chat panel
* Download videos, audio and entire playlists for offline playback
* Cast to another device running PipePipe and control playback remotely

## Screenshots

| Video player | YouTube live chat | Search filters |
| :---: | :---: | :---: |
| [<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/01-player.png" alt="Spring by Blender Studio with related videos" width="248">](fastlane/metadata/android/en-US/images/phoneScreenshots/01-player.png) | [<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/02-live-chat.png" alt="Chat replay from a Gawr Gura livestream on YouTube" width="248">](fastlane/metadata/android/en-US/images/phoneScreenshots/02-live-chat.png) | [<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/03-search.png" alt="YouTube search filters with video duration options expanded" width="248">](fastlane/metadata/android/en-US/images/phoneScreenshots/03-search.png) |
| **Playlist multi-select** | **History by date** | **Scheduled backups** |
| [<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/04-playlist.png" alt="Three videos selected in the Movie Night playlist" width="248">](fastlane/metadata/android/en-US/images/phoneScreenshots/04-playlist.png) | [<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/05-history.png" alt="Watch history filtered from November 1 to November 30, 2025" width="248">](fastlane/metadata/android/en-US/images/phoneScreenshots/05-history.png) | [<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/06-backup.png" alt="Database backup schedule and subscription import options" width="248">](fastlane/metadata/android/en-US/images/phoneScreenshots/06-backup.png) |
| **Gesture controls** | **Content filters** | **Service plugins** |
| [<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/07-gestures.png" alt="Gesture settings for volume, brightness, seeking and playback speed" width="248">](fastlane/metadata/android/en-US/images/phoneScreenshots/07-gestures.png) | [<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/08-filters.png" alt="Filters for keywords, channels, Shorts and paid videos" width="248">](fastlane/metadata/android/en-US/images/phoneScreenshots/08-filters.png) | [<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/09-plugins.png" alt="SoundCloud installed and more services available from plugin repositories" width="248">](fastlane/metadata/android/en-US/images/phoneScreenshots/09-plugins.png) |


## About PipePipe

Due to differences in development philosophy, I forked NewPipe in early 2022 and began developing PipePipe independently. Since then, the two projects have evolved separately, and issues or changes in one do not necessarily apply to the other.

Making a hard fork allows us to address issues quickly and deliver frequent feature updates on our own schedule.

## Contributing

Issues and PRs are welcome. Please check for existing issues before opening a new one.

For code contributions, submit your PR to the corresponding repository:

* [PipePipeClient](https://github.com/InfinityLoop1308/PipePipeClient) - Android client
* [PipePipeExtractor](https://github.com/InfinityLoop1308/PipePipeExtractor) - Core service extraction
* [builtin-plugins](https://github.com/InfinityLoop1308/builtin-plugins) - Built-in service plugins

Anyone can create a PipePipe plugin for their favorite streaming service. It's easier than you might think!

Start with the [Plugin Template](https://github.com/InfinityLoop1308/PipePipePluginTemplate) and share your plugin through [awesome-pipepipe-plugins](https://github.com/InfinityLoop1308/awesome-pipepipe-plugins) so others can install it directly from the app.

## Donations

If you find PipePipe useful, please consider becoming a supporter on Ko-fi. Your support is important to me and helps me add more exciting new features. Every bit counts!

* Ko-fi (recommended): https://ko-fi.com/pipepipe
* Liberapay: https://liberapay.com/PipePipe
* Crypto: https://donation.pipepipe.dev/crypto

## Community

[PipePipe Wiki](https://priveetee.github.io/Docs-PipePipe) maintained by [@Priveetee](https://github.com/Priveetee)

## Special Thanks

[Priveetee](https://github.com/Priveetee) for [researching SABR](https://priveetee.github.io/Docs-PipePipe/developer-guide/introduction.html) and implementing support for it.

[AioiLight](https://github.com/AioiLight) for providing some code of NicoNico service.
