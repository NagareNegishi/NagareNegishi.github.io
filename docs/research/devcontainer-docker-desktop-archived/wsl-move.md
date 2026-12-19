# Move the portfolio to the WSL filesystem while on Docker Desktop

Moves the repo from `C:\` to `~/REPOS/NagareNegishi.github.io` in Ubuntu, still running on Docker Desktop. Run one command at a time and check its result before going on. If a result doesn't match, stop: the `C:\` copy is untouched and still works.

Needed once per machine: the **WSL** extension by Microsoft in VS Code on Windows (Ctrl+Shift+X, search `WSL`).

Fill in `<win>`: the repo's Windows path, with `C:\` written as `/mnt/c/` and each `\` as `/`.

Claude closes at step 2. Open this file in a Windows editor from the `C:\` copy instead: `<repo folder>\docs\research\devcontainer-docker-desktop-archived\wsl-move.md`.

## Before moving: config changes

Done 2026-12-19, with the setup before them kept in `config/`:

- A. Dropped `:cached` from the workspace mount in `.devcontainer/docker-compose.yml`. This repo has no named volume over `node_modules` and no `chown`, so there is nothing else to remove. The `claude-credentials` volume stays.
- B. Install command for step 19:
  1. `cd /workspaces/NagareNegishi.github.io && npm install && echo OK`

Don't rebuild the container from the `C:\` copy after this change: `node_modules` would sit on the slow mount.

## Move

### In the repo's container window

1. Do: Ctrl+C in every terminal running a dev server
   Expected: a shell prompt in each

2. Run: `/exit` (in the Claude terminal)
   Expected: a shell prompt

3. Run: `git status`
   Expected: a branch name and maybe some files
   Then: write both down

4. Run: `exit` (in every terminal)
   Expected: the terminal panel is empty

5. Do: **File > Close Remote Connection**, then close the window
   Expected: no VS Code window open

From here on, don't open the `<win>` copy in VS Code.

### In PowerShell

6. Run: `wsl`
   Expected: an Ubuntu prompt

### In Ubuntu

7. Run: `cd ~ && pwd`
   Expected: `/home/<WSL user>`

8. Run: `ls -A <win>`
   Expected: the repo's files, including `.devcontainer` and `.git`

9. Run: `ls -A ~/REPOS/NagareNegishi.github.io`
   Expected: `No such file or directory`
   If not: stop

10. Run: `cp -a <win> ~/REPOS/NagareNegishi.github.io`
    Expected: no output
    If not: stop

11. Run: `find <win> | wc -l`
    Expected: a number

12. Run: `find ~/REPOS/NagareNegishi.github.io | wc -l`
    Expected: the same number as step 11
    If not: stop

13. Run: `cd ~/REPOS/NagareNegishi.github.io && git status`
    Expected: the same as step 3
    If not: stop

14. Run: `code .`
    Expected: a VS Code window with `WSL: Ubuntu` in the bottom-left corner

### In that VS Code window

15. Do: F1, **Dev Containers: Rebuild Container**
    Expected: `Dev Container` in the bottom-left corner

16. Run: `df -T /workspaces/NagareNegishi.github.io`
    Expected: the type is not `9p`
    If not: stop

17. Run: `git status`
    Expected: the same as step 3
    If not: stop

18. Run: `claude`
    Expected: Claude starts here

19. Run: the install command from B
    Expected: `OK` on the last line
    If not: stop

20. Run: `npm run lint`, then `npm run build`
    Expected: both pass

21. Run: `npm run dev`
    Expected: the Vite dev server starts on port 5173
