<div align="center">

<img src="media/ccu_logo.png" alt="Coordination Cloak Utility logo" width="200">

# <span style="color:#8b0941">C</span>oordination <span style="color:#8b0941">C</span>loak <span style="color:#8b0941">U</span>tility<span style="color:#8b0941">!</span>

### <span style="color:#e67e23">One click from your bags to the portal</span>

[![Release](https://img.shields.io/github/v/release/RGXMods/CoordinationCloakUtility?style=for-the-badge&logo=github&color=8b0941)](https://github.com/RGXMods/CoordinationCloakUtility/releases)
[![WoW Retail](https://img.shields.io/badge/WoW-Retail-148eff?style=for-the-badge&logo=worldofwarcraft&logoColor=white)](https://worldofwarcraft.blizzard.com/)
[![License](https://img.shields.io/github/license/RGXMods/CoordinationCloakUtility?style=for-the-badge&color=2dc26b)](LICENSE)

[![CurseForge](https://img.shields.io/badge/CurseForge-Download-f16436?style=flat-square&logo=curseforge&logoColor=white)](https://www.curseforge.com/wow/addons/rgx-coordination-cloak-utility)
[![Wago](https://img.shields.io/badge/Wago-Download-b96ad9?style=flat-square)](https://addons.wago.io/addons/coordinationcloakutility)
[![Discord](https://img.shields.io/badge/Discord-RealmGX-5865f2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/N7kdKAHVVF)

**[Features](#features) | [Installation](#installation) | [Commands](#commands) | [Supported Cloaks](#supported-cloaks) | [Compatibility](#compatibility) | [Support](#support)**

</div>

---

## <span style="color:#8b0941">What Is CCU?</span>

**CCU** automates the repetitive parts of using teleportation cloaks. It
finds a supported cloak in your bags, equips it, provides a secure use
button, and restores the cloak you were wearing after the teleport completes.

Use `/ccu` for the popup button, or click the movable minimap icon twice:
once to prepare and equip the cloak, again to activate it. The minimap flow
does not display the center-screen button.

## <span style="color:#8b0941">Features</span>

| | Feature | What it provides |
|---|---|---|
| | **Smart cloak detection** | Finds supported teleportation cloaks in your bags |
| | **Secure use button** | Uses the equipped back-slot cloak through a protected click action |
| | **Automatic restoration** | Remembers your original back-slot item and re-equips it after zoning |
| | **Combat safety** | Refuses protected gear changes while you are in combat |
| | **Cooldown awareness** | Reports cooldown state instead of trying an unavailable cloak |
| | **Item selection** | Chooses among usable supported cloaks when more than one is available |
| | **Minimap flow** | First click prepares the cloak, second click activates it |
| | **Persistent settings** | Remembers minimap position, visibility, and welcome state |
| | **Twelve client locales** | Native text for every supported WoW language, with English fallback |

## <span style="color:#8b0941">Commands</span>

```text
/ccu                  # Opens the cloak popup button
/ccu welcome          # Toggles the welcome message
/ccu icon on | off    # Shows or hides the minimap icon
/ccu help             # Lists available commands
```

Clicking the minimap icon twice performs the same prepare-and-use flow
without opening the popup. Left-drag moves the icon; Ctrl+Right-click hides it.

## <span style="color:#8b0941">Supported Cloaks</span>

| Cloak | Faction or source |
|---|---|
| [Cloak of Coordination](https://www.wowhead.com/item=65360) | Guild |
| [Wrap of Unity](https://www.wowhead.com/item=63206) | Alliance |
| [Shroud of Cooperation](https://www.wowhead.com/item=63352) | Horde |

The cloak's normal cooldown still applies. CCU does not bypass item cooldowns
or Blizzard's equipment restrictions.

## <span style="color:#8b0941">Compatibility and Requirements</span>

CCU supports **World of Warcraft Retail**. The interface value lives in
[`CoordinationCloakUtility.toc`](CoordinationCloakUtility.toc), which is the
source of truth as Retail clients update.

- [RGX-Framework](https://github.com/RGXMods/RGX-Framework) 2.7.17 or later is required for secure minimap item actions.
- CCU is not packaged for Classic clients.

## <span style="color:#8b0941">Installation</span>

1. Install CCU from [CurseForge](https://www.curseforge.com/wow/addons/rgx-coordination-cloak-utility), [Wago](https://addons.wago.io/addons/coordinationcloakutility), or [GitHub Releases](https://github.com/RGXMods/CoordinationCloakUtility/releases).
2. Install the required [RGX-Framework](https://github.com/RGXMods/RGX-Framework) dependency if your addon manager does not resolve it automatically.
3. Launch Retail and enable both addons in the AddOns menu.
4. Type `/ccu` with a supported cloak in your bags.

## <span style="color:#8b0941">Configuration</span>

The minimap icon position and visibility persist between sessions, and the
welcome message can be turned off after the first run. The popup button
appears wherever the framework's shared dialog surface is free, so it does
not cover your unit frames.

## <span style="color:#8b0941">Troubleshooting</span>

- **"No supported cloak"** — the cloak must be in your bags, not the bank, and must be one of the supported families.
- **Button does nothing** — a cloak on cooldown reports its remaining time instead of casting; wait for the cooldown.
- **Gear does not change** — protected slots cannot be swapped in combat. Leave combat and try again.
- **Original cloak not restored** — zoning can interrupt the restore step; re-equip your cloak manually once.

## <span style="color:#8b0941">Support</span>

- **Discord:** [RealmGX](https://discord.gg/N7kdKAHVVF)
- **Issues and source:** [GitHub](https://github.com/RGXMods/CoordinationCloakUtility)
- **Development:** [GitLab](https://gitlab.dicematrix.cloud/rgxmods/warcraft/CoordinationCloakUtility)

## <span style="color:#8b0941">License</span>

See [`LICENSE`](LICENSE).

---

<div align="center">

**Part of the [RealmGX](https://realmgx.com) community project.**

</div>
