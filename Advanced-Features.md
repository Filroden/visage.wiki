Visage includes several powerful features designed for power users, world builders, and macro scripters. This page details how to get the most out of these tools.

## 1. Wildcard Images

Visage fully supports wildcard file paths, allowing you to create a single Visage or Mask that randomises its appearance every time it is applied.

### How it Works

Instead of selecting a specific file (e.g., `cultist_01.png`), you can use special characters in the file path to select from a group of files.

* **`*` (Asterisk):** Matches any sequence of characters.
  * *Example:* `tokens/cultists/*.png` will pick a random png file from that folder.
  * *Example:* `tokens/guards/human_male_*.webp` will only pick files starting with "human_male_".

* **`?` (Question Mark):** Matches any single character.
  * *Example:* `tokens/dragon_color_?.png` will match `dragon_color_1.png` but not `dragon_color_10.png`.

### Usage

1. Open the **Editor** for a Visage.
2. In the **Image Path** field, manually type your wildcard path or use the filepicker to select one that closely matches what you want and then edit it in the field.
3. The **Live Preview** will immediately select a random image to show you it is working.
4. **Save.** Now, every time you apply this Visage to a token, Visage will roll on the wildcard table and pick a new image.

*Note: Visage also supports S3 bucket wildcards if you host your assets externally.*

## 2. Animated Tokens (Video)

Visage natively supports animated token art. You can use video files in the **Image Path** field just like static images.

* **Supported Formats:** `.webm`, `.mp4`
  * **Behaviour:** Video tokens automatically loop, play without sound (muted), and autoplay.
  * **Preview:** The Editor and Gallery will display the animation live, so you can check for seamless looping before saving.

## 3. Ghost Edit Protection

One of the dangers of using cosmetic modules is accidentally overwriting your "real" token data. Visage includes a safety feature called **Ghost Edit Protection**.

If you open the core Foundry **Token Configuration** window (by double-clicking a token) while a Visage or Mask is active:

1. Visage intercepts the window.
2. It temporarily swaps the data back to show you the **Original Token** (Prototype) settings.
3. It displays a warning banner: *"Token Configuration: A Visage or Mask is currently active on this token. Changes made here will modify the default Token, not the Visage or Mask."*

This ensures that if you change the token's Vision, or Resources, you are updating the token itself, not the temporary disguise.

## 4. The Developer API & Macros

Visage exposes a robust API for macro writers and system developers. You can use these methods to automate transformations via triggers, traps, or chat macros.

You can access the API via `game.modules.get("visage").api` or simply `Visage`.

### Common Methods

#### `Visage.getAvailable(token)`

This method returns a combined array of all **Visages** (specific to that token's actor) and all **Masks** (available in the world).

* **Input:** Accepts a Token Document or Token ID.
* **Output:** Returns an array of objects, where each object represents a Visage/Mask. Each entry includes a `type` property (`"local"` or `"global"`) to distinguish its source.

**Example Usage:**

```javascript
// Get all forms available to the selected token
const options = Visage.getAvailable(token.id);

// Filter for just the global masks
const masks = options.filter(o => o.type === "global");
console.log(masks);

```

#### `Visage.apply(token, id, options)`

Applies a Visage or Mask to a token.

* **token:** The Token Document or ID.
* **id:** The ID of the Visage (Local) or Mask (Global).
* **options:**
  * `switchIdentity: true` - Use this if applying a Local Visage (swaps base form).
  * `clearStack: true` - Removes all existing masks before applying this one.

```javascript
// Example: Apply a "Barrel" mask to the selected token
await Visage.apply(token.id, "myBarrelMaskId", { clearStack: false });

```

#### `Visage.remove(token, id)`

Removes a specific layer from the token.

* **token:** The Token Document or ID.
* **id:** The ID of the layer to remove.

```javascript
// Example: Dispel the "Enlarged" effect
await Visage.remove(token.id, "myEnlargedMaskId");

```

#### `Visage.revert(token)`

Completely strips the token of **all** Visage effects (Identities and Masks), returning it to its default state.

```javascript
// Example: The "True Seeing" spell reveals the target
await Visage.revert(token.id);

```

## 5. Data Management (The Bin)

To keep your world database clean, Visage implements an automatic garbage collection system for deleted items.

* **Soft Delete:** When you delete a Visage, it isn't removed from the database immediately. It is flagged as `deleted` and hidden from the main view.
* **30-Day Retention:** Deleted items sit in the **Bin** for 30 days. During this time, they can be **Restored**.
* **Garbage Collection:** After 30 days, Visage automatically permanently deletes these items to free up space in your world data.
* **Manual Destroy:** You can force-delete an item immediately by using the **Destroy** (Ban circle) icon in the Bin tab.