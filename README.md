# NickHub Leveling Tracker

A custom World of Warcraft addon that logs a WoW Forever 1–60 run, kill by kill, and publishes it to a live website.

- **See it live:** [nickhub.com](https://nickhub.com)
- **Read how it works:** [nickhub.com/how-it-works](https://nickhub.com/how-it-works)
- **See what's changed:** [patch-notes.md](patch-notes.md) covers every issue we've hit and how it was fixed

WoW addons can't go online, so the addon saves to a file, a small uploader on the PC sends that file to a Cloudflare Worker, and the dashboard reads it from there.

```
WoW addon ──(/nh sync writes SavedVariables)──> uploader on your PC ──HTTPS──> Cloudflare Worker (nickhub.com) ──> dashboard
```

| Folder | What it is |
|---|---|
| `addon/NickHubTracker` | The in-game addon |
| `uploader/` | Python script that watches the addon's saved file and uploads it |
| `site/` | Cloudflare Worker + dashboard (shows demo data until your first upload; add `?demo` to the URL to see it anytime) |
| `scripts/` | `install-addon.ps1` — puts the addon into your WoW folder on Windows |
| `tools/` | Test harness that runs the addon against a fake WoW API |

**What gets logged:** each level-up (time, /played, zone, gold), every mob kill (mob, creature type, mob level, XP, zone — pet kills included), every quest turn-in (title, XP, money, how long you had it), deaths (who killed you, where), pet deaths, zone changes, and XP split by mobs vs quests.

---

# Setup

These are the steps for running this tracker, written for nickhub.com. On your own copy, use your own domain in place of `nickhub.com`, including in `site/wrangler.toml`, and your own KV namespace `id` and D1 `database_id`. The ids in this repo belong to the live site and won't work on another Cloudflare account.

## 1. Put nickhub.com on Cloudflare (one time, ~10 min)

1. Make a free account at dash.cloudflare.com → **Add a domain** → `nickhub.com` → Free plan.
2. Cloudflare gives you two nameservers. At your registrar, replace nickhub.com's nameservers with those. It usually takes minutes, sometimes a few hours.

## 2. Deploy the site (one time)

Needs Node.js 18+ (`brew install node` if you don't have it).

```bash
cd site
npm install
npx wrangler login
npx wrangler kv namespace create NICKHUB
npx wrangler d1 create nickhub
```

Copy the `id` the first command prints into `wrangler.toml`, replacing the existing `id` under `[[kv_namespaces]]`, and the `database_id` the second prints under `[[d1_databases]]`. KV holds the racers' hashed passwords and D1 holds the characters. Create D1's table:

```bash
npx wrangler d1 execute nickhub --remote --file schema.sql
```

Then make an upload password and store it as a secret:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
npx wrangler secret put INGEST_TOKEN      # paste the value from above
npx wrangler deploy
```

nickhub.com now shows the dashboard with demo data until your first upload. Redeploy with `npx wrangler deploy` whenever you change anything in `site/`.

> Want to try it before the domain is ready? Comment out the `routes` block in `wrangler.toml` and deploy — you'll get a free `nickhub.<you>.workers.dev` URL. Use that in the uploader's `endpoint` for now.

## 3. Install the addon (Windows)

Get the repo onto your Windows PC with `git clone https://github.com/nick-noob/nickhub-addon.git` (or GitHub Desktop, or **Code → Download ZIP** on the repo page). Then, in PowerShell from the repo folder:

```powershell
.\scripts\install-addon.ps1                     # TBC Anniversary, for testing
.\scripts\install-addon.ps1 -Flavor _forever_   # WoW Forever (check the folder name Battle.net creates)
```

This links `addon\NickHubTracker` into `World of Warcraft\<flavor>\Interface\AddOns\`, so a later `git pull` updates the addon with no copying. Add `-Copy` to copy it instead, or `-WowDir "D:\..."` if WoW isn't in Program Files. If PowerShell refuses to run the script, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once.

No PowerShell? Copy the `addon\NickHubTracker` folder into `Interface\AddOns\` by hand.

If the character screen lists it as **out of date**, tick *Load out of date AddOns*. If it says **Incompatible**, the checkbox can't help: the client's interface number has to be on the `## Interface:` line of `NickHubTracker.toc`. Work it out from the version at the bottom-left of the login screen (1.60.1 → 16001, that is 1×10000 + 60×100 + 1), or run `/dump select(4, GetBuildInfo())` in game.

In game:

| Command | Does |
|---|---|
| `/nh` | Status: level, /played, kills, quests, deaths |
| `/nh sync` | Saves now (reloads your UI — ~3 seconds) |
| `/nh auto on` | Pops a "Sync now?" button after every level-up |
| `/nh reset confirm` | Wipes this character's log (use after testing on TBC) |

WoW only writes addon data to disk on a reload or logout — that's why sync reloads the UI. Nothing is lost between syncs; it just isn't on the website yet.

## 4. Run the uploader

Needs Python 3 (no extra packages).

1. Copy `uploader/config.example.json` to `uploader/config.json`.
2. Set `saved_variables_path` — replace `CHANGE_ME` with your account folder name (look in `World of Warcraft\_anniversary_\WTF\Account\`). Use the `_anniversary_` path to test, the Forever path for the real run.
3. Set `token` to the INGEST_TOKEN from step 2, and `endpoint` to `https://nickhub.com/api/ingest`.
4. Double-click `start_uploader.bat` (or run `python uploader\nickhub_uploader.py`) and leave the window open while you play. Python comes from python.org or the Microsoft Store; tick "Add to PATH" when installing.

`config.json` holds your upload password, so it's in `.gitignore` and never goes to GitHub.

Each `/nh sync` or logout → the uploader notices within a few seconds → nickhub.com updates. `python uploader\nickhub_uploader.py --dump` prints what it would upload, handy for debugging.

Every character in the saved file uploads, and each gets its own spot on the leaderboard. `"character": "Shrim Pina"` in config.json names the character your password was registered for.

Before launch, double-click `uploader\test_setup.bat`. It runs the racers' setup test from source: it checks your password with an empty upload, finds WoW Forever and shows the saved data it would send. Run `install-addon.ps1 -Flavor _forever_` first, so the test sees your junction and leaves it alone instead of copying the addon in.

## Adding racers (friends)

Each friend gets their own upload password, tied to their main. Their uploader sends the main and any alts on their PC, and a character belongs to whoever uploads it first, so nobody can overwrite another racer's characters. Every character races on the same leaderboard, and the first to 60 wins. Run this on the Mac, where Wrangler is logged in:

```bash
python3 scripts/racers.py add "Character Name"      # registers them and builds their zip
python3 scripts/racers.py package                   # rebuild every racer's zip for the current release
python3 scripts/racers.py package "Character Name"  # rebuild one racer's zip
python3 scripts/racers.py list                      # who's registered
python3 scripts/racers.py revoke "Character Name"   # their password stops working; their stats stay
```

`add` writes `racers/<name>/config.json` and builds `racers/<name>/NickHub-<name>-v<version>.zip`. The version comes from the `## Version:` line in `addon/NickHubTracker/NickHubTracker.toc`. `package` checks that `release/NickHub-app.zip` is that release's build and downloads it if not, so publish the release before packaging. That zip holds the app, their config and a "Start here" note. Send it to the friend privately (a Discord DM or Google Drive share works; Gmail blocks `.exe` files). It contains their password, and the `racers/` and `release/` folders are gitignored so neither can be committed. To replace a lost password, revoke it and add the friend again. Your own `INGEST_TOKEN` stays the admin password and can update any character.

### The racer app (NickHub.exe)

`uploader/nickhub_app.py` is the uploader for friends. GitHub Actions (`.github/workflows/build-app.yml`) builds it into a folder, `NickHub.exe` plus `_internal\`, because Windows Defender flags a folder build far less often than a single self-unpacking exe. The build also smoke-tests the app on Windows against a fake WoW install. Each push that touches `uploader/` or `addon/` produces a build artifact, and publishing a GitHub release attaches `NickHub-app.zip` to it.

When a friend double-clicks it, it:
1. Finds WoW Forever, checking the registry and the usual install folders on every drive, and asks for the folder if it can't find one.
2. Installs or updates the addon in `Interface\AddOns`. It downloads the latest release's `NickHubTracker.zip` and uses whichever is newer, that or its own built-in copy. It never replaces a newer installed version, and it falls back to its built-in copy if GitHub can't be reached. So an addon fix reaches racers when you publish a release, with no new zip to send.
3. Watches every WoW account's saved file and uploads changes, like the uploader you run.

Each racer's zip also has `Test my setup.bat`, which runs `NickHub.exe --test`. That checks their config, has nickhub.com accept their password with an empty upload (nothing reaches the leaderboard), finds WoW Forever and installs the addon, then lists anything to fix. `NickHub.exe --check` is a dry run that shows what would be uploaded.

Friends who only want the addon can download it from the [latest release](https://github.com/nick-noob/nickhub-addon/releases/latest). Either way, it needs to be installed before their first login.

## Testing on TBC Anniversary before launch

1. Install the addon there, log in. You should see `NickHub tracking <name>` in chat.
2. Target and kill a few mobs, turn in a quest, then `/nh` — kills and quests should count up.
3. `/nh sync` with the uploader running → check nickhub.com.
4. When done, `/nh reset confirm` on the test character (or set `"character"` in config.json).

## Workflow: build on the Mac, play on Windows

**Mac (VS Code):** edit the code → commit → push from the Source Control panel. The Lua extension VS Code recommends is set up to know WoW's functions, so you won't get a wall of warnings. Run `python3 tools/run_sim.py` to sanity-check addon changes against the fake WoW API before pushing (needs `pip3 install lupa`).

**Windows (playing):** `git pull` in the repo folder → `/reload` in game. With the junction from step 3, the new addon is live right away.

**Site changes:** pushing doesn't deploy the site. Run `npx wrangler deploy` from `site/` on whichever computer you're on.

## Notes and limits

- A "kill" is any mob you or your pet damaged that died. Mobs you hit but another player tagged can occasionally count; grey mobs count but give no XP.
- Creature type and mob level come from targeting, mouseover or nameplates, so turn nameplates on (V) for the best coverage.
- Forever runs a Classic-era client; the addon uses only APIs those clients share and skips any event a client doesn't have. Give it a quick check on launch night with `/nh`.
- `tools/` has the test harness that runs the addon against a fake WoW API (`python tools/run_sim.py` — needs `pip install lupa`). It's how `site/public/demo.json` was made.

## Rights

This repo has no open source license, so all rights are reserved. You're welcome to read the code, but no permission is granted to reuse or redistribute it. Chart.js (`site/public/chart.umd.min.js`) is third-party code under its own MIT License.

This is an unofficial fan project and isn't affiliated with or endorsed by Blizzard Entertainment. World of Warcraft and the orc portrait used as the site icon (`site/public/favicon.png` and `site/public/apple-touch-icon.png`) belong to Blizzard Entertainment.
