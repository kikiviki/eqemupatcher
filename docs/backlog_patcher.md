# Backlog — EQEmuPatcher

Project status tracker for the custom client patcher. Setup details in the vault: `WorldDungeon/03 Code & Technical/EQEmuPatcher-Setup.md`. Main project backlog: `/opt/eqemu-servers/akk-stack/code/docs/worlddungeon/BACKLOG.md`.

## Status (2026-07-28)

- Repo cloned to `/opt/eqemu-servers/eqemupatcher`
- Origin repointed to our fork: `git@patcher.github.com:kikiviki/eqemupatcher.git` (SSH host alias — repo-scoped deploy key `~/.ssh/id_ed25519_patcher`, see `~/.ssh/config`)
- Confirmed buildable on Debian via Mono (`mono-devel` + `nuget` + `msbuild`) — .NET Framework 4.5 WinForms, no Windows needed to compile. Mono **not yet installed**.
- Possible snag: project uses Fody (IL weaving); if it fails under Mono, drop Fody and ship dependency DLLs alongside the exe.

## Backlog

- [ ] Install Mono toolchain: `apt install mono-devel nuget`
- [ ] Decide patch host URL (serve from akk-stack box?)
- [ ] Decide which client version(s) to support (default: RoF)
- [ ] Edit `MainForm.cs` — set `serverName` and `fileListUrl` (baked into exe)
- [ ] Build: `nuget restore` + `msbuild /p:Configuration=Release`
- [ ] Commit config changes and push to our fork
- [ ] Build/get `filelistbuilder` binary (Go source in repo)
- [ ] Create staging dir(s) per client, copy patch files in, configure `filelistbuilder.yml`
- [ ] Run filelistbuilder → upload `filelist_*.yml` + files to patch host
- [ ] Test `eqemupatcher.exe` next to `eqgame.exe` (needs Windows or Wine)
- [ ] Optional: custom 400x450 `eqemupatcher.png` splash screen
- [ ] Distribute exe to players

## Notes / decisions log

- 2026-07-28: chose plain clone + browser fork over `gh` (not installed).
