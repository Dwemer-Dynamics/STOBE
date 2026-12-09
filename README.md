<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/stobe-title-dark.png">
    <img src="assets/readme/stobe-title-light.png" alt="STOBE" height="96">
  </picture>
</p>

<p align="center"><b>AI Framework for Kenshi.</b></p>

<p align="center">
  <a href="https://github.com/Dwemer-Dynamics/STOBE/releases/latest"><img src="https://img.shields.io/github/v/release/Dwemer-Dynamics/STOBE?style=for-the-badge&label=Download%20Stobe&color=d98f40" alt="Download Stobe"></a>
  <a href="https://www.nexusmods.com/kenshi/mods/1891?tab=files"><img src="https://img.shields.io/badge/Nexus%20Mods-Stobe-555?style=for-the-badge" alt="Stobe on Nexus Mods"></a>
  <a href="https://dwemerdynamics.com/stobe/installation.html"><img src="https://img.shields.io/badge/Install%20guide-dwemerdynamics.com-555?style=for-the-badge" alt="Install guide"></a>
  <a href="https://discord.gg/NDn9qud2ug"><img src="https://img.shields.io/badge/Discord-Join-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://www.patreon.com/DwemerDynamics"><img src="https://img.shields.io/badge/Patreon-Support-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="Patreon"></a>
</p>

<p align="center">
  <a href="https://github.com/Dwemer-Dynamics/DwemerDistro-Launcher/releases/latest"><img src="assets/readme/download-dwemerdistro.png" alt="Download DwemerDistro" width="440"></a>
</p>

## What is Stobe?

Most AI mods give NPCs a chat window. Stobe gives Kenshi a full AI stack. DwemerDistro installs and runs it on your PC: an AI server, a database for long-term memory, voices, speech recognition and a web dashboard. You set it up once and update it with one click.

- **Talk to anyone.** Type or speak to any NPC. They reply in character, in speech bubbles and in their own voice.
- **NPCs act, not just talk.** Conversations turn into actions: they follow you, join your squad, trade, hand over items or cats, move or attack.
- **They remember everything.** Every NPC builds long-term memories, relationships and grudges, which are summarised over time so nothing is lost.
- **A world that knows itself.** NPCs know the lore, their faction, their town and what is happening around them.
- **Scenes, not just replies.** Squads talk among themselves, the Director plays out group scenes and an optional narrator sets the tone.
- **Saves that follow you.** Stobe's data switches with your Kenshi save, so each playthrough keeps its own story.
- **Cloud or fully local.** Use OpenRouter and other cloud services, or run models, voices and speech recognition on your own GPU. Clone voices for your characters.
- **Make it yours.** Edit NPC biographies, prompts, actions and voices from the dashboard. Modders can extend Stobe with addons.

## Get started

You need Kenshi on Windows.

1. **Install [DwemerDistro](https://github.com/Dwemer-Dynamics/DwemerDistro-Launcher/releases/latest).** It runs the Stobe server. Follow the [install guide](https://dwemerdynamics.com/stobe/installation.html) or the [video guide](https://www.youtube.com/watch?v=vfhvblyOvqU).
2. **Set up your AI.** In the dashboard **Quickstart**, paste an [OpenRouter](https://openrouter.ai/) key, pick a voice and click **Save**.
3. **Install the required mods:** [RE_Kenshi](https://www.nexusmods.com/kenshi/mods/847) and [KenshiLib](https://github.com/KenshiReclaimer/KenshiLib/releases).
4. **Install Stobe.** Download the [latest release](https://github.com/Dwemer-Dynamics/STOBE/releases/latest) or get it from [Nexus Mods](https://www.nexusmods.com/kenshi/mods/1891?tab=files), then install it with your mod manager.
5. **Play.** Start DwemerDistro, then launch **RE_Kenshi** (not regular Kenshi). No new game needed.

## Help

- [FAQ](https://dwemerdynamics.com/stobe/faq.html)
- [Log files and debugging](https://dwemerdynamics.com/stobe/log-files-and-debugging.html)
- [Linux setup](https://dwemerdynamics.com/stobe/linux-setup-guide.html) and [remote hosting](https://dwemerdynamics.com/stobe/remote-hosting-guide.html)
- Still stuck? Ask in [Discord](https://discord.gg/NDn9qud2ug).

<details>
<summary><b>For developers</b></summary>

This is the Kenshi DLL mod for Stobe AI Framework. It talks to [StobeServer](https://github.com/Dwemer-Dynamics/StobeServer).

### Build and agent guidance

For AI assistants and coding agents, start with [AGENTS.md](AGENTS.md). See the [build guide](mod/docs/Stobe/building.md) for standalone CMake commands and the distinction between public files and the optional monorepo wrapper. The canonical guides ship under [mod/docs/Stobe](mod/docs/Stobe/AGENTS.md).

### Runtime Flow

1. RE_Kenshi loads `Stobe.dll`.
2. Stobe captures gameplay context and chat events.
3. Stobe sends HTTP requests to `StobeServer`.
4. Stobe receives streamed dialogue/action lines and applies them in-game.
5. Optional TTS audio is fetched and played while speech bubbles stay in sync.

### Configuration (Update-Safe)

Stobe uses layered INI config under `Kenshi\\mods\\Stobe\\`:

- `Stobe.ini`: baseline defaults shipped with the mod and safe to overwrite on update.
- `StobeCustom.ini`: user/runtime overrides persisted across updates.

Load and save behavior:

- Load order is `Stobe.ini` first, then `StobeCustom.ini` overrides.
- Runtime/UI saves write to `StobeCustom.ini` only.
- On first run, if `StobeCustom.ini` does not exist, Stobe seeds it from `Stobe.ini` (or creates a minimal `[Settings]` file).
- `ServerHost`/`ServerPort` can be overridden in the INI to point Stobe at a different machine; local defaults continue to use launcher discovery/fallback.

This preserves user settings while still allowing newly added defaults to flow in from updated `Stobe.ini`.

### Dependencies

- [RE_Kenshi](https://github.com/BFrizzleFoShizzle/RE_Kenshi)
- [KenshiLib](https://github.com/BFrizzleFoShizzle/KenshiLib)
- [nlohmann/json](https://github.com/nlohmann/json)

### PR Submissions

Building AI systems is complex, and changes can unintentionally affect other connected systems. Before opening a pull request, follow the repository PR template and make sure the change has been discussed with either `RANGROO` or `tyler.maister` in Discord. When adding new features, prefer making them optional or toggleable where practical.

</details>

## License

See [LICENSE](LICENSE).

<p align="center"><a href="https://dwemerdynamics.com"><sub>A Dwemer Dynamics project</sub></a></p>
