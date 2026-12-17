# OptiFine for Fabric Config

[![GitHub](https://img.shields.io/github/license/HungerNet/OFF-Config?style=for-the-badge&logo=github)](https://github.com/HungerNet/OFF-Config) [![GitHub issues](https://img.shields.io/github/issues-raw/HungerNet/OFF-Config?style=for-the-badge&logo=github)](https://github.com/HungerNet/OFF-Config/issues)
<!-- [![Discord](https://img.shields.io/discord/1134045695020642334?style=for-the-badge&logo=discord&label=Discord)](https://discord.gg/) -->


OptiFine for Fabric Config lets modpack authors put optional mods on an in-game settings page. For example, a pack can offer one switch for a minimap and its full-screen map. Players choose which mods to load and restart Minecraft to apply their choices. It supports Fabric, Forge and NeoForge.

This fork is based on [Mod Sets by SettingDust](https://github.com/SettingDust/ModSets), distributed under Apache License 2.0. Upstream history and required source/template notices are retained.

## Supported versions

| Minecraft | Fabric | Forge | NeoForge |
| --- | --- | --- | --- |
| 1.20.1 | ✓ | ✓ | — |
| 1.21.1 | ✓ | — | ✓ |
| 26.1.2 | ✓ | — | ✓ |
| 26.2.x | ✓ | — | ✓ |
| 26.3.x | ✓ | — | ✓ |
| 26.4.x | ✓ | — | ✓ |

The 26.x adapters allow later 26.x releases to load, starting at 26.1 and excluding 27. This does not establish compatibility with unlisted versions.

## Choosing mods in a pack

1. Open the OptiFine for Fabric Config screen. On Fabric, select **OptiFine for Fabric Config** in Mod Menu and open its settings.
2. Open the page for the feature you want to change. Turn a feature on or off, or select one of the alternatives your pack offers.
3. Open **Changes** to review or undo edits on this page. Save to apply them, or choose **Done** to save pending changes across tabs.
4. Restart Minecraft. OptiFine for Fabric Config records disabled mod IDs and service targets in `config/off_config/disabled_mods.json` and skips them on the next launch.

When upgrading an existing installation, the old `config/mod_sets/` folder is moved to `config/off_config/` automatically if the new folder does not already exist.


## Modpack setup

Each JSON file directly inside `config/off_config/rules/` creates a settings page. A rule on that page can target a single mod by its mod ID, all the mods in a subfolder of `mods/` by the folder name, or a set you name yourself. A named set takes precedence if its name matches a mod ID or folder name.

### Early services in subfolders (Forge and NeoForge)

Mod Sets discovers mod locators, dependency locators and NeoForge mod file readers in JARs directly inside non-hidden subfolders such as `mods/rendering/`. Forge and NeoForge on ModLauncher also support `ITransformationService`. On NeoForge 1.21.1, Preloading Tricks can run `GraphicsBootstrapper` providers before the window opens, even if the JAR declares no other service. No file list is required.

Package ordinary mods inside a service JAR using JarJar. The loader discovers the nested mods from the enabled service JAR, not by loading the outer JAR as an ordinary mod. Disabling the service excludes that source of nested mods.

To disable a service, copy the exact `module:` target from the startup log. Use it as a toggle target or include it alongside mod IDs in `modsets.json`:

```json
{
  "rendering": {
    "mods": ["example", "module:com.example.bootstrap"]
  }
}
```

Turn the switch off, save and restart. Mod Sets skips the whole matching service JAR, not just one provider. Disabling a mod ID alone does not stop its service. If the module name comes from the filename, check the log again after renaming or updating the JAR.

This does not affect JARs directly in `mods/` or services added independently by other loaders. NeoForge 26.x uses native FML discovery; a ModLauncher transformation or graphics bootstrap declaration alone does not qualify a JAR as an early service there.

### FancyMenu (optional)

Use `off_config` as the screen identifier to open the first available tab. To open a specific page, use its configuration key: for example, `config/off_config/rules/navigation.json` maps to `off_config.rules/navigation`. Restart after adding new page files so FancyMenu can register their identifiers.

FancyMenu 3.9.7 and later can supply a parent screen. Older versions with the Supplier API return to the screen that was active when the page opened.

### A map switch

Suppose your pack includes Xaero’s Minimap and Xaero’s World Map, and you want players to switch both together. Define a set called `maps` in `config/off_config/modsets.json` using the IDs of the installed mods.

```json
{
  "maps": {
    "text": "Maps",
    "mods": ["xaerominimap", "xaeroworldmap"]
  }
}
```

Then create `config/off_config/rules/navigation.json`. The page title comes from `text`, and each item in `entries` adds a control or a line of text to that page.

```json
{
  "text": "Navigation",
  "entries": [
    {
      "type": "toggle",
      "text": "Minimap and world map",
      "description": "Load both maps on your next launch.",
      "target": "maps"
    }
  ]
}
```

Players can now turn both mods on or off from the **Navigation** page. For a switch that controls just one mod, put its mod ID directly in `target`.

For a page with compass switches and a choice of block tooltip mods, use [the full navigation example](example_rules.json) as your `config/off_config/rules/navigation.json`. It uses the `maps` set defined above. Change the other targets to match the mods in your pack.

### Rule entries

| Type | What players see | Fields |
| --- | --- | --- |
| `label` | A line of explanatory text. | `text` |
| `toggle` | One switch for a mod or set. | `target` |
| `choice` | A selector that enables the selected mods and disables only those exclusive to unselected options. | `targets` |
| `mod_set_group` | A group of switches for the listed targets. | `targets`, `collapsed`, `showMods` |
| `config_group` | A collapsible section containing other entries. | `entries`, `collapsed` |

Each entry has `text` and can include a `description`. Both fields accept plain strings or Minecraft text components, such as `{"text": "Navigation", "color": "green"}`.

A `choice` can offer `sodium`, `vectors`, and a named set `sodium-vectors` containing both. Selecting the set enables both mods; selecting `sodium` enables only Sodium. Options can share mods, but two options with exactly the same mod IDs cannot be distinguished.

[JSON schema for editors](rules.schema.json)

![Example of an OptiFine for Fabric Config rule page](https://github.com/HungerNet/OFF-Config/raw/main/img_1.png)

### Editing and distributing a pack

Developer mode and edit mode are enabled by default. In edit mode, expand an entry to change its title, description or targets. Saving writes your edits back to that page’s rule file.

Before distributing the pack, open **Common** and turn off edit mode so players get working switches and selectors. Turn off developer mode to hide the Common settings page. Player selections are saved separately from your rules.

## Upgrading YACL rules

If your rules are in `config/modsets/rules/`, back up that folder and copy its JSON files into `config/off_config/rules/`. Compare any files with matching names before copying.

When OptiFine for Fabric Config loads a supported legacy rule file from the new folder, it saves the original beside it as `<filename>.bak`, converts the rules and writes the file after validation. It keeps any existing backup.

Inspired by [ThatOrThis](https://github.com/EZForever/ThatOrThis).

## Updating from upstream

The implementation keeps upstream Java package and class names; the fork-specific changes are concentrated in mod metadata, resource IDs, documentation and GitHub workflows. Commit rebranding changes separately from feature work where practical, so future updates are easier to review.

Add the original repository as an upstream remote once, then merge its main branch when you want updates:

```sh
git remote add upstream https://github.com/SettingDust/ModSets.git
git fetch upstream
git switch main
git merge upstream/main
```

If upstream changes a file that carries rebranding, resolve the merge by keeping this fork's `off_config` mod ID, display name, logo path, GitHub Release workflow and config-directory migration. Then build and test before pushing the merge to this fork.
