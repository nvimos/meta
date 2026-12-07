# the Repos crawl: fewer calls, better skip rules, seven levels

Status: Built 2026-12-06 on the branch `PR-crawl-rules` (ops), not yet tried in the app.

## Why

The Repos mode's crawl finds the checkouts below a start folder. On a home folder it spends most of
its time in folders that never hold one: package stores, browser caches, tool installs, build
caches. Its skip list is short, matched by name only, and also skips names people give their own
folders (`build`, `bin`, `out`, `target`, `dist`, `vendor`), so a checkout inside one of those is
never found. And every folder costs two calls: a stat for `.git`, then the listing.

With better rules the crawl can go deeper for the same cost, so the default depth goes from 5 to 7.

## The idea

- One call per folder
  - above the depth limit, a folder is listed once; a `.git` in that listing (a folder for a clone,
    a file for a worktree or submodule, any casing) makes it a repository, with no stat
  - only folders at the depth limit, which are never listed, get the one stat for `.git`
- Skip by name and place, before a folder is opened
  - coding tools' state: inside `.claude` and `.grok` everything is skipped except `worktrees`,
    whose checkouts are the user's
  - game saves: `Saves`, `Game Save` and `Game Saves` anywhere below a `Documents` folder; the
    same names elsewhere are walked
  - WordPress's own code: `wp-includes` and `wp-admin`; `wp-content` (plugins, themes) is walked
  - programs: `bin` anywhere, which covers `/bin`, `/usr/bin`, `/usr/local/bin` and `.local/bin`
  - packages (`node_modules`, `vendor`, `site-packages`, `.m2`, `.gradle`, `.pub-cache`, ...), bytecode
    (`__pycache__`, `.pytest_cache`, ...), build caches (`.dart_tool`, `.next`, `.turbo`, ...),
    browser caches (`Cache_Data`, `GPUCache`, `Code Cache`, `Service Worker`, ...), `.cache`, trash,
    other version control data (`.hg`, `.svn`), editor settings (`.idea`, `.vscode`)
  - by place: `AppData/Local/Temp`, `AppData/Local/Microsoft`, `AppData/Local/Packages`,
    `go/pkg/mod`, `.local/share/nvim`, `scoop/apps`, ...: the end of the path must match
  - tool installs and their clones: `.rustup`, `.cargo`, `.nvm`, `.pyenv`, `.conda`, plugin
    managers' folders; these hold repositories, but not the user's
  - system folders at the root of any drive (`Windows`, `Program Files`, `ProgramData`,
    `$WinREAgent`, ...), not only on `C:`; `/usr`, `/proc` and the like at `/` elsewhere
