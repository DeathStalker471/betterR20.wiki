### **Better20 Script Installation Guide**

The `better20 script` has been updated and no longer requires the [VTTES](https://justas-d.github.io/roll20-enhancement-suite/) browser extension, which is not currently in active development.

#### **Installation Steps**

1.  **Install Tampermonkey:** Before installing the `better20` script, you must have the `Tampermonkey` extension for your browser:
    *   **Chrome:** [Install Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
    *   **Firefox:** [Install Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/)

2.  **Enable User Scripts (Chrome Only):** If you are using Chrome, you need to enable the "Allow User Scripts" settings, which are required for user scripts to function correctly.
    *   Right-click the Tampermonkey extension icon and select "Manage Extension".
    *   In the extension details, locate and enable Allow User Scripts.
    *   For more details, you can refer to the [Tampermonkey FAQ](https://www.tampermonkey.net/faq.php?locale=en#Q209).

3.  **Install the Better20 Script:** Once Tampermonkey is set up, select the script version that corresponds to the ruleset you are using:
    *   **2014 Ruleset:** [Install Script](https://raw.githubusercontent.com/DeathStalker471/betterR20/refs/heads/dev-beta-death/dist/betteR20-5et2014.user.js)
    *   **2024 Ruleset:** [Install Script](https://raw.githubusercontent.com/DeathStalker471/betterR20/refs/heads/dev-beta-death/dist/betteR20-5etools.user.js)

**Important:** You can have multiple scripts installed, but only one can be active at a time.

#### **Compatibility**

Regardless of the ruleset you choose, the `better20` script is **only** compatible with the [*D&D 5E by Roll20 sheet*](https://wiki.roll20.net/images/f/f0/5E_OGL_Sheet_Core_v2.6.png). It is important to note that Better20 functions independently from Roll20's Charactermancer; you will need to edit your character sheets manually.

**Note:** The only differences between the 2014 and 2024 scripts is that the 2024 script contains the 2024 content. It still only currently works with the 2014 sheet.
---

### **Jumpgate (Experimental)**

The standard `better20` scripts and the original `VTTES` extension **will not work** in Jumpgate games. The following are experimental tools that may work in Jumpgate.

#### **VTTES Fork for Jumpgate**
For those who wish to use VTTES, an experimental fork with potential Jumpgate compatibility is available.
*   **VTTES Jumpgate Fork:** [Install from GitHub](https://github.com/DeathStalker471/roll20-enhancement-suite)

#### **Better20 Scripts for Jumpgate**
These are experimental versions of the `better20` script with reduced functionality that **may** work in Jumpgate:

*   **Jumpgate 2014:** [Install Script](https://github.com/DeathStalker471/betterR20/releases/latest/download/betteR20-5et2014.user.js)
*   **Jumpgate 2024:** [Install Script](https://github.com/DeathStalker471/betterR20/releases/latest/download/betteR20-5etools.user.js)

**Note:** The Jumpgate versions may display an error message but could still be functional.

#### **Charactermancer Builder (addon)**
This is an experimental script which build 5etools data into the Charactermancer, it works with 2024 sheets in Jumpgate:

*   **2024:** [Install Script](https://github.com/DeathStalker471/betterR20/releases/latest/download/betteR20-charactermancer.user.js)

---

### **Reporting Issues**

If you encounter a bug with the Better20 scripts, please use the following template to report it in the `#better20` channel. This will help us diagnose the problem more effectively.

```
**ISSUE**: 
A brief summary of the issue.

**STEPS**: 
Provide detailed and reliable reproduction steps that consistently generate the issue.

**BROWSER**: 
Specify the browser and its version you are using (e.g., Chrome Version 128.0.6613.84, Firefox 129.0).

**EXTENSION(S)**: 
List all browser extensions you have active when the error occurs.

**CONSOLE**: 
Attach screenshots of any error messages from the browser's console. You can typically open the console by pressing F12 and navigating to the "Console" tab.
```