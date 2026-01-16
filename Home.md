# Welcome to Visage

**Visage** is the ultimate token management tool for Foundry VTT. It allows players and GMs to instantly switch a token's appearance, disposition, size, scale, orientation, and Dynamic Token Ring configuration using a dedicated HUD. It works in any game system, supporting dynamic gameplay without requiring time-consuming manual edits in the core Token Configuration window.

**New in v2.0:** Visage features a **Non-Destructive Stack System**. You can layer partial overrides ("Masks") on top of identity swaps ("Visages"). For example, you can change a token's image to a *Bear* (Visage), then change its size to 2x2 (Mask) to show an "enlarge" effect. When you remove them, the token returns to its original state perfectly every time. You can also swap the Visage and any Masks will continue to apply to the new identity.

## Core Concepts

Visage separates visual changes into two distinct types to handle complex game scenarios:

### 1. The Visage (Local Identity)

**"Who am I?"**

Saved on the token's **Actor**, these represent alternate forms of a specific character. When applied, a Visage becomes the token's new "Base Identity." These are typically managed by players (for tokens they own) or by GMs for specific NPCs.

* **Examples:** A Druid's *Wild Shape*, a Changeling's personas, a Werewolf's hybrid form, or simply a character changing their outfit.

### 2. The Mask (Global Override)

**"What is affecting me?"**

Saved in the **World**, these create a library of potential effects for the GM to apply to any token. Masks act as layers on top of the current Visage, modifying specific fields (like the scale, the Ring Colour or just the Image) without overwriting the underlying character data.

* **Examples:**
  * **"Friendly":** Override the token's disposition to keep a BBEG's real feelings a secret.
  * **"Hidden":** Swaps the image to a "Shadow" or "Barrel" icon and change its disposition to "secret".
  * **"Enlarged":** Changes the token's image scale or token dimensions.

### 3. The Stack

Visage uses a non-destructive layering engine. You never truly "overwrite" your token's data; you simply pile layers on top of it.

The composition order is always:

1. **Original Token:** The default data set in the Core Token Configuration.
2. **Active Visage:** (Optional) Swaps the base identity for a specific local form.
3. **Active Masks:** Layers applied on top (e.g., *Invisibility*, *Rage*).

## Key Features

### The Selector HUD

Access the token's entire Visage library directly from the Token HUD to quickly apply new looks or manage existing masks.

* **Grid Layout:** Browse all available Visages visually.
* **Active Stack:** See exactly what Masks are active on the token.
* **Quick Revert:** Strip all disguises or revert specific layers with one click.

![Visage Selector HUD](https://github.com/Filroden/visage/blob/main/images/v2/visage_selector_hud.png?raw=true)

### The Visage Gallery & Mask Library

Manage your visual assets in a beautiful, card-based interface with a detailed search where you can filter by tags, categories, or name to find the right look instantly. The Gallery and Library have all the same UI features and are distinguished by their colour. Visages use a gold theme and Masks use a blue theme.

* **Visage Gallery:** Manage forms specific to a single Actor.
* **Mask Library:** Manage generic effects usable on any token. Includes **Drag-and-Drop** support to apply masks instantly.

![Visage Gallery](https://github.com/Filroden/visage/blob/main/images/v2/visage_gallery.png?raw=true)
![Mask Library](https://github.com/Filroden/visage/blob/main/images/v2/mask_library.png?raw=true)

Available actions for each Visage or Mask (some only available when you are in the Visage Gallery or the Mask Library):

* **Apply**: Apply the selected Mask or Visage to the token(s).
* **Edit**: Edit the Mask or Visage using the Editor.

And within the popup menu:

* **Duplicate (New in v2.4)**: Create a copy of an existing Mask or Visage.
* **Commit to Default (New in v2.1)**: Found a permanent new look? You can now swap a Visage to become the token's new "Default" state directly from the Gallery. Visage automatically creates a backup of the previous default appearance, so you never lose your history.
* **Promote Visage to the global Mask Library (New in v2.2)**: As a GM, do you like a particular look and want to use it on other tokens? Simply "Promote" (copy) it to the Mask Library.
* **Copy Mask to the local Visage Gallery of selected token(s) (New in v2.3)**: As a GM, you can also do the reverse, and transfer a Mask to the selected token(s)'s Visage Gallery.
* **Import/Export Visages and Masks (New in v2.3 and v2.4)**: Export your entire Mask Library so it can be transferred to another world or export them individually. Save one or all the Visages from one token so they can be added to others. Importing will prevent duplication of existing Masks or Visages if they share the same unique ID. When importing Masks or Visages created in earlier versions of the module, it will intelligently make any changes needed to the data to bring it up to date.
* **Delete**: Soft delete (send to Recycle Bin).

![Popout menu with more actions](https://github.com/Filroden/visage/blob/main/images/v2/more_actions.png?raw=true)

### The Editor with Live Preview

**Live Visualisation:** A preview of the token is shown in the Selector HUD, Gallery, Library and in the Editor so you can see a good approximation of how your Visages and Masks will look before you save or apply them (including Dynamic Ring effects and any subject textures applied). Some effects cannot be shown (such as changes to scale or dimensions) so all previews show full information on the changes included in the Visage or Mask.

* **Video Support:** Full support for `.webm` and `.mp4` animated tokens.
* **Wildcard Support:** Use standard "*" or "?" wildcards to find pick a random image each time you apply it (e.g., `creatures/*wolf-*.png`) to randomise the appearance every time it is applied.

![Mask Editor](https://github.com/Filroden/visage/blob/main/images/v2/mask_editor.png?raw=true)

![Live Previews](https://github.com/Filroden/visage/blob/main/images/v2/visage_animated_preview.gif?raw=true)

### Non-Destructive Editing

The module protects your data. If you open the core Token Configuration window while a Visage or Mask is active, the module intercepts the window to show you the **Original Token Data**. This prevents you from accidentally overwriting your original token's settings.

## Ideas for Use

* **Polymorph, Wild Shapes & Illusions:** One click to turn a PC into a T-Rex, a tabby cat or even a table or a tank. One click to turn them back.
* **Disguise Self:** Create a "Guard Disguise" Visage that changes the nameplate to "Town Guard" and swaps the image, fooling players. Or create different costumes to match the occasion. Or maybe set up poses, so you can show your character in a neutral stance or with weapons drawn.
* **Status Indicators:** Create a Mask that only changes the Dynamic Ring colour to show a status (e.g., Purple for "Charmed", Red for "Bloodied").
* **Narrative Reveals:** Change an NPC's disposition as players interact with them, visually reflecting their changing relationship.

## Next Steps

* Read [[Getting Started]] to install the module and create your first Visage.
* Check [[The Visage Selector HUD]] to learn how to control tokens during gameplay.
* Visit [[The Editor (Creating Visages and Masks)]] to learn about advanced configuration options.