- Skip by layout, from the listing the walk already has, whatever the folder is called
  - a browser cache (`index`, `data_0`, `data_1`), a browser profile (`Local State` with `Default`),
    a Python environment (`pyvenv.cfg`, or `Scripts`, `Lib`, `Include`), a Rust build folder
    (`deps`, `incremental`, `build`, `examples`), a bare repository (`HEAD`, `objects`, `refs`)
  - other people's packages under any name: Composer's (`autoload.php` beside `composer/`, as in
    every WordPress plugin's `vendor`), Go's (`modules.txt` and only folders named after hosts,
    such as `golang.org/`)
  - a checksum store: most subfolders named `00`-`ff`, or nearly all names hex or UUIDs
  - a folder of mostly compiled files (`.pyc`, `.class`, `.o`)
  - a catalogue: 20 or more folders named with one character (`A`-`Z`, `0`-`9`, `#`), making up
    90 % or more of its folders, like a collection of ROMs sorted by first letter
  - an installed program: an uninstaller (`unins000.exe`, `uninstall.exe`), the Unity player
    (`UnityPlayer.dll`, or a `*_Data` folder beside an `.exe`), Steam's library (`steam_api.dll`),
    or 16 or more `.dll` files beside an `.exe`; a repository's own folder is never judged by
    this, since its `.git` is found first, and a folder with DLLs but no `.exe` is walked
  - an install prefix: `bin` and `lib` beside `share`, `include` or `etc`
- Skip dead ends, from what the walk has already seen
  - a folder with 40 or more subfolders whose first 8 listed ones are plain leaves (no folder
    inside, no `.git`): the rest are not opened. A collection with a folder per item is the typical
    case, and it needs no names. A repository or a subfolder among the first 8 keeps the group
    walked. Known limit: a repository after 8 plain leaves among 40 or more siblings is missed.
- Names people use themselves are walked: `build`, `out`, `target`, `dist`, `obj`, `coverage`.
  Missing a repository is worse than walking a cache; a real cache under such a name is caught by
  its layout. `bin` and `vendor` stay skipped: programs and other people's code.
- The browsed folder itself is never skipped by its layout: it is where the user asked to look.
- The default depth is 7 (was 5); the setting keeps its range of 1 to 12.
- The ceiling on how many folders one crawl opens becomes a setting, Crawl limit in the Opening
  tab: 1,000 to 1,000,000, default 20,000 as before. Like the depth it applies to the next crawl.
  The message of a stopped crawl says to narrow the folder or raise the limit in Settings.

- The crawl runs from the command line too: `ops.exe --crawl [folder] [--depth N] [--limit N]
  [--skips]` starts no window, walks, prints the report and exits
  - one line per item, the kind first: `match` (a repository), `skip` (how many folders each rule
    skipped, by its reason), `slow` and `wide` (the slowest and widest folders), `done` (time,
    depth, folders, repositories, skips); `--skips` adds a `drop` line for every skipped folder
    with its reason; a crawl stopped at the folder limit says so and names `--limit`
  - exit code 0 when done, 1 when the folder is not there, 2 for a bad flag; `--help` prints the
    usage
  - depth and limit take the defaults, not the saved settings
  - `make crawl dir=C:/ depth=7 skips=1` runs it and waits, since the shell does not wait for a
    window program

## Use cases

- I open Repos on `C:/Users/me`. The checkouts in `~/ws/<group>/<project>` six levels down now
  show up without touching the setting, and the crawl does not open `AppData/Local/Packages` or
  the Chrome profile.
- I keep a clone in `~/ws/build/tools`. It used to be invisible, since `build` was skipped; now
  it is listed.
- I have a games folder with a ZX Spectrum collection of 9,000 folders, sorted into `A` to `Z`.
  The crawl no longer opens any of them. Crawling `C:/` falls from 14 s to under 1 s.
- A WordPress site under `Local Sites` has 8 plugins, each with a Composer `vendor`: none of them
  is opened.
- A Rust project outside git has a `target` folder: the crawl opens it once, sees the build
  layout, and goes no further.

## Technical

- `lib/local/crawl_rules.dart`: `CrawlRules.byName(path, windows:)` and
  `CrawlRules.byLayout(children)`, each returning the reason or null; no calls of their own
- `lib/local/browser.dart`: the walk lists a folder and checks the listing for `.git`; the stat
  only at the depth limit; `skip` and `skipTrees` replaced by the rules; `depthDefault = 7`
- `lib/local/crawl_cli.dart`: `parseCrawlArgs`, `runCrawl`, `formatCrawl`; `lib/main.dart` calls
  them before the app starts and exits; `windows/runner/main.cpp` binds stdout and stderr to the
  parent's console when the command line has `--crawl`, unless they were redirected; `ScanReport`
  gains `skipReasons` and `skips`, filled when `RepoBrowser.collectSkips` is on
- `maxDirectories` becomes `RepoBrowser.maxFolders` (an instance field, like `maxDepth`), with
  `folderLimitMin`, `folderLimitMax` and `folderLimitDefault`; the pref key is `scanFolderLimit`;
  `SettingsState.typeScanFolderLimit` saves a valid number and calls `onFolderLimit`, which the
  shell points at the browser; the Settings view's `_WheelField` became the general `_NumberField`
- tests in `test/local_browser_test.dart`: the repository from the listing with one stat at the
  limit; a checkout inside `build` found; caches skipped by name, place and layout; system folders
  on `D:`
