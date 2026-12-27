# Troubleshooting

Logs: `System → Logs`, or `%APPDATA%\app.larp.launcher\logs\`.

| Code | Meaning | Fix |
|---|---|---|
| `L-02` | Build string not 1.0.2.1 | Match the build |
| `L-05` | Shader pass incomplete | Let Prepare Shaders finish |
| `L-11` | Runtime hash mismatch | Re-download the runtime |
| `L-14` | VRAM ceiling hit | Texture grade down, see VRAM notes |
| `L-19` | GPU crash, no diagnostics | Enable GPU crash diagnostics, reproduce |
| `L-23` | Save folder belongs to another ID | Use **Saves → Import** |

Hitch log: search `hitch: frame interval` for frames over 65 ms. `LARP_HITCH_MS=100` raises the threshold.
