# Hogwarts Legacy – Community Modding Toolkit

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-db2777?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-9333ea?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-7c3aed?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-dc2626?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-65a30d?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
</div>

---

## Overview

Welcome to the **Hogwarts Legacy – Community Modding Toolkit** repository. This project provides a comprehensive, open‑source framework that enables fans, modders, and developers to safely extend, customize, and enrich the *Hogwarts Legacy* experience on PC. By abstracting low‑level interactions into well‑documented, high‑level APIs, the toolkit empowers creators to focus on storytelling, gameplay mechanics, visual enhancements, and accessibility improvements without needing to reverse‑engineer the core game binary.

The repository is deliberately structured for clarity and maintainability. All source files are written in modern C++ (C++20) and Lua, with optional Python scripts for asset pipelines. Extensive documentation, sample projects, and automated tests accompany the code base, ensuring that newcomers can get up and running quickly while seasoned modders can dive straight into advanced customisation.

> **Note:** This toolkit respects the intellectual property of the original developers. It does not contain any proprietary game assets, nor does it modify the game executable. All modifications are performed at runtime through officially supported extension points, ensuring compliance with the game's End‑User License Agreement (EULA).

---

## Key Features

- **Modular Architecture** – A plug‑in system based on dynamically loaded modules (`.dll` / `.so`) that isolates each mod from the others, preventing crashes caused by conflicting changes.
- **High‑Level Scripting API** – A robust Lua binding layer exposing game objects (spells, NPCs, quests, items, UI widgets) with type‑safe wrappers, enabling rapid prototyping without recompiling native code.
- **Asset Pipeline Tools** – Python utilities for converting common asset formats (FBX, PNG, OGG) into the proprietary bundles used by the game, complete with checksum verification and versioning.
- **Live Reload** – Changes to Lua scripts or asset bundles can be reloaded on‑the‑fly while the game is running, dramatically reducing iteration time for designers.
- **Event‑Driven System** – Subscribe to over 200 pre‑defined game events (e.g., `OnSpellCast`, `OnQuestStarted`, `OnPlayerEnterArea`) or define custom events that other mods can listen to.
- **Configuration Management** – A hierarchical JSON‑based configuration system that supports per‑mod settings, user overrides, and profile switching.
- **Debug Console & Logger** – Integrated console with command history, auto‑completion, and colour‑coded logging (info, warning, error) that can be toggled at runtime.
- **Cross‑Platform Compatibility** – Tested on Windows 10/11 (x64) and Linux (Steam Deck). Build scripts automatically detect the host OS and configure the appropriate toolchain.
- **Automated Testing Suite** – Unit tests (GoogleTest) for core utilities, integration tests for the Lua API, and CI pipelines that verify binary compatibility on each push.
- **Extensive Documentation** – Markdown‑based developer guides, API reference generated with Doxygen, and a collection of ready‑to‑use example mods covering a wide range of use‑cases.

---

## Configuration

The toolkit stores all configuration files in the user’s local app data directory under `HogwartsLegacyModToolkit/`. The primary configuration file is `toolkit_config.json`. Below is a minimal example with explanations for each field:

```json
{
 "logLevel": "Info", // Options: Trace, Debug, Info, Warn, Error, Fatal
 "enableLiveReload": true, // Toggle live reload of Lua scripts and assets
 "modSearchPaths": [ // Directories where the toolkit will look for .dll/.so mods
    "C:/Games/HogwartsLegacy/Mods",
    "%USERPROFILE%/Documents/HogwartsLegacy/CustomMods"
 ],
 "lua": {
    "maxMemoryMB": 256,                   // Upper bound for Lua VM memory usage
    "sandboxEnabled": true,               // Prevents mods from accessing the OS file system
    "allowedLibraries": [ "math", "string", "table" ] // Whitelisted Lua stdlibs
 },
 "assetPipeline": {
    "textureCompression": "BC7",          // Options: BC1, BC3, BC5, BC7, ASTC
    "audioFormat": "OGG_VORBIS",          // Options: WAV, OGG_VORBIS, FLAC
    "fbxImportScale": 0.01                // Scale factor applied when importing FBX models
 }
}
```

