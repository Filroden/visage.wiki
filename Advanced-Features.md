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

If you open the core Foundry **Token Configuration** window (by double-clicking a token) while a Visage is active:

1. Visage intercepts the window.
2. It temporarily swaps the data back to show you the **Original Token** (or Prototype) settings.
3. It displays a warning banner: *"Token Configuration: A Visage is currently active on this token. Changes made here will modify the default Token, not the Visage."*

This ensures that if you change the token's Vision, or Resources, you are updating the token itself, not the temporary disguise.

## 4. The Developer API & Macros

Visage exposes a robust API for macro writers and system developers. You can use these methods to automate transformations via triggers, traps, or chat macros.

You can access the API via `game.modules.get("visage").api` or simply `Visage`.

### The Main API

#### `apply(token, visageId, [options])`

Adds a Visage (Identity or Overlay) to the token's active stack.

* **token**: `Token` object or ID string.
* **visageId**: `string` - The UUID of the item to apply.
* **options**: Object containing modification flags:
  * `switchIdentity` (boolean): If `true`, forces this item to act as an **Identity** (swaps base texture). If `false`, forces **Overlay** (stacks on top). *Default: Auto-detected from item's `mode`.*
  * `clearStack` (boolean): If `true`, removes all existing layers before applying. *Default: `false`.*
* **Returns**: `Promise<boolean>`

#### `remove(token, visageId)`

Removes a specific layer from the token's stack.

* **token**: `Token` object or ID.
* **visageId**: `string` - The UUID of the layer to remove.
* **Returns**: `Promise<boolean>`

#### `revert(token)`

Clears the entire stack (Identities and Overlays) and restores the token to its original default appearance.

* **token**: `Token` object or ID.
* **Returns**: `Promise<boolean>`

#### `isActive(token, visageId)`

Checks if a specific Visage is currently active in the stack.

* **Returns**: `boolean`

#### `getAvailable(token)`

Returns an array of all Visage data objects (Local and Global) available to this token's actor.

#### `resolvePath(path)`

Resolves a wildcard path string or S3 URL into a concrete file path.

### Broadcast Hooks

Visage automatically broadcasts its state changes globally using standard Foundry Hooks. Other module developers or GM world scripts can listen to these hooks to trigger external logic (like chat messages, mechanical updates, or soundboards) without needing to attach individual macro effects to every Visage.

* **`visageApplied`**: Fires when a Visage is successfully applied.
  * **Signature:** `Hooks.on("visageApplied", (token, visageData) => { ... })`
* **`visageRemoved`**: Fires when a specific Visage layer is removed from a token.
  * **Signature:** `Hooks.on("visageRemoved", (token, visageId) => { ... })`
* **`visageReverted`**: Fires when a token's stack is completely cleared and restored to its default state.
  * **Signature:** `Hooks.on("visageReverted", (token) => { ... })`

**Example Usage:**

```javascript
// Automatically announce all transformations in the chat
Hooks.on("visageApplied", (token, visageData) => {
    ChatMessage.create({
        speaker: ChatMessage.getSpeaker({ token: token.document }),
        content: `<i>${token.name} transforms into <b>${visageData.label}</b>!</i>`
    });
});
```

---

### Data Schema (`changes` object)

When manipulating Visage data directly, the `changes` object defines the visual modifications.

* **name** (string): Token name override.
* **texture** (object): `{ src: "path.png" }`.
* **scale** (number): Atomic scale override (e.g. 1.5 for 150%).
* **mirrorX / mirrorY** (boolean): Horizontal/Vertical flip state.
* **alpha** (number): Token opacity (0.0 to 1.0).
* **lockRotation** (boolean): Lock the token image rotation.
* **width / height** (number): Grid dimensions.
* **disposition** (number): Token disposition constant.
* **ring** (object): Dynamic Token Ring configuration.
* **effects** (array): List of Sequencer effects to play.

### Complete Data Example

Here is a complete example configuration illustrating a "Burning Ghost" appearance that uses Identity properties, Dynamic Ring, and Sequencer Effects.

```javascript
// Example 'changes' object structure
const changes = {
  // Core Token Data
  name: "Burning Ghost",         // Name override
  disposition: 1,                // 1=Friendly, 0=Neutral, -1=Hostile, -2=Secret
  width: 2,                      // Grid units (2x2)
  height: 2,
  
  // Visual Appearance
  texture: {
    src: "path/to/ghost_token.webp"
  },
  scale: 1.2,                    // Atomic Scale Override (120%)
  mirrorX: true,                 // Horizontal Flip
  alpha: 0.8,                    // Opacity
  lockRotation: true,            // Face stays upright
  
  // Dynamic Token Ring
  ring: {
    enabled: true,
    colors: {
      ring: "#FF4400",           
      background: "#000000"
    },
    effects: 2,                  // Bitmask: 2=Pulse, 4=Gradient, 8=Wave, 16=Invisibility
    subject: {
      texture: "path/to/ring_subject.webp",
      scale: 1.0
    }
  },

  // Sequencer & Macro Effects (Updated in v4.2)
  effects: [
    {
      id: "fire_aura",
      type: "visual",
      path: "jb2a.flames.01.orange",
      scale: 1.5,
      opacity: 0.8,
      zOrder: "below",           // "above" or "below"
      blendMode: "screen",
      delay: -1.0                // Starts 1 second BEFORE the token transforms
    },
    {
      id: "fire_sound",
      type: "audio",
      path: "sounds/fire_loop.ogg",
      opacity: 0.5,              // Volume
      delay: 0                   // Starts exactly as the token transforms
    },
    {
      id: "fire_damage_macro",
      type: "macro",
      uuid: "Macro.a1b2c3d4e5",  // The specific Foundry Document UUID
      delay: 1.5                 // Executes 1.5 seconds AFTER the token transforms
    }
  ]
};
```

## 5. Data Management (The Bin)

To keep your world database clean, Visage implements an automatic garbage collection system for deleted items.

* **Soft Delete:** When you delete a Visage, it isn't removed from the database immediately. It is flagged as `deleted` and hidden from the main view.
* **30-Day Retention:** Deleted items sit in the **Bin** for 30 days. During this time, they can be **Restored**.
* **Garbage Collection:** After 30 days, Visage automatically permanently deletes these items to free up space in your world data.
* **Manual Destroy:** You can force-delete an item immediately by using the **Destroy** (Ban circle) icon in the Bin tab.
