These are the central management interfaces for all your visual assets. Whether you are managing the many faces of a Changeling or a library of effects, the interfaces remains consistent, intuitive, and powerful.

## 1. Two Modes, One Interface

The module uses colour-coding to help you instantly recognise which "Mode" you are working in:

### The Visage Gallery (Gold Theme)

* **Context:** Local (Specific Token/Actor)
* **Purpose:** Managing **Identities** (Visages) for a single character.
* **Access:** For Players and GMs: Via the Actor Sheet header, the Token HUD, or the Actor Sidebar context menu.
* **Data:** Saved directly on the Actor. If you delete the actor, these forms are gone.

![Visage Gallery](https://github.com/Filroden/visage/blob/main/images/v2/visage_gallery.png?raw=true)

### The Mask Library (Blue Theme)

* **Context:** Global (World)
* **Purpose:** Managing **Overrides** (Masks) available to the entire game.
* **Access:** For GMs only: Via the **Visage Library** tool in the Scene Controls (Token Layer).
* **Data:** Saved in the World Settings. These persist forever and can be applied to any token.

![Mask Library](https://github.com/Filroden/visage/blob/main/images/v2/mask_library.png?raw=true)

## 2. Browsing & Filtering

The sidebar and top bar provides powerful tools to help you organise and find your assets:

* **Search Bar:** Filters items by **Name** or **Tag**. This is a real-time filter that updates as you type.
* **Categories:** Click a category name (e.g., "Disguises", "Dispositions") to view only items in that group.
* **Tags:** Tags appear as interactive pills on the cards and in the sidebar. Click a tag to filter by it. You can select multiple tags to refine your search (e.g., finding items tagged "Beast" AND "Fire").

How much you use Categories and Tags is up to you. If you only have a small gallery or library they are not needed, but they become more and more powerful the bigger the gallery or library becomes.

![Tags](https://github.com/Filroden/visage/blob/main/images/v2/tags.png?raw=true)

## 3. Managing Items

### Creating & Editing

* **Create New:** Click the **+** button in the sidebar to open the **Editor** and create a new entry.
* **Edit:** For existing Visages and Masks, click the **Pencil** icon on any card to modify it. Note that changes to either Visages or Masks update immediately for future applications, but do not retroactively change tokens that already have the visage or mask applied. If you want the changes to take effect you will need to apply them again.

### Deleting & The Recycle Bin

Visage features a safety net for your data:

1. **Soft Delete:** Clicking the **Trash** icon on a card does not destroy it immediately. It moves the item to the **Bin**.
2. **The Bin:** Click the **Bin Tab** (Trash Icon) in the sidebar to view deleted items.
   * **Restore:** Click the **Restore** icon to move the item back to your active library.
   * **Destroy:** Click the **Ban/Destroy** icon to permanently delete the data. *Warning: This cannot be undone.*

## 4. Applying Masks (Library)

The **Mask Library** (Blue) offers unique ways to apply effects to tokens quickly:

### Drag and Drop

You can drag a card directly from the Library window and drop it onto any token on the canvas. The effect will be applied instantly.

### Multi-Select Application

1. Select one or more tokens on the canvas using the Foundry's normal selection tools.
2. Click the **Apply** (Tick) button on a card in the Library.
3. The effect is applied to **all selected tokens** simultaneously.

## 5. Swapping Visages (Gallery)

In the **Visage Gallery** (Gold), clicking the **Play/Activate** button on a card performs an **Identity Swap**, just like selecting it in the Visage Selector HUD.

* It replaces the token's base appearance with the selected form.
* It **preserves** any Global Masks currently active on the token (e.g., if you are "Invisible" and swap from Human to Wolf, you become an "Invisible Wolf").

## 6. Commit Visage to Default

In the **Visage Gallery** (Gold), clicking the **Swap** button on a card swaps a Visage to become the token's new "Default" state automatically creating a backup of the previous default appearance and applying the "Backup" tag for easy filtering.