### Editing the Configuration

1. Locate the configuration folder:
 - **Windows:** `%APPDATA%\HogwartsLegacyModToolkit\`
 - **Linux:** `~/.config/HogwartsLegacyModToolkit/`

2. Open `toolkit_config.json` in a text editor of your choice.

3. Modify the desired fields. The JSON schema is validated on startup; any syntax error will be reported in the debug console.

4. Save the file and restart the toolkit (or use the `reload_config` console command for an immediate effect).

### Per‑Mod Configuration

Each mod may ship its own `mod_config.json` placed in the root of its directory. The toolkit automatically merges these settings with the global configuration, giving precedence to the per‑mod file. Example:

```json
{
 "modName": "MysticArtifacts",
 "enabled": true,
 "settings": {
    "artifactSpawnRate": 0.15,
    "glowIntensity": 2.5
 }
}
```

---

## Usage Steps

Below is a step‑by‑step guide to get a basic “Hello World” mod up and running. The process is identical for more complex projects; you only need to replace the sample code with your own logic.

### 1. Prerequisites

| Requirement | Minimum Version | How to Install |
|-------------|----------------|----------------|
| Git | Any | `git clone https://github.com/yourorg/Hogwarts-Legacy.git` |
| CMake | 3.20+ | Download from https://cmake.org/download |
| Visual Studio 2022 (Windows) **or** GCC 12 (Linux) | N/A | Follow the official installer instructions |
| Lua 5.4 development headers | N/A | `vcpkg install lua:x64-windows` (Windows) or `sudo apt-get install liblua5.4-dev` (Linux) |
| Python 3.10+ (optional, for asset pipeline) | N/A | `python -m pip install -r scripts/requirements.txt` |

### 2. Clone the Repository

```bash
git clone https://github.com/yourorg/Hogwarts-Legacy.git
cd Hogwarts-Legacy
```

### 3. Build the Toolkit

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build . --config Release
```

The build process produces the following artifacts:

- `libHogwartsLegacyToolkit.dll` (Windows) / `libHogwartsLegacyToolkit.so` (Linux) – the core runtime library.
- `hogwarts_mod_tool.exe` – a small launcher that injects the toolkit into the running game process.
- `examples/HelloWorld/` – a sample mod project ready for compilation.

### 4. Create Your First Mod

1. Copy the `examples/HelloWorld` folder to a new location, e.g., `MyMods/SpellEnhancer`.
2. Open `SpellEnhancer/CMakeLists.txt` and change the `PROJECT_NAME` to `SpellEnhancer`.
3. Edit `src/main.cpp` (or `src/main.lua` if you prefer pure Lua) to implement your feature.

**Sample Lua script (`src/main.lua`):**

```lua
-- SpellEnhancer – increases the damage of Fireball by 20%
function on_spell_cast(event)
    if event.spell.id == "spell_fireball" then
        local original = event.spell.damage
        event.spell.damage = original * 1.20
        Toolkit:LogInfo(string.format("Fireball damage increased from %d to %d", original, event.spell.damage))
    end
end

Toolkit:RegisterEvent("OnSpellCast", on_spell_cast)
```

4. Build the mod:

```bash
cd MyMods/SpellEnhancer
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build . --config Release
```

The compiled module (`SpellEnhancer.dll` / `SpellEnhancer.so`) will appear in the `build` directory.

### 5. Install the Mod

1. Copy the compiled module into one of the directories listed in `toolkit_config.json` under `modSearchPaths`.
2. Launch *Hogwarts Legacy* normally.
3. Run `hogwarts_mod_tool.exe`. The launcher will attach to the game process, load the toolkit, and automatically discover your mod.

You should see a message in the in‑game debug console:

```
[Info] SpellEnhancer loaded successfully.
```

### 6. Verify the Changes

Enter a duel or locate a Fireball‑casting enemy. Cast the spell and observe the increased damage values reported in the console.

---
