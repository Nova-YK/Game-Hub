<p align="center">
  <img src="Assets/logo.png" width="120" alt="Game Hub logo">
</p>

<h1 align="center">Game Hub</h1>

<p align="center">
  <b>Every game you own, in one place.</b><br>
  A free, modern game launcher for Windows that brings your Steam, Epic Games and PC games together in one library.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6" alt="Windows">
  <img src="https://img.shields.io/badge/.NET-10-512BD4" alt=".NET 10">
  <img src="https://img.shields.io/badge/version-2.2.0-FF4655" alt="Version 2.2.0">
</p>

<p align="center">
  <img src="Game%20Hub%20Promo%20thumbnail.jpg" width="720" alt="Game Hub">
</p>

---

## ✨ Features

| | |
|---|---|
| 📥 **Auto-import** | Finds your installed **Steam** and **Epic Games** titles and adds them in one click. |
| ➕ **Add anything** | Add any `.exe`, Windows shortcut (`.lnk`) or Steam shortcut (`.url`), or just **drag it onto the window**. |
| 🖼️ **Box art & sharp logos** | **Fix logos & art** pulls high-resolution icons and official cover/banner art for every game that has it. |
| ⏱️ **Playtime tracking** | Records how long you play and when you last played, including Steam and Epic games. |
| ⭐ **Favourites & workspaces** | Star your favourites and group games into workspaces like *Co-op* or *Backlog*. |
| 🔍 **Search & sort** | Instant search (Ctrl+F) and sorting by A–Z, Recent, Most played or Newest. |
| ✏️ **Edit details** | Rename games, set custom cover art, launch arguments and notes. |
| 🧩 **System tray** | Hides while you play and comes back when you're done. Can also start with Windows. |
| 🔊 **Sound effects** | Responsive UI sounds with an adjustable volume and an optional hover tick. |
| 👤 **Discord sign-in** | Each Discord account gets its own library, and the session is remembered securely. |

---

## 📦 Installation

1. Install the **[.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)** (x64) if you don't already have it.
2. Download the latest `Game-Hub-v2.2.0-Windows-x64.zip` from the **Releases** page.
3. Extract it anywhere and run **`GameLauncher.exe`**.

> Windows SmartScreen may warn you the first time because the app isn't code-signed. Click **More info → Run anyway**.

---

## 🚀 Getting started

1. **Sign in.** Click **Continue with Discord** and approve in your browser.
2. **Import.** Click **Import** to add your installed Steam and Epic games.
3. **Add others.** Use **+ Add Game**, or drag an `.exe` or shortcut onto the window.
4. **Fix logos & art.** One click gives every game sharp icons and box art.
5. **Play.** Hover a card and press ▶, or double-click it.

📺 Watch the [90-second tutorial](#) for a full walkthrough.

### Keyboard & mouse tips

| Action | What it does |
|---|---|
| **Double-click** a game | Launch it |
| **Right-click** a game | Play, favourite, edit, open folder, remove |
| **Ctrl + F** | Jump to search |
| **Esc** | Close a panel or clear the search |
| **Tray icon → right-click** | Launch a recent game or quit Game Hub |

---

## ⚙️ Settings

Open **Settings** at the bottom-left of the sidebar:

- Hide to the tray when a game launches / come back when it closes
- Close button keeps Game Hub in the tray
- Start with Windows (optionally hidden in the tray)
- Check for new Steam / Epic games on startup
- Compact game cards
- Sound effects, hover ticks and volume

---

## 🗂️ Where your data lives

Everything is stored locally in `%LOCALAPPDATA%\GameLauncher`:

| Path | Contents |
|---|---|
| `GameLibraries\<discord-id>.json` | Your game library and playtime |
| `Workspaces\<discord-id>.json` | Your workspaces |
| `settings.json` | App settings |
| `Icons\`, `Art\`, `Covers\` | Extracted icons, downloaded box art, your custom covers |
| `discord-session.dat` | Your Discord sign-in, encrypted for your Windows account |

**Log out** removes the saved Discord session. Your library is kept for the next time you sign in.

---

## 🛠️ Building from source

**Requirements:** Visual Studio 2026 (or the .NET 10 SDK) with the *.NET desktop development* workload.

```bash
git clone <this-repo>
cd GameLauncher
dotnet build -c Release
```

Or open `GameLauncher.slnx` in Visual Studio and press **F5**.

To produce a release folder:

```bash
dotnet publish -c Release -o publish
```

### Project layout

```
GameLauncher/
├── App.xaml              # Theme: colours, buttons, inputs, toggles, scrollbars
├── MainWindow.xaml       # UI layout (login, sidebar, hero banner, game grid, panels)
├── MainWindow.xaml.cs    # App logic: library, launching, playtime, tray, Discord sign-in
├── Models.cs             # GameEntry, AppSettings and save-file models
├── Services.cs           # Steam/Epic scanner, icon extraction, box-art finder, sound mixer
└── Assets/               # App icon, logo and sound effects
```

---

## ❓ FAQ

**Is my Discord password shared with Game Hub?**
No. Sign-in uses Discord's official OAuth page in your browser, and Game Hub only asks for your username and avatar.

**Why didn't a game get box art?**
Art comes from the Steam store, so games that aren't sold on Steam keep their icon. Set your own with **Right-click → Edit details → Choose cover**.

**Playtime didn't record for a Steam/Epic game.**
Game Hub watches for the game's process inside its install folder. If the store takes more than about 90 seconds to start the game, that session isn't counted.

---

<p align="center">Made with ❤️ for people with too many launchers.</p>
