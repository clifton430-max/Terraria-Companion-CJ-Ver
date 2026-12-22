# Terraria-companion

Six companions live on your Mac, and a Terraria world runs behind your windows. Open the menu to choose your team, explore the world yourself, or let the team build a town.

![The Characters menu open over a forest, hills and caves on the desktop](docs/screenshots/menu-and-world.png)

## Put the world behind your windows

Open **World** and turn on **Show a Terraria world behind my windows**. Drag the exposed desktop to look around, or use the menu bar’s **Let the Team Play (Build a House)** command to watch the team build.

![The background world with forested mountains, trees and a grassy hillside](docs/screenshots/world.png)

## Inside the menu

Double-click a companion to open the menu. Choose **Characters** to bring another member of the team onto your desktop, or open **Combat** to equip a weapon and start training.

![Full menu with Avery, the combat inventory and training controls](docs/screenshots/menu.png)

<details>
<summary>More screenshots — building and combat</summary>

**1.** Double-click a team member to open the menu. Under **Desktop**, choose a block and click **Start building**. Click to place a block and right-click to remove it.

![Desktop panel with block choices and invisible platform controls](docs/screenshots/desktop.png)

**2.** Open **Combat** and select a weapon to see its stats. Choose **Start training**, then **Attack** to try it on a dummy.

![Combat panel showing the Rustic Sword, weapon stats and training controls](docs/screenshots/combat.png)

</details>

## The team

The team can give reminders, play chess, help with studying and answer questions in chat.

| Name | Role | Suit |
| --- | --- | --- |
| Morgan | Executive Assistant | Navy (the look can be changed from the Character tab) |
| Avery | Chief of Staff | Charcoal |
| Jordan | Events & Communications Lead | Burgundy |
| Riley | Health & Wellness Advisor | Grey |
| Quinn | Research Analyst | Brown |
| Casey | Engineering Lead | Olive |

## Requirements

- macOS 14 or newer
- **Terraria installed through Steam** on the same Mac. The characters, the world and the sounds are read from your own Terraria install at runtime, and the app ships without game assets. Without Terraria the app still runs, but the characters can't be drawn.
- To build: Node.js 20+, Rust (via [rustup](https://rustup.rs)) and the Xcode Command Line Tools (`xcode-select --install`)
- Optional: [Ollama](https://ollama.com) for the chat panel (the app picks a supported local model)

## Build and install

```sh
cd desktop
npm install
npm run tauri build -- --bundles app
cp -R "src-tauri/target/release/bundle/macos/Terraria-companion.app" /Applications/
open "/Applications/Terraria-companion.app"
```

The first build takes several minutes. The app runs from the menu bar (no Dock icon).

On first launch macOS may ask for permissions, depending on the features you use:

- **Accessibility**: playing in the background world, and voice-input shortcuts
- **Microphone** and **Speech Recognition**: push-to-talk questions (you speaking to the app; the team never speaks back out loud)
- **Screen Recording**: only if you turn on "Ask about my screen" in chat

## Using it

- **Click** a team member to get their attention. **Drag** to move them, or throw them.
- **Double-click** a team member to open the menu (inventory, characters, settings).
- **Right-click** a team member for quick actions: ask a question, chat, study help, stay put and idle poses.
- The **menu bar icon** has the main options, including "Let the Team Play (Build a House)", which sends them into the background world.
- **Chat**: ask anything; the selected team member answers. You can also type requests such as "let's play chess" or "build me a house in Terraria".

## Development

```sh
cd desktop
npm test                         # front-end tests (Vitest)
(cd src-tauri && cargo test --lib)  # Rust tests
npm run tauri dev                # run with hot reload
```

`desktop/README.md` covers the architecture in detail.
