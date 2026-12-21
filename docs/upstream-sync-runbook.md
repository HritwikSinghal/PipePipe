# Upstream sync runbook (PipePipeD)

How to move this fork onto a new upstream PipePipe release and publish a signed
PipePipeD APK. Written to be followed top-to-bottom by someone (or some agent)
with no memory of the previous sync.

**Read this first, then `docs/progress.md`** for where the last sync stopped.

## 0. Mental model

PipePipe is a **thin meta-repo**; the app lives in submodules.

| Repo | Fork? | Our branch | Base |
|---|---|---|---|
| `PipePipe` (meta) | yes, `HritwikSinghal/PipePipe` | `patch` (default branch) | `upstream/main` |
| `PipePipeClient` | yes, `HritwikSinghal/PipePipeClient` | `patch` (default branch) | `upstream/dev` |
| `PipePipeExtractor` | **no** -- dormant, upstream-pinned | -- | -- |
| `PipePipe.wiki` | **no** -- never initialized | -- | -- |

The meta-repo `patch` branch owns only: `flake.nix`, `flake.lock`,
`.github/workflows/{ci,release}.yml`, `README.md`, `docs/`, `CLAUDE.md`,
`tools/` (the perf harness), `.gitmodules`, `.gitignore`, and the submodule
gitlinks. Everything else is
upstream's.

Two invariants that shape every step below:

- **Additive-only fork edits.** Every fork change to `PipePipeClient/app/build.gradle`
  is an end-of-file block that reconfigures `android { }` *after* upstream's DSL.
  With the `-Pfork*` properties absent, upstream's build is byte-for-byte
  unchanged. Never edit upstream's `versionCode` / `versionName` / `splits` /
  `buildTypes` lines in place -- that is what keeps the rebase conflict-free.
- **Client before meta.** Always push the client `patch` **before** the meta
  gitlink bump, or a recursive clone in the window between cannot resolve the
  gitlink.

## 1. Preflight

```sh
cd <meta-repo-root>
git fetch upstream --tags
git -C PipePipeClient fetch upstream --tags
# Every initialized submodule, whatever its remote layout (see 3b -- the extractor
# has only `origin`, and it points at upstream). Tolerant of missing remotes.
git submodule foreach 'git fetch --all --tags || true'
git status --short                       # must be clean
git submodule status
```

Bring `main` up to upstream (this should be a fast-forward; if it is not, stop
and find out why):

```sh
git checkout main && git merge --ff-only upstream/main && git checkout patch
```

Record the release target and the three pins:

```sh
git log --oneline -1 main                            # meta target, e.g. efdaf4e v5.2.5
git ls-tree main | grep PipePipe                     # upstream's client + extractor pins
git log --oneline -1 PipePipeClient                  # our current client tip
```

Upstream's client pin at the meta tag is normally the same commit as
`upstream/dev`'s tip. **Rebase the client onto the pin the meta tag names**, not
onto whatever `upstream/dev` happens to be at -- they diverge as soon as
upstream starts the next beta.

Check that every pin upstream `main` names actually exists upstream before relying on
it: `git -C PipePipeClient fetch upstream <pin>` failing with `not our ref` means it was
never pushed. At 2026-12-09 `main` sat 3 commits past v5.6.2 with such a client pin.

**Precedent (2026-12-09): syncing onto `upstream/dev` instead of a tag.** The user chose
the unreleased `dev` tip. Then no meta tag pins anything: base the meta on `main` as usual,
set the client gitlink to our rebase, and move the extractor to its `origin/main` tip (the
dev client needs extractor changes past the release pin). `release.yml` still parses the
last released version from `app/build.gradle`, so the release name understates the content;
say so in the release notes.

Tag rollback points in **both** repos (`git tag` needs `-m` here; see Gotchas):

```sh
V=<new-upstream-version>          # e.g. 5.2.5
git tag -m "Pre-rebase backup before upstream v$V sync" backup/pre-rebase-$V patch
git -C PipePipeClient tag -m "Pre-rebase backup before upstream v$V sync" backup/pre-rebase-$V patch
```

## 2. Triage the upstream diff BEFORE rebasing

This is the step that catches the silent breakages. A clean rebase does **not**
mean a working fork: upstream can refactor code our additive blocks and our CI
*read*, and git will report no conflict at all.

### 2a. Did the toolchain move?

```sh
git -C PipePipeClient diff <old-client-pin>..<new-client-pin> -- \
  build.gradle settings.gradle gradle.properties gradle/wrapper/gradle-wrapper.properties
```

- **Empty diff** -> `flake.nix` needs no change. Go on.
- **Non-empty** -> read it. Plugin versions live in `settings.gradle`
  `pluginManagement` (there is no root `build.gradle` on the 5.2.x line). A move
  in AGP / Gradle / Kotlin / JDK / `compileSdk` means updating `flake.nix`:
  `jdk`, `platformVersions`, `buildToolsVersions`, `aapt2BuildTools`. Take
  `gradle.properties` from upstream wholesale.

### 2b. Did upstream refactor anything our additive blocks depend on?

```sh
git -C PipePipeClient diff <old-client-pin>..<new-client-pin> -- app/build.gradle
```

Our end-of-file blocks hook four things. For each, confirm the mechanism still
exists and still feeds the output:

| Fork property | Hooks | Breaks if upstream... |
|---|---|---|
| `-PforkVersionName` / `-PforkVersionCode` | APK filename, `output.versionCode`, `BuildConfig.VERSION_CODE` | ...stops reading `android.defaultConfig.*` in its `androidComponents.onVariants` closure |
| `-PforkAbiFilter` | `android.splits.abi` | ...replaces the `splits { abi { } }` DSL |
| `-PforkMinify` | `android.buildTypes.release.minifyEnabled` | ...moves minification out of `buildTypes` |
| applicationId / app_name | `android.defaultConfig.applicationId`, `resValue "string", "app_name"` | ...renames or restructures the variant blocks |

> **Precedent (v5.2.5).** Upstream hoisted versioning into script-local
> `def baseVersionCode` / `def appVersionName` / `def abiCodes` /
> `stableBuildConfigVersionCode` and made its `onVariants` closure read *those*
> instead of `android.defaultConfig`. Our version override still set
> `defaultConfig`, so it kept feeding the manifest but no longer reached the APK
> filename, `output.versionCode`, or the new `BuildConfig.VERSION_CODE` field.
> Zero conflicts; wrong release. The fix -- and the pattern to prefer -- is for
> the fork block to register **its own** `androidComponents.onVariants` and
> re-derive everything from the fork properties, rather than depending on how
> upstream computed its values.

