# F10Studio

Standalone Roblox Studio `0.750` Executor for local place testing, anti-cheat research, and Luau script development.

---

## Important Notice (Offline Mode)

By default, F10Studio runs **offline** with no Roblox account configured.

Without configuring your own `.env` credentials:

- **Remote assets (`rbxassetid://`) may appear invisible or fail to load** — including default character animations, avatar meshes/accessories, decals, audio, and Toolbox models.
- **Online Roblox services are unavailable** — features that rely on Roblox cloud APIs (`DataStoreService`, `MarketplaceService`, `GroupService`, `BadgeService`, `InsertService`, `MessagingService`, `TextService`, cloud plugins, etc.) may fail or behave unexpectedly.
- Local `.rbxl` / `.rbxlx` places, local scripts, client-server `RemoteEvent` / `RemoteFunction` testing, Studio MCP, and Identity 8 Luau execution work normally offline.

---

## Data & Configuration (`%LOCALAPPDATA%\F10Studio`)

F10Studio installs per-user into **`%LOCALAPPDATA%\Programs\F10Studio`** (zero Administrator/UAC prompt required) and stores all user data separately in **`%LOCALAPPDATA%\F10Studio\`**:

- `%LOCALAPPDATA%\F10Studio\workspace\` — Script filesystem root (`readfile` / `writefile` / `saveinstance`, opened via the **Workspace** button).
- `%LOCALAPPDATA%\F10Studio\autoexec\` — Scripts executed automatically in alphabetical order whenever the Client VM attaches after pressing **Play (F5)**.
- `%LOCALAPPDATA%\F10Studio\.env` — Optional configuration for custom username/display name or remote `rbxassetid://` assets. When saved via **Settings**, `ROBLOSECURITY` is encrypted at rest with Windows DPAPI (`dpapi:...`) tied to your Windows user account.

To configure `.env` manually (or use the in-app **Settings** window):

1. Copy `.env.example` from `%LOCALAPPDATA%\Programs\F10Studio` to **`%LOCALAPPDATA%\F10Studio\.env`**.
2. Fill in your settings:

```env
USERNAME=Roblox
DISPLAY_NAME=Roblox
USER_ID=1
ROBLOSECURITY=
```

- Leave `ROBLOSECURITY` blank to stay completely offline.
- If you set `ROBLOSECURITY`, use a throwaway/alt account and **never share your `.env` file**.

---

## Usage

1. Run `F10Studio.exe`.
2. Click **Launch Studio** (or click **Open** to pick a `.rbxl` / `.rbxlx` place and launch Studio immediately; right-click **Open\*** to reset back to Baseplate).
3. Press **Play (F5)** in Roblox Studio.
4. Write Luau in the editor and press **Ctrl+Enter** (or click **EXECUTE**).
5. Click the **Settings** gear icon in the title bar anytime to adjust game identity / anti-tamper overrides, executor surface identity / HTTP profile, and Studio account (`.env`) settings.
6. Click **Check for updates** in the bottom status bar anytime to check for and install newer releases automatically (verified with ECDSA P-256 signed `SHA256SUMS.txt` + SHA-256 checksum).

---

## Security & Integrity

- **Zero telemetry / offline by default:** F10Studio makes no outbound network connections on its own unless you explicitly click **Check for updates** (`api.github.com` / GitHub Releases) or configure an optional cookie / run a script that performs HTTP requests.
- **No system modification:** Does not edit Windows `hosts`, does not require Administrator privileges, and cleanly registers/removes per-user entries in Windows Installed Apps.
- **Signed release manifests:** Every release includes `SHA256SUMS.txt` and `SHA256SUMS.txt.sig` (ECDSA P-256 over SHA-256), verified against the pinned public key inside `F10Studio.exe` before any update binary is executed.
