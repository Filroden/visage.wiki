# How to Use Visage

**Visage** makes it easy to switch a token's appearance, name, and mechanical state on the fly. Here’s how to set it up and use it.

## On this page
* [1. Configuring Visages](#1-configuring-visages)
* [2. Selecting a Visage](#2-selecting-a-visage)
* [3. Restoring the Default](#3-restoring-the-default)
* [4. Deleting Visage Data](#4-deleting-visage-data)

---

## 1. Configuring Visages

Before you can switch **Visages**, you need to define them for a token. These **Visages** are stored on the actor and are available to all tokens of that actor.

### Open Visage Configuration
You can access the configuration window in three ways:

1. **From the Actor Sidebar**: Right-click any actor in the sidebar and click the Visage option.
   <div align="left"><img src="https://raw.githubusercontent.com/Filroden/visage/main/images/actor-mode-sidebar.png" alt="Right-click menu on actors in the sidebar" width="200"></div>

2. **From the Actor Sheet**: Open any Actor Sheet. Depending on the system, Visage can either be accessed via the window header (top bar), or from within the context menu (the "hamburger" icon).
   <div align="left"><img src="https://raw.githubusercontent.com/Filroden/visage/main/images/actor-mode-appv1.png" alt="Right-click menu on actors in the sidebar" width="200">
   <br><br>
   <img src="https://raw.githubusercontent.com/Filroden/visage/main/images/actor-mode-appv2.png" alt="Right-click menu on actors in the sidebar" width="200"></div>

3. **From a Token**: Right-click on a token and choose the **Visage** icon in the Token HUD (a "switch account" symbol) to open the **Visage Selector HUD**. In the top right corner, click the settings ("cog") icon in the top right.
   <div align="left"><img src="https://raw.githubusercontent.com/Filroden/visage/main/images/selector_hud.png" alt="Visage Selector HUD showing Visage icon in the token HUD" width="200"></div>

> **Tip:** Opening Visage from the Actor (the sidebar or sheet) allows you to configure Visages using the Prototype Token as your baseline. Opening Visage from the Token allows you to configure Visages using that Token's default settings.

### Review Visage Defaults
The **Visage Configuration** window displays the default name and image path.
* **Token Mode**: Shows settings for the specific token selected.
* **Actor Mode**: Shows settings from the Actor's Prototype Token.

### Add Alternate Visages
Click the "**Add Visage**" button to create a new alternate form.

* **Name**: A name for the **Visage** (e.g., "Wolf Form"). Optional.
* **Image Path**: The path to the image file. Wildcards (`*`) are supported (e.g., `path/to/images/wolf_*.webp`). Optional.
* **Scale**: A percentage scale factor (e.g., `150%`). Default is `100%`.
* **Flip**: If ticked, the image will be flipped horizontally.
* **Disposition**: Override the token's disposition (Friendly, Neutral, Hostile, or Secret/Illusion).
* **Dynamic Ring**: Configure ring colors, background, and effects (Pulse, Wave, Invisibility).
* **Token Dimensions**: Change the actual width and height in grid spaces.

<div align="left"><img src="https://raw.githubusercontent.com/Filroden/visage/main/images/visage_configuration.png" alt="Visage Configuration window" width="500"></div>

## 2. Selecting a Visage

1.  **Open the Token HUD**: Click on a configured token.
2.  **Click the Visage Icon**: Click the "switch account" symbol.
3.  **Choose a Visage**: A grid appears showing available forms.
    * **Gold Star**: Indicates the Default Visage.
    * **Green Check**: Indicates the Active Visage.
    * **Blue Shuffle**: Indicates a wildcard image (click to re-roll).
4.  **Click to Switch**: The token instantly updates.

<div align="left"><img src="https://raw.githubusercontent.com/Filroden/visage/main/images/selector_hud.png" alt="Visage Selector HUD showing available Visages and their saved changes" height="500"></div>

## 3. Restoring the Default
To revert a token:
1. Open the **Visage Selector HUD**.
2. Click on the Default **Visage** (Gold Star icon).

## 4. Deleting Visage Data
For GMs, settings exist to remove all Visage-related data from tokens on a scene or globally. Use with caution.