### 2c. Does `release.yml` still parse upstream's version?

`.github/workflows/release.yml` reads upstream's base version by **grepping**
`PipePipeClient/app/build.gradle`. Re-verify the greps against the new file:

```sh
GRADLE_FILE=PipePipeClient/app/build.gradle
grep -E '^[[:space:]]*(def[[:space:]]+baseVersionCode[[:space:]]*=|versionCode[[:space:]]+[0-9])' "$GRADLE_FILE"
grep -E '^[[:space:]]*(def[[:space:]]+appVersionName[[:space:]]*=|versionName[[:space:]]+")' "$GRADLE_FILE"
```

Both must print exactly one useful line. If either comes back empty the workflow
must be fixed *before* the release is triggered -- an unmatched grep yields an
empty `BASE_CODE`, and bash evaluates `$((BASE_CODE + RUN_NUMBER))` with an empty
operand as `0 + RUN_NUMBER`, so the release publishes `versionCode` = run number
(a two-digit number). That is lower than the installed build, so the APK silently
stops being an in-place update. The workflow now hard-fails on an empty parse;
keep that guard.

### 2d. How big is the conflict surface?

```sh
comm -12 \
  <(git -C PipePipeClient diff --name-only <old-client-pin>..<our-tip> | sort) \
  <(git -C PipePipeClient diff --name-only <old-client-pin>..<new-client-pin> | sort)
```

That is the exact set of files both sides touched -- the only possible conflicts.
Most fork files are new DeArrow files and never conflict.

Since v5.5.0 `<old-client-pin>..<our-tip>` also contains the old `revert(dearrow)`, which
touches every locale's `strings.xml`, so the list above overstates our surface. For the files
*our commits* touch, use `<old-revert>..patch` in the first diff instead (v5.6.0: 25 files, all
hook sites plus `app/build.gradle` and `.gitignore`).

## 3. Rebase the client fork

Since v5.5.0 upstream ships **its own DeArrow**, so the client is no longer "our
commits on upstream's pin". It is three layers:

```
<new-client-pin>                 upstream, untouched
  revert(dearrow)                ONE commit: removes upstream's DeArrow (section 3a)
    our N fork commits           replayed by the rebase
```

Never carry the old revert commit forward. It reverts only the upstream DeArrow commits
that existed at the old pin, and it conflicts whenever upstream edits its DeArrow again.
**Rebuild the revert fresh on every sync** (3a), then replay our commits on top of it:

```sh
cd PipePipeClient
OLD_BASE=$(git log --format=%H -1 --grep='^revert(dearrow)' patch)   # old revert = old base
git rebase --onto <new-revert-commit> "$OLD_BASE" patch
```

`OLD_BASE` drops the old revert from the replay range. If it comes back empty, the branch
predates v5.5.0: use `<old-client-pin>` instead. Check
`git log --oneline <new-revert-commit>..patch` shows our N commits and nothing else.

Resolve conflicts with these rules:

- **DeArrow hook sites** (`InfoListAdapter`, `StreamInfoItemHolder`,
  `StreamMiniInfoItemHolder`, `LocalItemListAdapter`, `StreamItem.kt`,
  `PlayQueueItemBuilder`, the detail page (`DetailHeaderBinder`, `VideoDetailFragment.kt`,
  `DetailActions`, see 4a), `InfoItemDialog`, `Player`,
  `BaseListFragment`, `FeedFragment.kt`, `NavigationHelper`): keep upstream's
  logic, re-apply our call into `DeArrowItemController` / `DeArrowPrefetcher` on
  top. Never mutate extractor models; never overwrite the detail page's model title
  (`vm.title` / `currentInfo.name`: share / notification / history read it).
- **`strings.xml`, `settings_keys.xml`, `ids.xml`**: take upstream's block, append
  ours. Translations (`values-*/strings.xml`) are upstream-only -- take theirs.
- **`app/build.gradle`**: take upstream's body wholesale, keep our end-of-file
  blocks, then apply whatever 2b turned up.
- **`.gitignore`, `gradle.properties`**: take upstream, re-add our lines.
- **A hook site where upstream changed the logic next to our hook**: merge both
  behaviours, never pick a side. Known hot spots from v5.5.0:
  - Detail page "already drawn" guard: since v5.6.0 upstream's own guard compares
    `header.shownUrl` (model state), so the fork's old `renderedInfoUrl` is gone. If upstream
    ever goes back to comparing the title view's text, that breaks under DeArrow -- grep for
    `detailVideoTitleView.text` reads on each sync.
  - `LocalItemListAdapter.filter`: upstream added playlist-name matching
    (`PlaylistMetadataEntry`, `PlaylistRemoteEntity`); ours routes stream rows through
    `streamEntityOf` + `DeArrowTitleMatcher`. Playlist rows go through `playlistNameOf`.
  - `InfoListAdapter.getItemViewType`: upstream reads `shownList()` (in-list filtering),
    not `infoItemList`. Take upstream's accessor, keep our `COMPOSE_SUPPORTED_TYPES`.
- **Pure "both added lines" conflicts** (imports, adjacent fields, adjacent calls) are
  union merges -- HEAD side then ours. Most conflicts in a sync are this kind.

**When upstream reverts a rewrite** (2026-12-09: the Kotlin detail page went back to Java),
each fork commit stops on modify/delete for the deleted Kotlin files. `git rm` them and
3-way-apply that commit's *old* Java hunks from the backup tag of the sync that last had the
Java file: `git show <old-commit> -- <file> | git apply -3 --index`. Git still has the old
blobs, so this merges instead of patching blind. Watch the old hunks' context for lines a
later fork commit removed (there: a stale `moveThumbnailToContainer` in `onDestroyView`,
which surfaced as a conflict twice). Prove it afterwards -- this must print nothing except
deliberate changes:

```sh
diff <(git diff -U0 <old-base> <old-tip> -- <file> | grep '^[-+][^-+]' | sort) \
     <(git diff -U0 <new-revert> HEAD -- <file> | grep '^[-+][^-+]' | sort)
```

