# F10Studio v0.0.3

Standalone Roblox Studio `0.750` Executor for local place testing, anti-cheat research, and Luau script development.

---

## Important Notice (Offline Mode)

By default, F10Studio runs **offline** with no Roblox account configured.

Without configuring your own `.env` credentials:

- **Remote assets (`rbxassetid://`) may appear invisible or fail to load** — including default character animations, avatar meshes/accessories, decals, audio, and Toolbox models.
- **Online Roblox services are unavailable** — features that rely on Roblox cloud APIs (`DataStoreService`, `MarketplaceService`, `GroupService`, `BadgeService`, `InsertService`, `MessagingService`, `TextService`, cloud plugins, etc.) may fail or behave unexpectedly.
- Local `.rbxl` / `.rbxlx` places, local scripts, client-server `RemoteEvent` / `RemoteFunction` testing, Studio MCP, and Identity 8 Luau execution work normally offline.

---

## Configuration (`.env`)

To set a custom username/display name or load remote `rbxassetid://` assets:

1. Copy `.env.example` to `.env`:
   - **Installed to `C:\Program Files\F10Studio`:** save your `.env` in `%LOCALAPPDATA%\F10Studio\.env` (editable without Administrator rights).
   - **Portable folder:** save `.env` right next to `F10Studio.exe`.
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

## Auto-Execute (`autoexec/`)

Place any `.lua`, `.luau`, or `.txt` scripts into the `autoexec/` folder (`%LOCALAPPDATA%\F10Studio\autoexec` when installed in `Program Files`, or `./autoexec` in portable mode). They run automatically in alphabetical order whenever the Client VM attaches after pressing **Play (F5)**.

---

## Usage

1. Run `F10Studio.exe`.
2. Click **Launch Studio** (or click **Open** to pick a `.rbxl` / `.rbxlx` place and launch Studio immediately; right-click **Open\*** to reset back to Baseplate).
3. Press **Play (F5)** in Roblox Studio.
4. Write Luau in the editor and press **Ctrl+Enter** (or click **EXECUTE**).
5. Click **Check update** in the bottom status bar anytime to check for and install newer releases automatically (with SHA-256 verification).
