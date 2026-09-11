# Better20 Script Installation Guide

The `better20` script no longer requires the [VTTES](https://justas-d.github.io/roll20-enhancement-suite/) browser extension. Better20 can now run directly through Tampermonkey and supports modern Roll20 Jumpgate games.

## Installation

### 1. Install Tampermonkey

Before installing Better20, you must have the `Tampermonkey` browser extension installed:

- **Chrome:** [Install Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
- **Firefox:** [Install Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/)

### 2. Enable User Scripts — Chrome Only

Chrome requires an additional setting before Tampermonkey user scripts can run correctly.

1. Right-click the Tampermonkey extension icon.
2. Select **Manage Extension**.
3. Locate and enable **Allow User Scripts**.

For additional information, see the [Tampermonkey FAQ](https://www.tampermonkey.net/faq.php?locale=en#Q209).

### 3. Install Better20

Choose the Better20 version that corresponds to the content/ruleset you want to use:

- **2014:** [Install Better20 2014](https://github.com/DeathStalker471/betterR20/releases/latest/download/betteR20-5et2014.user.js)
- **2024:** [Install Better20 2024](https://github.com/DeathStalker471/betterR20/releases/latest/download/betteR20-5etools.user.js)

> **Important:** You may have multiple Better20 scripts installed in Tampermonkey, but **only one Better20 ruleset script should be enabled at a time**.

### 2014 vs. 2024

The two versions primarily differ in the game content they provide:

- **Better20 2014** contains content through the **2014 ruleset / 2014 Player's Handbook era**.
- **Better20 2024** contains the newer **2024 ruleset content as well as the currently supported/up-to-date 5etools content**.

Unlike older versions of Better20, the current builds support both the **2014 D&D 5E by Roll20 character sheet** and the newer **2024 D&D character sheet**, where supported.

---

## Charactermancer Support

Better20 also provides an optional Charactermancer addon for the **2024 Roll20 character sheet**.

The addon integrates 5etools data into Roll20's 2024 Charactermancer, allowing supported Better20 content to be selected and imported through the character-building interface.

- **2024 Charactermancer Addon:** [Install Script](https://github.com/DeathStalker471/betterR20/releases/latest/download/betteR20-charactermancer.user.js)

> **Important:** The Charactermancer addon requires the **current Better20 build** and **does not work with the Legacy Better20 scripts**.

---

## Compatibility

The current Better20 builds support Roll20's modern **Jumpgate** environment and work with both generations of Roll20's D&D 5E character sheets:

- **D&D 5E by Roll20 — 2014 sheet**
- **D&D 5E — 2024 sheet**

Functionality can differ depending on the sheet and ruleset being used.

The **2024 Charactermancer** can also be extended using the optional Better20 Charactermancer addon, which injects supported 5etools content into the character builder.

The older 2014-style character sheet continues to use Better20's traditional sheet-management and import functionality.

---

# Legacy Better20

The following Better20 versions are the older, pre-Jumpgate builds.

They remain available for users running compatible legacy Roll20 games, but they **do not support Jumpgate** and should not normally be used for new games.

- **Legacy 2014:** [Install Script](https://raw.githubusercontent.com/DeathStalker471/betterR20/refs/heads/dev-beta-death/dist/betteR20-5et2014.user.js)
- **Legacy 2024 Content:** [Install Script](https://raw.githubusercontent.com/DeathStalker471/betterR20/refs/heads/dev-beta-death/dist/betteR20-5etools.user.js)

The Legacy 2024-content script provides newer game content but still uses the older Better20 architecture and character-sheet integration.

> **Important:** The Better20 Charactermancer addon is **not compatible with the Legacy versions**.

---

## Optional VTTES Extension

Better20 no longer requires VTTES.

For users who still want VTTES functionality, a maintained fork with Jumpgate-related compatibility work is available:

- **VTTES Fork:** [Install from GitHub](https://github.com/DeathStalker471/roll20-enhancement-suite)

VTTES is separate from Better20 and is not required to install or use the current Better20 scripts.

---

# Reporting Issues

If you encounter a bug with Better20, please use the following template when reporting it in the `#better20` channel. Providing complete information makes reproducing and diagnosing issues significantly easier.

```text
**ISSUE**:
A brief summary of the issue.

**STEPS**:
Provide detailed and reliable reproduction steps that consistently generate the issue.

**BROWSER**:
Specify the browser and its version you are using
(e.g., Chrome Version 128.0.6613.84, Firefox 129.0).

**EXTENSION(S)**:
List all browser extensions you have active when the error occurs.

**CONSOLE**:
Attach screenshots of any relevant error messages from the browser's console.
You can typically open the console by pressing F12 and navigating to the
"Console" tab.
```

When reporting an issue, please also mention whether you are using:

- Better20 **2014 or 2024**
- The **current or Legacy** build
- The **2014 or 2024 Roll20 character sheet**
- The **Charactermancer addon**
- A **Jumpgate** or legacy Roll20 game