**When upstream deletes what a fork commit depends on** (2026-12-09: the Compose UI, which an
earlier fork commit gated prefetch on), fix the commit that introduced the dependency rather
than only the last one. Otherwise every commit in between references a deleted symbol.
Detach at it, amend, cherry-pick the rest, then confirm the final tree is unchanged
(`git rev-parse HEAD^{tree}` before and after) and grep every commit for the deleted symbols:
`for c in $(git rev-list <new-revert>..HEAD); do git grep -c <symbol> $c -- app/src; done`.

**Auto-merged is not reviewed.** For every hook file upstream touched, diff the result
against the pin and confirm upstream's new behaviour survived next to our hook (v5.5.0:
multi-select's `bindSelection` in `StreamItem.kt`, `shownList()` in the adapters):

```sh
git diff <new-revert-commit> HEAD -- <hook-file>
```

Then confirm nothing was dropped:

```sh
git log --oneline <new-revert-commit>..HEAD       # expect our N fork commits, no more
git grep -l "DeArrow" -- app/src/main | wc -l     # compare against pre-rebase count
git diff <our-old-tip> HEAD -- app/src/main/java/org/schabi/newpipe/util/dearrow/
```

The last one should be empty -- the package is ours alone. The `DeArrow` file count
can rise for a harmless reason: upstream's `update_log` changelog strings mention
DeArrow in every locale. Check what any extra files are rather than trusting the count.

### 3a. Remove upstream's DeArrow (one `revert(dearrow)` commit)

**Decision (2026-10-22): keep ours, drop theirs.** Upstream's (Kotlin + coroutines) has
no Compose-UI, player or queue coverage, blanks thumbnails to a placeholder while
loading, caches in memory only, and does not limit concurrent requests to the API. It also
**cannot coexist** with ours: it defines the same classes
(`util/dearrow/DeArrowBranding`, `util/dearrow/DeArrowSettings`,
`settings/DeArrowSettingsFragment`) and the same preference and string names. The
shared pref keys are deliberate and must stay identical -- `dearrow_enable`,
`dearrow_replace_titles`, `dearrow_replace_thumbnails`, `dearrow_home_page`,
`dearrow_clear_cache` -- so a user moving between the builds keeps their settings.
Re-read upstream's DeArrow each sync for ideas worth porting, but do not merge it.

**1. Find every upstream DeArrow commit up to the new pin.** Their code is all Kotlin;
our `util/dearrow/` is all Java, so a `*.kt` pathspec selects theirs alone:

```sh
git log --oneline <new-client-pin> -- \
  'app/src/main/java/org/schabi/newpipe/util/dearrow/*.kt' \
  app/src/main/java/org/schabi/newpipe/settings/DeArrowSettingsFragment.kt \
  app/src/main/res/xml/dearrow_settings.xml app/src/main/res/values/dearrow_ids.xml
git log --oneline -i --grep=dearrow <old-client-pin>..<new-client-pin>   # mixed commits
```

At v5.5.0 the first command lists `2a7aa49bf` (the feature) and `7fbda5ef7` (a fix).
Keep both checks: the path search misses a hook edit buried in an unrelated commit,
and the message search misses a commit whose message does not say "DeArrow".

**2. Classify each commit.** *DeArrow-only* -> revert it whole. *Mixed* (DeArrow lines
inside unrelated work) -> never revert it; strip the DeArrow parts by hand. v5.5.0 had
two mixed ones: `24db7c535` (Swedish l10n, added `dearrow_*` strings) and an upstream
fix that rewrote the `DeArrowBinder.isShowingTitle` line in `VideoDetailFragment`.

**3. Build the revert on the new pin**, newest first:

```sh
git checkout -b sync-<V> <new-client-pin>
git revert --no-commit <newest-dearrow-only> ... <oldest-dearrow-only>
```

Resolve with these rules:
- **Resources** (`values/strings.xml`, `settings_keys.xml`, every `values-*/strings.xml`):
  keep upstream's side and delete every `name="dearrow_*"` line and the `<!-- DeArrow -->`
  comment. The conflicts are big but mechanical: their DeArrow block sits next to later
  upstream strings, and git cannot tell them apart.
- **Hook sites**: restore upstream's pre-DeArrow code (e.g. the plain
  `PicassoHelper.loadScaledDownThumbnail(...)` calls), and keep any later non-DeArrow
  logic on the same lines (the `tabsBuiltForUrl` guard).
- **`app/build.gradle`**: `git checkout <new-client-pin> -- app/build.gradle`. Upstream
  added `kotlinx-coroutines-android` for its DeArrow, but `ImageViewerActivity.kt` uses it
  too, and keeping the file byte-identical to upstream keeps the additive-block invariant.
  Re-check on each sync that something else still uses coroutines.

Then strip what the mixed commits left (`sed -i '/name="dearrow_/d'` on the affected
locale), commit, and clear any sequencer state left over (see Gotchas):

```sh
git commit -m "revert(dearrow): drop upstream's DeArrow in favour of the fork's" -m "<why + list>"
git revert --quit
```

**4. Prove the revert is clean** before replaying anything onto it:

```sh
# upstream DeArrow symbols gone -- must print nothing
git grep -nE '\bDeArrow(Binder|Row|Repository|Images|Config|Text|Api|VideoId)\b' -- app/src
# no orphan translations -- must print nothing
git grep -n 'name="dearrow_' -- 'app/src/main/res/values-*'
# the only ADDED lines are upstream's own pre-DeArrow code coming back
git diff <new-client-pin> HEAD | grep '^+[^+]'
```

At v5.5.0 the last command printed 17 lines, all restored `PicassoHelper` thumbnail
loads plus the rewritten detail-page guard; at v5.6.0, 16 lines, the thumbnail loads in five
holders. Anything else means a resolution took the wrong side.

v5.6.0 mixed commits, for reference: `1628ce00f` (the detail-page Kotlin rewrite) carried the
`DeArrowBinder.bind` call into `DetailHeaderBinder.kt`, and `f8aca8529` (Romanian) added
`dearrow_*` strings. Swedish (`24db7c535`) needs the `sed` strip on every sync. `rerere` is on
in this repo, so these resolutions are recorded and may replay automatically next time.

`@string/dearrow` (the settings title) is ours too, defined in `values/strings.xml`, so
it still resolves after upstream's `donottranslate.xml` copy is reverted.

