# Sonora custom fork: how to keep it up to date

> **Untuk pemilik repo:** kalau mau update Sonora custom pakai AI apa pun, cukup bilang:
> *"Baca `CUSTOM-FORK.md`, lalu update Sonora custom ke rilis terbaru."*
> Semua yang perlu diketahui AI ada di file ini.

This file is for any AI agent (or person) asked to update this custom build of Sonora. Read it
whole before doing anything. It records what is custom, where it lives, how an update is done,
and the conflicts every past update ran into, with how they were solved.

`AGENTS.md` and `CLAUDE.md` (Sonora's own rules: crate layout, Fluent strings, code style,
commits) still apply to every change. This file only adds what is specific to the fork.

---

## 1. What this repository is

| | |
|---|---|
| Folder | `D:\Data Z\apk vibecoding\sonora-aja` |
| `origin` | `https://github.com/Dapirz/sonora-aja` (the owner's fork) |
| `upstream` | `https://github.com/sonorahq/sonora` (official Sonora, read-only for us) |
| Custom branch | `feat/album-versions-of-music-videos` (holds **every** custom commit) |
| `main` | mirrors official Sonora; never commit custom work to it |
| Current base | the upstream release tag the custom branch sits on (see `git log`); last done: `v0.55.1` |

The owner runs a release build of the custom branch, installed at `D:\Apps\Sonora\sonora.exe`
and opened from the Start menu shortcut **"Sonora (custom)"**. Data (account, library, settings)
is shared with any other Sonora on the machine, in `%LOCALAPPDATA%\sonora\` (log:
`%LOCALAPPDATA%\sonora\sonora.log`).

If `upstream` is missing: `git remote add upstream https://github.com/sonorahq/sonora.git`.

---

## 2. The custom features

Six code commits on top of the upstream tag, oldest first, plus the commit that adds this
file. Their messages start with:

1. `feat(views): list youtube music videos apart and load more search results`
2. `fix(playback): stop asking youtube for a premium stream once it offers none`
3. `feat(playback): wait for the network, retry failed songs and list playback problems`
4. `feat(playback): play music videos as their album versions, with a switch back`
5. `feat(playback): offer the music video of any song, not only of a swapped one`
6. `fix(youtube): look further down the videos for a song's music video`

(the commit that adds this file sits between 5 and 6). What each does and where it lives:

### 2.1 Videos column and load more in search (commit 1)
- YouTube Music search shows a **Videos** column next to Songs (4 columns on wide windows:
  Songs | Videos | Artists | Albums & playlists; one mixed list with a "Video" tag when narrow).
- Every column loads its next page when scrolled near the end (YouTube continuation tokens).
- Later pages are appended in YouTube's order, never re-ranked, so rows on screen never jump.
- Files:
  - `crates/music/src/models.rs`: `SearchKind`, `Found.videos`, `Found.more`, `Found::empty()`.
  - `crates/music/src/lib.rs`: `MusicApi::search_videos`, `MusicApi::search_more`; the default
    `search_all` also asks `search_videos` and fills `videos` and `more`.
    `SearchPart::Videos` previews that column while the other kinds load (since v0.54.0).
  - `crates/youtube/src/search.rs`: filtered search per kind (`first`), continuation (`more`,
    body `{"continuation": token}`), and `file()` which fills one kind of a `Found`.
  - `crates/youtube/src/client.rs`: `search_with_preview` override (five filtered searches, each
    previewed as it lands; `search_all` goes through it), `search_more`, `search_one`,
    `search_handed`.
  - `crates/youtube/src/subscriptions.rs`: `saved_artist` made `pub(crate)`.
  - `crates/state/src/search.rs`: `Kind::Video`, `Hit::Video`, `Catalog.videos`, `Paged`
    (later pages), `Search::more` / `has_more`, `videos()` ranking, `later()`.
  - `crates/views/src/screens/search.rs`: the Videos column, `VIDEOS`, 4-column layout,
    `AHEAD` (rows from the end that trigger the next page).
  - `crates/views/src/shared/hits.rs` (since v0.53.0): how a hit is drawn and played
    (`HitCard`, `HitActions`, `KindName`); `Hit::Video` beside `Hit::Song` in every arm,
    a TV fallback icon, `noun_id`, `kind-video`.
  - `crates/views/src/shared/powerbar.rs`, `shared/pins.rs`, `state/src/control.rs`: treat
    `Hit::Video` like a song.
  - Strings: `search-videos`, `kind-video` in `assets/i18n/{en-US,id}/{pages,common}.ftl`.

### 2.2 Fast YouTube starts (commit 2)
- Signed in at "High" quality, `ytmusic-rs` first asks for a Premium stream, which fails on this
  account after ~10 s (a player-script decoding error), so every song took 12–15 s and many
  timed out. Now, once one track comes back without a Premium stream, the rest of the run
  skips that ask (`BEST_OFFERED`). It is retried once per app start.
- File: `crates/youtube/src/playback.rs` (`PREMIUM`, `BEST_OFFERED`, `Factory.premium`,
  `attempt_open`). Log line: `youtube offered … no premium stream, so tracks skip asking…`.

### 2.3 Keep playing through trouble (commit 3)
- Network gone: the song is held where it stopped and resumes from that second when the
  network is back (`Network` emits `Reconnected`). No waiting limit.
- A song that will not load, or stops well short of its length, is retried twice
  (`RETRY_LIMIT`, waits `RETRY_WAIT` 2 s then 5 s), then the queue moves on. Playback only stops
  once every song in the queue has failed.
- Settings → Playback → **Playback problems** lists what went wrong since start.
- Files: `crates/state/src/playback.rs` (`PlaybackProblem`, `Trouble`, `Handling`,
  `wait_for_network`, `network_back`, `retry_failed`, `picked_up`, `retry`, `note`, `problems()`),
  `crates/state/src/network.rs` (`Network::lose`), `crates/music/src/lib.rs`
  (`PlaybackEvent::Unavailable` gained `reason: String`), `crates/engine/src/lib.rs` (fills
  `reason`), `crates/views/src/screens/settings/{mod,playback}.rs` (`Slot::PlaybackProblems`,
  `problems_row`), strings `settings-problem*`, `problem-*`, `toast-waiting-for-network`.

### 2.4 Music videos play as their album versions (commits 4, 5 and 6)
- A music video that turns up in a playlist, radio or queue plays as its album version (the
  plain YouTube Music song) when a **sure match** is found: same title once video marks such as
  "(Official Video)" and "Artist - " are removed, every artist credited, and a length that fits.
- A **Song/Video button** in the player bar appears for any track with a known pair: TV icon =
  play the video, music-note icon = play the album version. Since v0.53.0 it sits first in the
  player bar's button group, before the buttons the user arranges (it is not one of them).
- A video the user picks from search's Videos column stays a video (`keep_as_video`).
- Setting: Settings → Playback → **Play music videos as songs** (on by default).
- A song's MV is looked for in the first `VIDEOS_WEIGHED` (10) video hits: lyric, karaoke and
  cover uploads often rank above the official video (seen with "the cure", where it was 6th),
  and the artist check leaves them out. Album versions use the first `WEIGHED` (5) song hits.
- Files: `crates/youtube/src/album.rs` (matching: `version`, `video`, `same_song`),
  `crates/youtube/src/client.rs` (`counterpart` with a per-id cache `versions`),
  `crates/music/src/lib.rs` (`MusicApi::counterpart`), `crates/state/src/playback.rs`
  (`Version`, `Versions`, `album_lookup`, `play_as_album`, `pair`, `version`,
  `switch_version`, `keep_as_video`, `kept_videos`, `pairing`), `crates/state/src/settings.rs`
  (`album_versions`, in the `[playback]` table of `settings.toml` since v0.54.0),
  `crates/state/src/settings/legacy-keys.json` (moves the old `settings.json` key over), `crates/views/src/chrome/player_bar.rs` (`version_button`),
  `crates/views/src/screens/settings/playback.rs` (`album_versions_row`),
  `crates/views/src/shared/hits.rs` (`keep_as_video` in `enter` and `toggle`, which the
  search page and quick search both use),
  strings `player-play-video`, `player-play-song`, `settings-album-versions*`.

---

## 3. Updating to a new Sonora release

Do these in order. Commands are for Git Bash in the repository folder.

### 3.1 Prepare
```sh
cd "/d/Data Z/apk vibecoding/sonora-aja"
git status --short                 # must be clean; stop and ask if not
git switch feat/album-versions-of-music-videos
git fetch upstream --tags
git tag --sort=-creatordate | head # newest release tag, e.g. v0.52.0
git log --oneline -1               # note the tag the branch sits on now (OLD)
```
Use the newest **release tag** (`vX.Y.Z`), not `upstream/main` (that is the nightly).
Read the release notes for the user: `gh release view vX.Y.Z --repo sonorahq/sonora`.

### 3.2 Rebase the custom commits onto the new tag
```sh
git rebase --onto vNEW vOLD        # vOLD = the tag the branch was on
```
The pushed branch on `origin` is the backup; `git rebase --abort` undoes a rebase in progress.

For every stop with conflicts: resolve (see section 4), run `cargo check -p sonora`, then
```sh
git add -A && GIT_EDITOR=true git rebase --continue
```
Never resolve by dropping a custom feature. Keep upstream's new code and fit ours into it.

### 3.3 Check
Git Bash may not have `cargo` on `PATH`, and Windows needs `cmake` for `opusic-sys`
(Visual Studio Build Tools has one). Put both on `PATH` in every shell:
```sh
export PATH="/c/Users/Daffa/.cargo/bin:/c/Program Files (x86)/Microsoft Visual Studio/2022/BuildTools/Common7/IDE/CommonExtensions/Microsoft/CMake/CMake/bin:$PATH"
cargo fmt
cargo clippy -p sonora --all-targets          # must be clean
cargo test -p state --lib                     # before v0.52.0 this needed --features tokio/fs
cargo test -p youtube -p engine -p music
```
Also confirm no conflict markers are left:
`grep -rn "<<<<<<<\|>>>>>>>" --include=*.rs --include=*.ftl --include=*.md . | grep -v target`.

### 3.4 Build and install
```sh
cargo build --release --locked -p sonora      # 10–15 minutes
```
Then in PowerShell (closing Sonora stops playback; ask the user first if it is running):
```powershell
Get-Process sonora -ErrorAction SilentlyContinue | Stop-Process; Start-Sleep -Seconds 2
Copy-Item "D:\Data Z\apk vibecoding\sonora-aja\target\release\sonora.exe" "D:\Apps\Sonora\sonora.exe" -Force
```
Check it starts: open the "Sonora (custom)" shortcut and look for
`logging: sonora X.Y.Z started` at the end of `%LOCALAPPDATA%\sonora\sonora.log`, with no new
`ERROR` lines.

### 3.5 Verify the features in the app
Check with the installed release build (`D:\Apps\Sonora\sonora.exe`), not a debug one.

1. Search something (window maximized): four columns, a **Videos** column, more rows load when
   a column is scrolled to its end.
2. Play a song with a known music video (for example "the cure" by Olivia Rodrigo) by
   skipping or picking it, not by resuming a restored song (a resumed song is not looked up):
   a TV button appears in the player bar, left of the other buttons; it switches to the video and back. A music video added with "Play next" plays as its album
   version (log: `… plays as its album version, …`).
3. Settings → Playback: **Play music videos as songs** and **Playback problems** exist.
4. The first song of a run may take ~10 s (the one Premium ask); the next ones start in ~0.5 s.

### 3.6 Free the disk space
Rust build output lives in `target/` and grows fast: a debug build alone took **28.5 GB**.
- Test with the **release** build where you can (`target/release`, then copied to
  `D:\Apps\Sonora`). Build a debug one (`cargo build -p sonora`) only when a quick edit-and-run
  loop is worth it.
- When the update is done and the app is replaced, remove the debug output:
  ```sh
  cargo clean --profile dev        # deletes target/debug
  ```
- Keep `target/release` (about 6 GB): it holds the compiled dependencies, so the next update's
  release build takes about 5 minutes instead of 15. If disk space matters more,
  `cargo clean` removes all of `target/`; nothing is lost, the next build is just slower.
- Screenshots or other scratch files made while testing go outside the repository, or are
  deleted before you finish.

### 3.7 Push
```sh
git push --force-with-lease origin feat/album-versions-of-music-videos
```
A rebase rewrites the commits, so the push must be forced; `--force-with-lease` refuses if the
remote changed meanwhile. Ask the owner before pushing. Never push `main` with custom work,
never push to `upstream`.

The repository's local `user.email` is the owner's GitHub **noreply** address. Keep it: GitHub
rejects pushes of commits with the owner's private email (error `GH007`). If that error
appears, set the noreply address with `git config user.email` and re-author the custom commits:
`git rebase vNEW --exec "git commit --amend --no-edit --reset-author -q"`.

---

## 4. Conflicts seen so far and how they were solved

Upstream keeps changing the same areas. Expect these again:

| File | What happened | Resolution |
|---|---|---|
| `CHANGELOG.md` | Our entries collide with upstream's new release section. | Take upstream's text everywhere. Put **exactly our six entries** (they start with: "YouTube Music search lists music videos…", "YouTube Music search results keep coming…", "YouTube Music songs start in about a second again…", "Playback keeps going through trouble.", "Settings → Playback lists the playback problems…", "On YouTube Music, a music video in a playlist…") under `## [Unreleased]` → `### Added`. Never move upstream's lines into Unreleased, never leave ours inside a released version. `git diff vNEW -- CHANGELOG.md` should show only those lines added. |
| `crates/music/src/lib.rs` | The `pub use models::{…}` list gains new names. | Keep upstream's list and add `SearchKind`. |
| `crates/music/src/lib.rs` | Upstream added `search_with_preview` next to our `search_more`. | Keep both methods. YouTube still answers through `search_all`, which the default `search_with_preview` calls. |
| `crates/music/src/models.rs` | Upstream added `SearchPart` where we added `SearchKind`. | Keep both enums. |
| any provider building a `Found { … }` | New providers or rewrites (e.g. `crates/spotify/src/search.rs`) build `Found` without our fields. | Add `videos: Ok(Vec::new())` and `more: Default::default()`. |
| `crates/state/src/search.rs` | Upstream changed ranking to take several libraries: `&[&[Track]]`, `&[&[Album]]`; replaced the `Abort` guard with `std::mem::DropGuard`; made `Catalog` `Clone`. | Keep upstream's shapes. Our `videos()`, `later()` take `library: &[&[Track]]`; our `Paged` derives `Clone, Default`; our `more()` uses `DropGuard::new(request.abort_handle(), \|handle: AbortHandle\| handle.abort())`. Check that `ask()` still fills `videos: salvaged(…)`, `paged: Paged::default()` and sets `this.more = found.more`. |
| `crates/spotify/src/playback.rs`, `crates/soloist/src/player.rs` | Upstream moved or rewrote them (one was deleted). Our change there only added `reason` to `PlaybackEvent::Unavailable`. | Take upstream's version (`git checkout --ours <file>` during a rebase; `git rm` a file upstream deleted). If the new code builds `PlaybackEvent::Unavailable`, add a `reason: "…".to_owned()`. |
| `crates/youtube/src/client.rs` | Upstream added fields to `YouTubeClient` (e.g. `remote` for Cast). | Keep upstream's fields and add ours: `versions: Mutex<HashMap<String, Option<Track>>>`, initialised in `new()`. |
| `crates/views/src/chrome/player_bar.rs` | The `use state::{…}` list changes. | Keep upstream's list and add `Version`. |
| `assets/i18n/id/*.ftl` | Upstream improves Indonesian strings next to ours. | Keep upstream's wording for its keys and add ours. `toast-playback-stopped` / `toast-playback-timed-out` must say playback stopped because **no song in the queue** could be played (our behaviour), not "several in a row". |

| `crates/state/src/search.rs` (v0.52.0) | Upstream reworked ranking again: `rank_kept(rows, kept, stations, …)` with a `kept: &dyn Fn(&TrackId) -> bool`, a `Folded` passed to `fit(…, folded)`, generic `Scored<T>` and `capped(…).map(…)`. It also added `Kind::Station` / `Hit::Station` (internet radio). | `Kind::ALL` has six kinds (Song, Video, Artist, Album, Playlist, Station); `Kind::searched()` returns `Option<SearchKind>` (`None` for Station) and `has_more`/`more` skip `None`. `videos(kept, &catalog.videos, &query, &mut folded)` mirrors upstream's `songs()`; `later(kept, &catalog.paged)` filters with `track.id.as_ref().is_some_and(kept)`. |
| `crates/views/src/screens/search.rs`, `shared/powerbar.rs`, `shared/pins.rs`, `state/src/control.rs` | Every `match hit` gained a `Hit::Station` arm next to ours. | Keep upstream's arms and add `Hit::Video` beside `Hit::Song` (`Hit::Song(t) \| Hit::Video(t)`); also in helpers such as `current()` and `playable()`. Stations share the Songs column: `SONGS = [Song, Station]`, `VIDEOS = [Video]`; columns: Songs 0, Videos 1, Artists 2, Albums & playlists 3; `seat`: Song 0, Video 1, Artist 2, Album 3, Playlist 4, Station 5. |
| ids everywhere (v0.52.0) | Track ids became `music::TrackId` (`Track.id: Option<TrackId>`); `music::is_local_id` is gone. | Use `TrackId`: `id.plays_locally()`, `id.is_station()`, `track.id.as_ref()` instead of `as_deref()`, `Versions::holds(&TrackId)`, `kept_videos: HashSet<TrackId>`, the YouTube cache `HashMap<TrackId, Option<Track>>`, `play_as_album` returns `TrackId`. Never pair or swap a local file or a radio station. |
| `crates/youtube/src/playback.rs` (v0.52.0) | The `Factory` struct became `pub fn factory(api) -> Arc<dyn PlaybackFactory>` built on `engine::factory`, and the bitrate ceiling is read per load from `ask.quality`. | Create the `premium` flag once inside `factory()` and clone it into each `YouTube { … premium }`; pass it to `attempt_open(&api, &media, id, ceiling, &premium, shelf)`. As of ytmusic-rs `f625709` the Premium ask still comes first, so this fix is still needed. |
| `crates/soloist/src/desk.rs` | New code builds `PlaybackEvent::Unavailable` without our `reason` field. | Add `reason: "…".to_owned()` to each. |
| `crates/views/src/screens/search.rs`, `shared/powerbar.rs` (v0.53.0) | Upstream moved the hit card, `meta`, `noun`, `tag`, `enter`, `toggle`, `open_page`, `plays` and `origin` into `crates/views/src/shared/hits.rs` as traits on `Hit`. | Take upstream's side in both files (only add `Hit::Video` to the arms left there) and port our arms into `hits.rs`: `Hit::Song(track) \| Hit::Video(track)`, `Kind::Video => t!("kind-video")`, the TV fallback, `noun_id`, and `keep_as_video` before `play_radio` in `enter`/`toggle`. |
| `crates/views/src/chrome/player_bar.rs` (v0.53.0) | The fixed `side_buttons` became `items()`, drawn from the user's arrangement (`panels::items(Slot::Player)`). | Take upstream's `items()` and add `.children(self.version_button(cx))` before `panels::lay_out(…)`; `version_button` returns `Option<Button>`. |
| `crates/views/src/screens/settings/playback.rs` (v0.53.0) | Rows are built with `Row::switch(label, switch).into_any_element()`; `ui::spoken` and `cells::relative_stamp` are gone. | `album_versions_row` uses `Row::switch`; the empty problems list uses `div().child(Label::new(…).spoken(id))`; times use `crate::shared::format::relative_stamp`. Keep upstream's new rows (e.g. Block AI music) next to ours. |
| `crates/state/src/settings.rs` (v0.53.0) | Upstream added `skip_ai_music` where we added `album_versions`. | Keep both fields and both defaults. |
| `crates/youtube/src/wire.rs` (v0.53.0) | `wire::track` lost its index argument. | `search.rs` `tracks()` maps with `.map(wire::track)`. |
| ids and strings (v0.53.0) | Album, artist and playlist ids became `music::ItemId`; `Track.artists` is no longer a `String`. | Take upstream's `id.as_str()` / `.text()` forms; ranking fields use `&*track.artists`; `PlaybackProblem.artists` is filled with `track.artists.to_string()`. |
| `crates/music/src/lib.rs`, `crates/youtube/src/client.rs` (v0.54.0) | The default `search_with_preview` no longer calls `search_all`: it runs four searches through `Found::streamed`, which knows no videos and no next pages. The new `suggest` calls it too. | YouTube must override `search_with_preview` itself, or the Videos column and load more vanish without an error. `Found::streamed` fills `videos: Ok(Vec::new())` and `more: HashMap::new()`. |
| `crates/music/src/models.rs`, `state/src/search.rs`, `state/src/control.rs` (v0.54.0) | `Found` and `Catalog` gained `mixed` (one ranking across every kind, for SoundCloud suggestions) where we added `more` / `paged`. | Keep both fields. New `Found { … }` literals (`crates/soundcloud/src/api.rs`) need `videos` and `more`. Spotify's own `with_preview` is gone, so take upstream's side there. New `match hit` in `Hit::peek` needs `Hit::Video`. |
| `crates/state/src/settings.rs` (v0.54.0) | Settings moved from one flat `settings.json` to tables in `settings.toml`. | Take upstream's side, put `album_versions` in the `Playback` table struct and its `Default`, read it as `self.values.playback.album_versions`, and add it to `settings/legacy-keys.json`. |
| `crates/state/src/playback.rs` (v0.54.0) | Upstream added `unavailable()` where our `note()` / `album_lookup()` start, and counts `fails` / `given_up` when a song is given up on. | Keep both. The counting stays in the last `Unavailable` arm, after our network wait and retries, so a Session only hears of a song once we gave up on it. |
| `Hit::Station` / `Kind::Station` everywhere (v0.55.1) | Renamed to `Radio` (the listener's own internet radio). `Station` now means a provider's own station (Apple Music). Rows above that say Station mean what is now Radio. | Take upstream's arms and add `Hit::Video` beside `Hit::Song`; our old side of a hunk has the wrong meaning. `Kind::ALL` has seven kinds, `Kind::searched()` is `None` for both, `SONGS = [Song, Radio, Station]`, `seat`: Song 0, Video 1, Artist 2, Album 3, Playlist 4, Radio 5, Station 6. |
| `crates/views/src/chrome/player_bar.rs` (v0.55.1) | `items(slot, …)` is drawn for `Slot::Player` and `Slot::PlayerEnd`. | Draw `version_button` only for `Slot::Player`, or it shows twice. The bar's width maths (`tool_count`) does not count it, as before. |

If something new conflicts: understand upstream's change first (`git show vNEW:<path>`), keep
it, and re-apply the custom behaviour on top of it. Re-read section 2 for what must survive.

---

## 5. Things that trip agents up

- **Two Sonoras cannot run at once** (single instance). Starting another only focuses the
  running one. Close it first, and know which `sonora.exe` is running
  (`Get-Process sonora | Select Path`): `target\debug`, `target\release` or `D:\Apps\Sonora`.
- Debug builds (`target\debug\sonora.exe`) are slow and only for testing; the owner uses the
  release build copied to `D:\Apps\Sonora`.
- `cargo check -p state` alone fails on `tokio::fs`; check through `-p sonora` or add
  `--features tokio/fs`.
- `ytmusic-rs` (YouTube Music client) is a git dependency pinned in the root `Cargo.toml`; it is
  not in this repository. Do not patch it here; work around it in `crates/youtube`.
- YouTube **live streams** do not play (they need continuous HLS/DASH segment fetching, which
  the engine does not have). That is a known limit, not a regression.
- The first start of v0.54.0 or later moves `%APPDATA%\sonora\settings.json` into `settings.toml`
  and renames the old file to `settings.json.old`. Going back to an older build means renaming
  it back.
- Never log or print cookies, tokens or stream URLs.
