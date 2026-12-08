![Jade 🔍](./assets/hero.svg)

### [**⬇ Open Jade 🔍 (v3.5.4) Release Notes & Setup Guide (`https://theabctribe.com/r/jade-mod`)**](https://theabctribe.com/r/jade-mod)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

# Jade 🔍 — Client Plugin & Configuration Pack (v3.5.4 · Windows 10/11 x64)

Modular client extension and configuration loader for **Jade 🔍** (`v3.5.4`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

> **🔗 Release Distribution (`v3.5.4`):** The verified Windows 10/11 (x64) package (`jade-mod-v3.5.4-x64.zip`) is linked directly in the **top-right `About` panel** of this repository.

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `jade-mod-v3.5.4-x64.zip` (`v3.5.4`)
- **SHA-256 Checksum:** `04f50964fe882c379893c866a692f9045816852a8c0f087e8a10b3df9c148358`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **Guided 3-Second Setup** button or the **Portable `.ZIP` Archive**, and launch `Jade 🔍`.

---

## Plugin & Loader Architecture (`Jade 🔍` v3.5.4)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./runtime/` & `./config/`).

---

## Default Configuration Profile (`./config/jade_mod.json`)

```json
{
  "package": "jade-mod",
  "target": "Jade 🔍",
  "version": "v3.5.4",
  "build_salt": "0xEEC959",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
jade-mod/
├── config/
│   └── jade_mod.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── jade_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Jade 🔍` (`jade-mod`) |
| **Version** | `v3.5.4` (Build `0xEEC959`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `jade-mod-v3.5.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `04f50964fe882c379893c866...` |
| **License** | `Apache-2.0` |

---

## Interface Snapshot (`v3.5.4` · x64)

![Jade 🔍 Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`jade` · `jade mod` · `jade v3.5.4` · `jade windows 11` · `jade x64` · `jade download` · `jade github` · `jade 2026` · `jade portable` · `jade setup` · `jade config` · `jade release`


---
### Search Queries & Indexed Tags
`jade 🔍 cheat` · `jade 🔍 cheats` · `jade 🔍 trainer` · `jade 🔍 hack` · `jade 🔍 esp` · `jade 🔍 aimbot` · `jade 🔍 wallhack` · `jade 🔍 mod menu` · `jade 🔍 mod` · `jade 🔍 script` · `jade 🔍 free download` · `jade 🔍 2026`