Dev-tip sync (2026-12-09): `efde5863b` reverted the Kotlin detail page and restored
`VideoDetailFragment.java` **with upstream's `DeArrowBinder` calls in it**, so it is a mixed
commit too. The fresh revert conflicted only there and in resources; the added-lines check
printed the 16 thumbnail loads plus the 4-line pre-DeArrow `tabsBuiltForUrl` guard.

v5.7.0 (2026-12-21): four DeArrow-only commits now (`515d15c25` added), and Portuguese-Brazil
(`0e1b5a038`) joins sv / ro as a locale that needs the strip. rerere replayed the
`VideoDetailFragment.java` resolution; the 11 resource conflicts were resolved by keeping the
HEAD side of each hunk, then dropping `name="dearrow_` lines and the `<!-- DeArrow -->` comment.
Same 20 added lines as the dev-tip sync.

v5.7.1: with no new upstream DeArrow commits, rerere replays the whole revert. The quickest proof is
that the new revert changes the same lines as the previous one:
`diff <(git diff <old-pin> <old-revert> | grep '^[-+][^-+]' | sort) <(git diff --cached <new-pin> | grep '^[-+][^-+]' | sort)`.

**Upstream fixes can live inside upstream's DeArrow, and the revert drops them.** `515d15c25`
("Portrait thumbnails are cropped in video lists", listed in the v5.7.0 notes as "improved
thumbnail display for vertical videos") touches only `DeArrowBinder.kt`, because upstream routes
every list thumbnail through its binder. The fork's holders load with plain Picasso into
`centerCrop` views, so portrait thumbnails stay cropped. Read each DeArrow-only commit's message
for a general fix like this, decide whether to port it, and say so in the release notes. This one
was ported (user decision, 2026-12-21) as `util/dearrow/PortraitThumbnailFit`: each list holder
calls `reset` before its Picasso load and passes `fitWhenLoaded` to `into`, and
`DeArrowItemController` calls `fit` after drawing a frame or restoring an original.

When stripping resources, touch only the files that conflicted or still carry `dearrow_`
lines, and start from the revert's result, not from `git show HEAD:<file>`. Re-deriving every
file from the pin re-creates files the revert deleted (`values/dearrow_ids.xml`) and keeps
`<string name="dearrow">` in `donottranslate.xml` (no underscore, so a `name="dearrow_` strip
misses it). Both happened once.

### 3b. Sync EVERY other submodule to upstream's new pins

**Do not skip this, and do not assume the client is the only submodule that
moved.** Upstream's release tag records a pin for *every* submodule, and they
advance together. Sync them all -- driven off the pins in `main`, not off a
hand-maintained list, so a submodule upstream adds later is picked up
automatically.

List every gitlink upstream's target records, next to what is checked out now:

```sh
git ls-tree main | awk '$2=="commit" {print $3, $4}'   # upstream's pins
git submodule status                                   # what is checked out
```

Then, for each submodule **except the forked `PipePipeClient`** (which gets the
rebase in section 3 instead of a pin adoption), adopt upstream's pin:

```sh
git -C <path> status --porcelain          # must be clean before moving it
git -C <path> checkout --detach <pin-from-main>
```

A detached HEAD is normal and expected for these -- they are dormant and unforked,
so we track upstream's exact commit and never carry work on them.

Do **not** shortcut this with `git submodule update --init` while our branch is
checked out: that resolves gitlinks from the index, which would drag
`PipePipeClient` back to whatever commit is pinned there and discard the rebase.
Sync the unforked submodules to `main`'s pins, and set the client gitlink
explicitly (section 5).

**Why this is load-bearing, not hygiene.** `PipePipeExtractor` is wired in as a
Gradle **composite build** (`includeBuild('../PipePipeExtractor')`), so the app
compiles against the extractor's **checked-out working tree**, not a published
artifact. A new-client / old-extractor pair fails with a symbol that does not
exist yet -- which reads like a botched rebase but is really a stale submodule:

```
kaptDebugKotlin FAILED
  .../LocalDomPoTokenProvider.java:31: error: cannot find symbol
  symbol: class YoutubeSessionPoTokenProvider
```

(Real failure from the v5.2.5 sync: client at v5.2.5, extractor still at
v5.2.3-beta.)

The extractor also defines contracts our own code relies on, so read its diff for the
downloader and exception types, not only for new symbols. **Precedent (v5.6.0):** extractor
`b7a167e3` made every `Downloader` method throw `AntiBotException`, and HTTP 429 now arrives as
a plain `AntiBotException` (`ReCaptchaException`, now its subclass, is only for challenge
pages). `DeArrowService` caught `ReCaptchaException` to start its 60 s rate-limit hold, so it
would have stopped seeing 429s at all. The compiler caught it this time only because the new
type is checked; the fix (catch `AntiBotException`) is folded into the commit that introduced
the catch.

```sh
git -C PipePipeExtractor diff <old-pin>..<new-pin> -- \
  '*/downloader/*.java' '*/exceptions/*.java'
```

`PipePipe.wiki` has never been initialized and is not part of the build, so it
needs no checkout -- but its gitlink still has to match upstream's, which it does
automatically once our branch is based on `main`. Leave it uninitialized.

Note the remotes here are inconsistent: `PipePipeExtractor` has **no `upstream`
remote at all** -- its `origin` *is* upstream's HTTPS URL (there is no extractor
fork; it was deleted). `PipePipeClient` has both (`origin` = our fork,
`upstream` = upstream). So `git -C PipePipeExtractor fetch upstream` fails; the
pins are normally already present locally from the meta fetch. Confirm a pin
exists before checking it out:

```sh
git -C <path> log --oneline -1 <pin>
```

## 4. Verify the build

Both commands run from the **meta-repo root**:

```sh
cd <meta-repo-root>
nix run .#debug                       # single universal debug APK
nix develop -c bash -c 'cd PipePipeClient \
  && ./gradlew :app:testDebugUnitTest --tests "org.schabi.newpipe.util.dearrow.*"'
```

Do **not** `cd PipePipeClient` before `nix develop`: the submodule is its own git
repo, so nix stops its upward flake search at that boundary and fails with "is
not part of a flake". Enter the dev shell from the root and `cd` inside it. (The
dev shell exports `JAVA_HOME`, `ANDROID_HOME`, and the `aapt2` override; `sdk.dir`
in `PipePipeClient/local.properties` is written by `nix run .#debug`, so run the
build at least once before the tests on a fresh checkout.)

