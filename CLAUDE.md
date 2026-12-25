# The Last Caretaker

The folder layout is in [README.md](README.md).

## Where the game lives on this machine
- Install: `C:\Program Files (x86)\Steam\steamapps\common\Voyage` (Steam app 1783560). An Unreal Engine 5 game. Its folder and program are called Voyage.
- Saves: `%LOCALAPPDATA%/Voyage/Saved/`.

These paths differ per machine. Code takes them from configuration and fails loudly when one is missing or wrong;
it never guesses a default.

## Rules
- The owner's saves are only read until a verified backup of them is in `out/backups/`.
- No save, account id, game code or game asset goes into git: the repo is public.
- Never in other people's games or on public servers.
