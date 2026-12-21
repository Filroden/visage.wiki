The **Global** and **Local** **Visage Libraries** are the central management interfaces for all your Visages. Whether you are managing the many faces of a Changeling or a library of effects, the interfaces remain consistent, intuitive, and powerful.

## Two Modes, One Interface

The module uses colour-coding to help you instantly recognise which "Mode" you are working in:

### The Visage Local Library (🟡 Gold Theme)

Accessed from the HUD, from an actor's sheet header or by right-clicking an actor in the sidebar. Manage Visages specific to that token/actor.

![Visage Local Library](https://raw.githubusercontent.com/wiki/Filroden/visage/images/local_library.png)

### The Visage Global Library (🔵 Blue Theme)

Accessed via Scene Controls. Create Identities and Overlays usable by the GM on any token. Apply them to one or more selected tokens, or even **drag and drop** them onto tokens, to take immediate effect.

### The Token Manager

The Global Library has a **Token Manager**, opened with the **Manage tokens** button at the top right. It lists every token on the current scene, with its thumbnail, its name and a line saying what it is wearing: its identity (or *Own look*), how many overlays it has, and how many of those have an audience (shown in magenta). Type in the search box to find a token, or tick **Active Visages only** to hide tokens wearing nothing.

![Visage Global Library showing the Token Manager open](https://raw.githubusercontent.com/wiki/Filroden/visage/images/global_library_token_manager.png)

Each token's row has two buttons:

- **Ping this token** on the canvas.
- **Open this token's selector:** opens the token's [[The Visage Selector HUD|Selector HUD]] beside the row, where you can apply, reorder, hide and remove its Visages and change who sees them. Pin it to keep it open.

## Browsing & Filtering

The sidebar and the filter bar along the top provide powerful tools to help you organise and find your assets:

- **Search:** The box at the start of the filter bar filters items by **Name** or **Tag** as you type.
- **Categories:** Click a category name (e.g., "Disguises", "Dispositions") to view only items in that group.
- **Tags:** Tags appear as interactive pills on the cards and in the sidebar. Click a tag to filter by it. You can select multiple tags to refine your search (e.g., finding items tagged "Beast" and "Fire").
- **Quick Filters:** There are three quick filters in the top bar:
  - Public Visages: This filter is only active in the Global Library and shows the GM which Global Visages they are sharing with players (Visages with sharing set to "Public")
  - Locked and Hidden Visages: This filter is only active in the Local Library if viewed by the GM. It shows the GM all Local Visages that have restrictions applied (set to "Locked" or "Hidden").
  - Automated Visages: This filter is always available to all users and shows any Visage where an automation is configured (whether they are enabled or not).

**Narrow windows:** The Library works at any width. When there's no longer room for two columns of cards beside the sidebar (for example with the Token Manager open), the sidebar folds into a rail of icons: Library and Recycle Bin, New, **Categories** (a menu), Export and Import. Hover over an icon to see its name.

How much you use Categories and Tags is up to you. If you only have a small library they are not needed, but they become more and more powerful the bigger the library becomes.

## Managing Visages

### Creating Visages

- **Create New {Global/Local} Layer:** Click the **+** button in the sidebar to open the **Editor** and create a new Visage.

### Export and Import Library

- You can export the entire library and save the JSON file so it can be later imported. This is a great way to take backups, to add Visages from one token onto another, or to transfer Visages from one world to another.
- When you import, the module detects how old your export file is. If there has been any changes to the data model, it will migrate it to the new format.
- No Visage will be overwritten. The Import process detects if a Visage already exists with the same unique identifying number and will skip those.

### Visage Cards

Each card shows a live preview of the Visage, with the same marks as the tiles in the Selector HUD (the applied tick, the stacked edge of a random image, the nameplate, and the more changes, region, warning and automation icons). Hover over the art to see everything the Visage changes. See [[The Visage Selector HUD]].

For the GM, the icon at the start of the card's actions shows its sharing: **Public** or **Private** in the Global Library, and **Visible**, **Locked** or **Hidden** in a Local Library.

### Visage Card Actions

- **Apply:** Apply works differently depending if you are in the Global or Local Library:
  - In the Global Library, you must first select one or more tokens on the canvas. Clicking the Apply (play) icon applies the Visage to the selected token(s). You can also drag and drop the Visage card onto a token to apply it.
  - In a Local Library, clicking Apply applies it to its own token.
- **Choosing who sees an overlay:** The **Show overlays to** bar at the foot of the Library sets the audience for every overlay you apply from the Library while it is open, and resets when it closes. To choose an audience for one Visage only, right-click its Apply button or its art: **Show to** opens with its own **Apply** button. Set the audience **before** applying and nobody else glimpses the overlay. With no tokens selected, Show to lists the scene's tokens, so you can set the bar first. See [[Audiences]].
- **Edit:** Click the **Pencil** icon to open the Visage in the [[The Visage Editor|Editor]]. Changes to a Visage apply the next time it is applied, not to tokens already wearing it. Apply it again to update them.
- **More actions:** The kebab icon opens a menu of further actions (see below).

#### Visage Card Context Menu

![Visage Library popup context menu](https://raw.githubusercontent.com/wiki/Filroden/visage/images/visage_card_more_actions.png)

- **Apply as {Identity/Overlay}:** Apply the Visage as an Identity (if it is set up as an Overlay) or as an Overlay (if set up as an Identity), without changing it.
- **Make it an {overlay/identity}:** Switch the Visage's mode without opening the Editor.
- **Duplicate**: Create a copy of an existing Visage.
- **Copy Macro API:** Copy a formatted API command to your clipboard (complete with a human-readable comment), allowing you to trigger specific Visages from your own external scripts.

  Example:

  ```javascript
  game.modules.get("visage").api.apply(token.id, "rx4wAmJiS8KLAGZ7"); // Applies: "Burning Filroden"
  ```

- **Promote to Global Library**: As a GM, do you like a particular look one of your players has made and want to use it on other tokens? Simply "Promote" (copy) it to the Global Library.
- **Copy to Local Library of selected token(s)**: As a GM, you can also do the reverse, and transfer a Global Visage to the selected token(s)'s Local Library, giving that player the freedom to use it from their Selector HUD.
- **Export Visage**: Export the chosen Visage.
- **Make Default**: Found a permanent new look? You can now swap a Visage to become the token's new "Default" state directly from the Library. The module automatically creates a backup of the previous default appearance, so you never lose your history.
- **Delete**: Soft delete (send to Recycle Bin). Visage features a safety net for your data by sending the Visage to a Recycle Bin where it will be held for 30 days. You can access the Recycle Bin by switching tabs (Library / Recycle Bin). Inside the bin you can see any deleted Visages and either **Restore** or **Destroy** them.