All DeArrow unit tests must pass (**119** since v5.7.0: 113 plus `PortraitThumbnailFitTest`). Count them from the XML
rather than trusting the console: every class must appear *and* its executed
count must equal its `@Test` count, or a class silently stopped running.

```sh
cd PipePipeClient/app/build/test-results/testDebugUnitTest
grep -ho 'tests="[0-9]*"' TEST-org.schabi.newpipe.util.dearrow.*.xml
stat -c '%y %n' TEST-org.schabi.newpipe.util.dearrow.*.xml   # must be from THIS run
```

Check the Gradle exit code and the XML timestamps too: a test-compile failure leaves the
previous sync's XMLs in place, all green. At v5.6.0 that hid a real failure --
`ServiceList.SoundCloud` was gone (SoundCloud became a plugin) and two test classes no longer
compiled. They now use `ServiceList.BiliBili` as the non-YouTube service.

Checkstyle is **not** in `assembleDebug` and **not** a CI gate, and upstream
itself fails it -- hand-check any new file for the 100-column limit, `final`
params, unused imports, and a trailing newline.

`nix run .#build` produces the signed release APK, `nix run .#install` pushes to
an ADB device.

Also re-prove the fork versioning override end to end -- it is the mechanism that
broke silently in the v5.2.5 sync, and a plain `.#debug` passes no fork
properties, so it does **not** exercise it:

```sh
nix run .#debug -- -PforkVersionName=<newver>-pipepiped.999 -PforkVersionCode=<baseVersionCode>
cat PipePipeClient/app/build/outputs/apk/debug/output-metadata.json
grep -E 'VERSION_CODE|VERSION_NAME|APPLICATION_ID' \
  PipePipeClient/app/build/generated/source/buildConfig/debug/org/schabi/newpipe/BuildConfig.java
```

Expect `applicationId wtf.pipepiped.debug`, `versionCode` = 100 x forkVersionCode,
`BuildConfig.VERSION_CODE` = that + 1 (upstream's ABI-stable armeabi-v7a
semantic), and the fork versionName in both the metadata and the APK filename.

### 4a. Audit the DeArrow hook sites

**A compile-clean, test-green rebase does not mean DeArrow still works.** Git
merges our hook into a method upstream may have stopped calling, and neither the
compiler nor a unit test notices -- the same silent class of failure as 2b. After
every sync, confirm all five:

```sh
cd PipePipeClient
# 1. our package is untouched by upstream churn (must be empty)
git diff <our-old-tip> HEAD -- app/src/main/java/org/schabi/newpipe/util/dearrow/ \
                               app/src/test/java/org/schabi/newpipe/util/dearrow/
# 2. every bind/dispose call still exists (note the lowercase field name --
#    grepping "DeArrow" alone misses `deArrowController.apply(...)`)
#    The count must equal the pre-rebase tip's (25 at v5.5.0; 26 at v5.6.0, the Kotlin
#    detail page disposed in both loading paths; 25 again from the dev-tip sync, Java):
grep -rn "deArrowController\.\|deArrowMatcher\|DeArrowPrefetcher\.prefetch" app/src/main/java | wc -l
git grep -n "deArrowController\.\|deArrowMatcher\|DeArrowPrefetcher\.prefetch" \
  backup/pre-rebase-<V> -- app/src/main/java | wc -l
# 3. upstream must not have touched our badge-carrying layouts; all must still
#    declare dearrow_badge
comm -12 <(git diff --name-only <new-revert-commit>..HEAD -- 'app/src/main/res/layout*' | sort) \
         <(git diff --name-only <old-pin>..<new-pin> -- 'app/src/main/res/layout*' | sort)
grep -rln "dearrow_badge" app/src/main/res/layout*      # expect 7 (both detail layouts)
# 4. the settings screen is still linked from its parent
grep -rn "dearrow" app/src/main/res/xml/main_settings.xml
# 5. no new upstream surface DeArrow would miss
git diff --diff-filter=A --name-only <old-pin>..<new-pin> -- app/src/main/java | grep -iE 'holder|adapter'
# 6. no upstream DeArrow crept back in through a mixed commit (must print nothing)
git grep -nE '\bDeArrow(Binder|Row|Repository|Images|Config|Text|Api|VideoId)\b' -- app/src
```

Check 5 flags any new holder or adapter. Decide whether it shows videos before
hooking it: v5.5.0's `ChatAdapter.kt` is live chat, so there was nothing to hook.

The portrait fit rides on the same five list holders: each must still call
`PortraitThumbnailFit.reset` before its thumbnail load and pass `fitWhenLoaded` to `into`
(`git grep -c PortraitThumbnailFit -- app/src/main/java` -> 3 per holder, 5 holders).

For each `apply()` call, open the enclosing method and confirm upstream still
calls it. The ones that matter: `DetailHeaderBinder.showInfo`,
`Player`'s metadata/title path, `PlayQueueActivity.onMetadataUpdate`, the four
item holders' `updateFromItem`, `PlayQueueItemBuilder`, `StreamItem.kt`, and both
adapters' prefetch + recycle-dispose.

Upstream removed the experimental Compose list UI on `dev` (`d76e6800d`, 2026-12-06), and
the fork's Compose layer (`DeArrowComposeItem.kt`) went with it. If a later upstream brings
back a non-classic item holder, check 5 flags it.

> **Precedent (v5.4.0).** Upstream split the `Player` god class into ~30
> controllers and replaced `PlayQueueItem` with Kotlin `PlayerMediaItem`. The
> player title hook moved to `PlayerLayoutController.updateMetadataViews`
> (called from `PlayerMetadataController`), disposed from `Player.destroy()`.
> When a hook's host file is rewritten wholesale, take upstream's file and
> re-find the view write (`grep titleTextView`) rather than merging hunks.

