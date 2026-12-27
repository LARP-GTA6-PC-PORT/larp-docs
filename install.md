# Install

Game build must be **1.0.2.1**. Windows 10/11 x64, x86-64-v3 with AVX2, D3D12 GPU with 8 GB VRAM+.

1. Download `LARP-Setup.exe` and `SHA256SUMS.txt`, verify the hash.
2. Install outside the game directory.
3. Extract your own build into a separate folder.
4. Run `LARP.exe`, **Settings → Folders**, point at that folder.
5. **Prepare Shaders**, let it finish.
6. Pick a preset and launch.

| Path | Contents |
|---|---|
| Install folder | Executable, `settings.ini`, cache pointers, logs |
| `%APPDATA%\app.larp.launcher\data\7952987A\` | Save backups |
| Game folder | Untouched |

First launch fetches ~620 MB of runtimes and checks them by SHA-256.