> **Precedent (v5.6.0).** Upstream deleted `VideoDetailFragment.java` (3096 lines) and
> rewrote the page in Kotlin: `VideoDetailFragment.kt` wires it, `DetailHeaderBinder` owns the
> header views, `DetailActions` the clicks, and the thumbnail moved into the shared
> `video_detail_thumbnail.xml` (also used by `layout-large-land`). Every fork commit that touched
> the Java file stops on a modify/delete conflict: `git rm` it and port that commit's own hunks
> into the Kotlin classes, so each commit stays self-contained. Where things live now:
> - DeArrow: `DetailHeaderBinder` applies in `showInfo()` after `loadImages()`, disposes in
>   `showLoading()`, `showHeaderPreview()` and `release()`; badge in `video_detail_thumbnail.xml`;
>   `DetailActions` copies `info.name` (not the view's text) on a title long-press.
> - Instant header: `VideoDetailFragment.kt` keeps `previewInfoItem` (set by the
>   `selectAndLoadVideo` / `getInstance` overloads taking a `StreamInfoItem`) and branches in
>   `showLoading()`; `DetailHeaderBinder.showHeaderPreview()` draws it, `loadImages()` keeps the
>   preview frame as the placeholder, `showError()` takes the preview down.
> - `NavigationHelper.openVideoDetailFragment` has a 9-argument core (`forcePlayFullscreen`,
>   `previewItem`); upstream's two overloads and the fork's `previewItem` one delegate to it.
>
> **Superseded (dev-tip sync, 2026-12-09):** upstream reverted that rewrite (`efde5863b`), so
> the detail page is `VideoDetailFragment.java` again and the fork's hunks are the pre-v5.6.0
> Java ones (see section 3, "When upstream reverts a rewrite"). Hooks: `deArrowController.apply`
> in `handleResult` after `initThumbnailViews`, `dispose` in `showLoading` and `onDestroyView`;
> `renderedInfoUrl` is the already-drawn guard again; badge in both `fragment_video_detail.xml`.

## 5. Rebase the meta repo

The meta diff is usually tiny and barely overlaps ours (upstream-only workflow
files and `fastlane/metadata/.../changelogs/*.txt`, plus the gitlinks). A literal
rebase works when our history is already clean:

```sh
cd <meta-repo-root>
git -c core.commitGraph=false -c submodule.recurse=false rebase --onto main <old-meta-base> patch
```

`<old-meta-base>` is the upstream `main` commit our `patch` sat on (the previous
sync's target, e.g. `7349b0f` for v5.4.0), not the old tip.

Every commit of ours that bumped the client gitlink stops with
`CONFLICT (submodule): Merge conflict in PipePipeClient`. That is noise: resolve each
one by staging the client's **new** rebased HEAD. Intermediate commits then all point at
the final tip, which is fine. Stop if anything other than the gitlink conflicts:

```sh
while git status --porcelain=v1 | grep -qE '^(UU|AA|DU|UD) '; do
  git status --porcelain=v1 | grep -E '^(UU|AA|DU|UD) ' | grep -v PipePipeClient && break
  git add PipePipeClient
  GIT_EDITOR=true git -c core.commitGraph=false -c submodule.recurse=false rebase --continue
done
```

At v5.5.0 this was 14 commits, gitlink-only conflicts, and both byte-faithfulness diffs
below came back empty.

`README.md` conflicts when upstream rewrites its README (v5.7.0). Our README is our section
prepended to upstream's, plus two edits to upstream lines: the `<h2>` title gets
` (upstream)`, and the donation sentence loses its trailing emoji. Take upstream's new text and
re-apply only those two edits. Pass `--autostash` if the working tree has uncommitted edits.

If our history carries throwaway churn (gitlink bumps, add-then-delete pairs)
the literal rebase stops on conflicts that are pure noise. In that case
**direct-construct** instead -- branch off `main`, `git checkout <old-tip> -- <paths>`
per logical commit group, hand-merge the one or two genuinely shared files, then
`git branch -f patch <new-tip>`. Aim for the same small set of logical commits
each time: `build(nix)` / `ci(release)` / `docs`.

Re-pin the submodules. Basing on `main` already adopts upstream's pins for the
dormant ones, so in practice only the client gitlink needs setting -- to the tip
of the rebase from section 3. Stage it from the submodule's actual HEAD:

```sh
git -C PipePipeClient rev-parse HEAD    # sanity-check what you are about to pin
git add PipePipeClient                  # stages the submodule's current HEAD
git ls-files -s PipePipeClient          # confirm the gitlink
```

Prefer `git add <path>` over `git update-index --cacheinfo 160000,<sha>,<path>`.
`--cacheinfo` **cannot validate a gitlink**, because the commit lives in another
repository -- it silently accepts a SHA that does not exist anywhere, and the
result is a branch that no recursive clone can resolve. If you do use it, never
hand-type or guess the SHA: derive it with `git -C <path> rev-parse HEAD` and
verify with `git ls-files -s <path>` afterwards.

Verify byte-faithfulness with two diffs that must both be empty:

```sh
# A: nothing outside the fork-owned set changed -- must print nothing
git diff main patch --name-only | grep -vE \
  '^(flake\.nix|flake\.lock|\.github/workflows/(ci|release)\.yml|README\.md|docs/|tools/|CLAUDE\.md|\.gitmodules|\.gitignore|PipePipeClient|PipePipeExtractor)'
# B: our own content survived
git diff <old-meta-tip> patch -- flake.nix flake.lock .github CLAUDE.md .gitmodules .gitignore
```

The first proves we dropped nothing of upstream's; the second proves our own
content survived. Filter A by the **fork-owned set from section 0**, not by
`ls-tree main | grep -v README.md|<gitlinks>` as this file said until the v5.3.1
sync: that older form also lists `.github/`, `.gitignore`, `.gitmodules` and
`flake.*`, which we own and *expect* to differ, so a correct rebase reads as a
failure. `README.md` and `docs/` are excluded from A because we rewrote them --
diff those by hand.

## 6. Update the docs

- **`README.md`, "PipePipeD -- changes from upstream"**: required by `CLAUDE.md`
  whenever a change alters how the fork differs from upstream -- a user-facing
  feature, a setting, or a build / packaging / release change. Toolchain and
  signing changes count.
- **`docs/progress.md`**: rewrite `## Current state` and `## Next actions` in
  place (do not add a second section describing the same thing), append one line
  to `## Decisions (durable)` and one paragraph to `## Session log`.
- **This runbook**: if any step above was wrong or incomplete, fix it now, while
  the detail is fresh. That is the whole point of the file.

## 7. Push and release

Client first, then meta (the invariant from section 0). A rebase rewrites
history, so both need `--force-with-lease`. **Force-pushing needs the user's explicit yes** (see Gotchas). Push the backup tags first (end of this file),
then hand the user these lines with the old remote tips filled in. Use the explicit
`=patch:<sha>` lease, not the bare form: the bare form trusts the local
remote-tracking ref, so a fetch run after the rebase would let it clobber a push you
have never seen.

```sh
git -C PipePipeClient ls-remote origin refs/heads/patch   # old client tip -> <old-client-sha>
git ls-remote origin refs/heads/patch                     # old meta tip   -> <old-meta-sha>
! git -C PipePipeClient push --force-with-lease=patch:<old-client-sha> origin patch
! git push --force-with-lease=patch:<old-meta-sha> origin patch
```

When the user says done, verify that both remote tips equal the local ones
(`ls-remote` again) before triggering the release.

Then trigger the release (`workflow_dispatch` on `patch`):

```sh
gh workflow run release.yml --ref patch
gh run watch
```

The workflow computes `versionName = <upstream version>-pipepiped.<run_number>`
and `versionCode = <upstream base> + run_number`, builds one universal APK per
variant with `-PforkAbiFilter=universal -PforkMinify=false`, and publishes a
GitHub Release tagged `pipepiped-v<versionName>`. The APK's own versionCode is
100 x that (v5.5.0: run #19 -> `1110 + 19 = 1129` -> APK `112900`).

**There is no draft mode**: the release is public the moment the job ends, with an
auto-generated body (a commit list, which after a rebase is mostly rewritten history).
Write the curated notes beforehand -- what upstream's release brings, what the fork
changed, anything a user must know (e.g. DeArrow defaults, settings carry-over) -- and
prepend them afterwards, keeping the generated body below a `---`:

```sh
gh release view <tag> --json body --jq .body > auto-body.md
{ cat curated.md; printf '\n---\n\n'; cat auto-body.md; } > final-body.md
gh release edit <tag> --notes-file final-body.md
```

Run the long steps in the background and work in parallel. `nix run .#debug`
(~2 min warm), the test run, and `gh run watch` (~8 min) all leave room for the meta
rebase, the docs and the release notes.

Confirm before calling it done:

- Job `build-release` green, including **`Verify release APK is signed`**
  (upstream's build signs *silently unsigned* if any `KEY_*` env var is missing;
  the workflow has a pre-build secret guard and a post-build `apksigner verify`
  precisely because a missing secret is otherwise invisible).
- The published `versionCode` is greater than the previous release's, and
  `versionName` carries the new upstream version.
- On-device: the APK **updates the existing `wtf.pipepiped.release` install in
  place** (proves the signature is stable), then smoke-test DeArrow titles and
  thumbnails across list / feed / history / detail / player / queue, plus SABR
  playback.

## Gotchas

Durable traps, all of them hit at least once:

- In **zsh**, `git show $REV:path` is mangled: `$REV:a...` is read as the `:a`
  path modifier. Brace it -- `git show "${REV}:path"`.
- `git rebase` in the meta repo can die at the first pick with `fatal: invalid
  commit position. commit-graph is likely corrupt` (from the submodule gitlink
  merge) even though every `commit-graph verify` is clean. Abort and rerun with
  `git -c core.commitGraph=false rebase ...`.
- `commit.gpgsign` and `tag.gpgsign` are **on**. `git tag` must be annotated
  (`-m`). `git rebase -i` is unavailable in this environment -- to reword a
  non-tip commit, detach, `commit --amend -F <file>`, `cherry-pick` the rest,
  `git branch -f`.
- A `commit --amend` reporting "would make it empty" means that content is
  already folded elsewhere -- drop the commit with `git reset --soft HEAD^`.
- Force-pushes need the user's explicit yes in the same turn. Up to v5.6.2 the guard blocked
  the agent even then; since v5.7.0 the agent's own `--force-with-lease` push has gone through
  after the user's yes. Try it once; if the guard blocks, hand the user the exact commands
  (section 7) rather than looking for another route.
- **One docs commit per sync, made after the release** (user rule): record the sync and the
  release together, then a plain push. No separate "record the release" commits.
- **Amending the client after the meta rebase** (e.g. folding a bug-hunt fix) leaves meta
  commits naming a client SHA that is never pushed. Re-run the meta rebase from the backup tag
  (`git rebase --onto main <old-meta-base> backup/pre-rebase-<V>`, same gitlink loop), check
  `git diff <old-local-patch> HEAD` shows only the gitlink, then `git checkout -B patch`.
- In **zsh**, an unquoted `?` is a glob: `git log -1 --format=%G?` fails with "no matches
  found". Quote it: `git log -1 '--format=%G? %h %s'` (`G` = good signature).
- After committing a multi-commit `git revert --no-commit A B`, run `git revert --quit`.
  It is a no-op when no sequencer state is left, and it clears any that a conflicted
  revert left behind before the rebase starts.
- A local checkout of `PipePipeClient` can carry untracked local files (signing material
  among them). They show as `? PipePipeClient` in the meta status. Never `git add -A`
  inside the client: stage `app/src/...` paths explicitly.
- A stale `PipePipeClient/local.properties` `sdk.dir` (a garbage-collected Nix
  store path from an older toolchain) shadows `ANDROID_HOME` and fails the build
  with "Directory does not exist". `flake.nix` now rewrites `sdk.dir` on
  mismatch.
- The keystore is **never** committed (public repo). CI decodes it from the
  `KEYSTORE_*` secrets; local release builds use a gitignored auto-generated
  keystore. The maintainer keeps backups outside the repo. PKCS12 requires
  store password == key password, or signing fails with "final block not
  properly padded".
- There is **no NDK** in the flake: `:ffmpeg` ships a prebuilt `ffmpeg-kit.aar`
  with native libs for `arm64-v8a` and `x86_64` only -- which is why a single
  universal APK loses nothing versus upstream's per-ABI splits.
- Some upstream files contain emoji (e.g. the old `VideoDetailFragment.java`). Do not
  introduce new emoji, and do not strip upstream's.
- The `destructive_guard` hook reads SQL keywords anywhere in a shell command -- including a
  commit message or a heredoc -- and blocks it (it caught "truncate" in a commit message).
  Reword the message, or write long text with the file tool and pass the path.
- Bug-finder agents on this codebase run out of turns before reporting. Ask each for its report
  ("deliver now, at most 5 more tool calls") when it stops; do not re-spawn.

## Sync history

| Date | From | To | Client drift | Notes |
|---|---|---|---|---|
| 2026-07-09 | v5.1.1 | v5.2.3-beta | 169 commits | Major toolchain jump: Gradle 7.5 -> 9.5.1, AGP 7.3 -> 9.2.1, Kotlin 1.7 -> 2.3.21, JDK 11 -> 25, compileSdk 33 -> 37, minSdk 21 -> 23. Adopted upstream's env-var signing, dropped the fork `keystore.properties`. Only hard merge: `NavigationHelper.java`. |
| 2026-08-08 | v5.2.3-beta | v5.2.5 | 107 commits | No toolchain change. Upstream's `onVariants` versioning refactor silently broke the `-PforkVersion*` override and `release.yml`'s version greps (see 2b, 2c) -- both found by diff triage, not by conflicts. A stale extractor pin then broke the build (see 3b). Released `pipepiped-v5.2.5-pipepiped.13`. |
| 2026-09-11 | v5.2.5 | v5.3.1 | 47 commits | No toolchain change; the 2b/2c hooks all survived, so the triage found nothing to fix. Upstream reverted **media3 -> ExoPlayer 2.18.7** with its SABR rewrite, rewriting `Player.java` (+245/-224) -- our 4 anchor lines re-merged cleanly and no fork file references media3. 3 trivial conflicts. The extractor pin moved `aa72c976` -> `c0cd0d61`. Follow the DeArrow hook audit in step 4a: a compile-clean rebase says nothing about a hook stranded off a live path. |
| 2026-10-08 | v5.3.1 | v5.4.0 | 25 commits | No toolchain change; 2b/2c hooks survived. Upstream split `Player` into controllers and replaced `PlayQueueItem` with `PlayerMediaItem` (see 4a precedent) -- 2 conflicts. Bug hunt caught a stale `onDestroyView` line from an earlier resolution. Extractor `c0cd0d61` -> `c68e10e2`. Verified on the emulator (`nix run .#emulator`). |
| 2026-10-22 | v5.4.0 | v5.5.0 | 84 commits | No toolchain change; 2b/2c hooks survived (1110 / 5.5.0). **Upstream shipped its own DeArrow** (`2a7aa49bf` + `7fbda5ef7`) with the same class names and pref keys as ours, so the client gets one `revert(dearrow)` commit on top of the pin before our commits replay. That revert also strips upstream's `dearrow_*` translations (incl. the later Swedish ones) but keeps the coroutines dependency (`ImageViewerActivity` uses it). 6 conflicts: detail-page already-drawn guard (keep upstream's `tabsBuiltForUrl` AND our `renderedInfoUrl`), local-list filter (upstream's playlist-name match + our DeArrow matcher), `InfoListAdapter` `shownList()`, imports. Meta: gitlink-only conflicts. Extractor `c68e10e2` -> `1a09d20e`. Released `pipepiped-v5.5.0-pipepiped.19` (run #19, APK versionCode 112900). |
| 2026-11-23 | v5.5.0 | v5.6.0 | 87 commits | No toolchain change (upstream `minSdk` 23 -> 24 only); 2b/2c hooks survived (1111 / 5.6.0). **Upstream rewrote the detail page in Kotlin** (`1628ce00f`, see 4a precedent): the fork's detail-page DeArrow and instant-header hunks were ported per commit into `DetailHeaderBinder` / `VideoDetailFragment.kt` / `DetailActions`, `b6e43a767` dropped as empty. Revert: 3 DeArrow-only commits (`31e164463` new) plus hand-strips in `DetailHeaderBinder.kt`, `values-ro`, `values-sv`. Extractor `1a09d20e` -> `e9818f8ef` changed the 429 exception contract (see 3b). Upstream removed Kodi (`KoreUtils`) for PipePipe-to-PipePipe casting; `NavigationHelper` gained a `forcePlayFullscreen` overload. Meta: gitlink-only conflicts. Released `pipepiped-v5.6.0-pipepiped.20` (run #20, APK versionCode 113100). |
| 2026-12-09 | v5.6.0 | `dev` `874a7b3b4` (v5.6.2 + 15) | 23 commits | User chose the unreleased dev tip (v5.6.2 alone was 8 commits). No toolchain change; greps read `1113` / `5.6.2`. Upstream reverted its Kotlin detail page (`efde5863b`) and removed the Compose list UI (`d76e6800d`): detail hunks ported back to Java from `backup/pre-rebase-5.6.0` (net hunks identical), Compose layer removed, the gate commit fixed at its source. Bug hunt + refuters found a pre-existing crash (*Download thumbnails* off + list tap -> `Placeholder image already set`), reproduced and fixed on the emulator. Meta: one `.gitmodules` conflict. Extractor `e9818f8ef` -> `main` `f1d2503b`. Released `pipepiped-v5.6.2-pipepiped.21` (run #21, APK versionCode 113400). |
| 2026-12-21 | `dev` `874a7b3b4` | v5.7.0 | 30 commits | No toolchain change; greps read `1114` / `5.7.0`. Revert: 4 DeArrow-only commits (`515d15c25` new, which carried upstream's portrait-thumbnail fix -- see 3a) plus strips in the detail fragment (rerere) and sv / ro / pt-BR. One rebase conflict: upstream deleted the `feed_fetch_channel_tabs` strings next to our DeArrow block. Fork net hunks line-identical in all 66 files. Extractor `f1d2503b` -> `58b8f946` (exception hierarchy redesign; none of the types `DeArrowService` uses changed). Meta: gitlink conflicts plus `README.md` (upstream rewrote its README, see 5). Ported upstream's portrait-thumbnail fit as a new fork commit (`PortraitThumbnailFit`), checked on the emulator. Released `pipepiped-v5.7.0-pipepiped.22` (run #22, APK versionCode 113600). |
| 2026-12-21 | v5.7.0 | v5.7.1 | 3 commits | Same-day point release. No toolchain change; greps read `1115` / `5.7.1`. rerere replayed every revert resolution and the 17 fork commits replayed with zero conflicts; the new revert's +/- lines matched `.22`'s exactly. Upstream turned YouTube RSS back off by default (`d36318c11`; user chose to follow). A bug hunt found one Low portrait-fit defect, fixed in the portrait commit; amending the client tip meant re-running the meta rebase from the backup tag so no gitlink names an unpushed commit. Extractor `58b8f946` -> `3f0e7424`. Released `pipepiped-v5.7.1-pipepiped.23` (run #23). |

Push the backup tags to both remotes before force-pushing, not just locally: the
force-push is what makes the old remote history unreachable, so a tag that exists
only on your machine is not much of a rollback point.

```sh
git -C PipePipeClient push origin refs/tags/backup/pre-rebase-<V>
git push origin refs/tags/backup/pre-rebase-<V>
```
