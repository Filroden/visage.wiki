## Welcome to Visage

**Visage is the ultimate non-destructive token appearance module with an optional automation engine.** It gives your tokens an "infinite wardrobe," allowing GMs and players to instantly transform characters with "Identities" and stackable "Overlays." By treating token art as a dynamic, persistent narrative tool, Visage brings your game's evolving story directly onto the canvas. And with **Audiences**, new in v6, an overlay can be shown to only some tokens: illusions in one character's mind, disguises that some have seen through, and auras you only notice once you're inside them.

Please install the correct version of the module:

- **Foundry v13:** v4.x is compatible with v13 of FoundryVTT. This version is no longer maintained. Its last release, v4.6.3, remains available to install for v13.
- **Foundry v14:** v5.x and v6.x are compatible with v14 of FoundryVTT.

![Visage](https://raw.githubusercontent.com/wiki/Filroden/visage/images/apply_visages.gif)

### The Brass Tacks

In mechanical terms, **Visage is a robust token property manager**. Instead of manually opening the Token Configuration window during a game to change a token's image, size, disposition, dynamic ring, or light source, you save those settings into a package called a "Visage". And with the *Sequencer* module installed, you can also add visual and audio effects to your Visages.

You can then apply, stack, and remove these property overrides instantly via a slick UI or automatically via the built-in background Watcher. Because Visage caches the token's original database values, you can layer incredibly complex combinations of visual changes and Sequencer effects, knowing you can safely revert to the base token with a single click.

### The Core Philosophy: Non-Destructive Layering

Visage works by taking a "snapshot" of your token's true base form. You can then apply Visages on top of it in two ways:

- **Identities:** This places the Visage underneath the stack of Overlay Visages, making it ideal for establishing a new Identity. Perfect for Wild Shape, Polymorph, disguises, illusions or alternate outfits or poses.
- **Overlays:** Layers the Visage on top of the active Identity (or base token) where it can combine with other Overlay Visages. Perfect for adding a sneak effect, status conditions, magical auras, lights or flying animations.

Because Visage is non-destructive, you can stack as many overlays as you want. When the spell ends or the disguise is dropped, simply click "Revert," and your token instantly returns to its original state.

### Audiences: For Some Eyes Only

Not everyone at the table has to see the same thing. Give an overlay an **audience** and only some tokens see it, while everyone else sees the token as it really is:

- **Only these tokens:** A mental spell plants an illusion in one character's mind. Only that character's token sees the guard turn into a demon.
- **Everyone except these tokens:** The rogue's disguise fools the room, except for the two guards who saw through it.
- **Tokens inside its region:** A fear aura is invisible until your token steps inside it, at the very moment the game system asks you to roll.

What a player sees depends on the token they are looking through, just like Foundry's vision: select a different token and the view changes with it. Audiences change how a token *looks* (its image, opacity, name, ring, effects and sounds), never how it *works*, so its size, light and vision stay the same for everyone and the shared board stays fair. Identities are who a token is, so they are always seen by everyone; audiences are for overlays.

Choose an audience as you apply an overlay (from the Selector HUD or the Library), change it later from the token's stack, or build a region audience into the Visage itself in the Editor's **Audience** view. See [Audiences](https://github.com/Filroden/visage/wiki/Audiences) on the wiki for how it works, and [Tutorial 11](https://github.com/Filroden/visage/wiki/Tutorial-11) for worked examples.

> **Note:** Audiences are about what is drawn, not about secrets. The audience and the hidden overlay are stored on the token, so anyone who inspects the token's data can see them, just as with hidden tokens.

### Why use Visage? (The Infinite Wardrobe)

While other modules focus on transient animations (a sword swinging or a fireball flying), Visage focuses on **persistent visual states**. If you have the token art, Visage gives you the power to automate the narrative:

- **Costumes, Disguises and Illusions:** Your Rogue doesn't just have one token. They have their standard gear, a stolen city guard uniform for infiltration, and a noble's outfit for the royal gala.
- **Poses & Stances:** A boss monster starts as a "dormant" stone statue. When combat begins, they swap to a "combat-ready" pose with weapons drawn. When their HP drops below 50%, they instantly transform into a bloodied feral form.
- **Health & Conditions:** Tokens dynamically reflect the brutality of combat. Apply battered, bruised, or bloody textures as a character takes damage, or add a sickly green hue when poisoned.
- **Illusions & Secrets:** Show a phantom ally to one bewitched character, let a disguise fail only for those who see through it, or hide a lurking aura until someone walks into it.
- **Lycanthropy & Shapeshifting:** Druids can seamlessly shift between animal forms, completely changing their token image and size on the canvas while keeping their character sheet intact.

### Key Features

- **Audiences (new in v6):** Show an overlay to only some tokens, to everyone except some, or only to tokens inside a region attached to the token wearing it. Pick the tokens (or use the ones you have targeted) as you apply it, change the audience at any time, and see exactly what an audience can and can't change before you commit. GMs can let players set audiences on their own tokens too.
- **The Automation Engine:** Stop manually applying effects! Configure Visage to listen in the background and automatically apply visuals when conditions are met. Trigger Visages based on:
  - **Attributes:** e.g., Apply a bloody portrait when HP drops below 50%. Built with a  searchable Attribute Picker that works with any game system.
  - **Status Effects:** e.g., Apply a glowing forcefield when the "Mage Armour" effect is present, or test a value on the effect too, such as only while its level is at least 3.
  - **Game Events:** React to Scene Darkness, Global Illumination, elevation changes, Region entry/exit, Combat states or even the token being targeted.
- **Integrated Media Pipeline:** Visage seamlessly hooks into the **[Sequencer](https://foundryvtt.com/packages/sequencer)** and **[Token Magic FX](https://foundryvtt.com/packages/tokenmagic)** modules. Bind images, particle animations, looping sound effects, and WebGL shaders to your Visages with pinpoint cardinal alignment, offsets, and colour tinting. Size an effect by a radius on the scene, even one read from the status effect that triggered it, for auras that match the rules. While the Visage stays applied, the aura grows or shrinks with that value. When the Visage is removed, the audio, visuals, and filters clean themselves up automatically.
- **Dynamic Token Ring Support:** Fully supports Foundry's Dynamic Token Rings. Override subject textures, background colours, and toggle ring effects (Pulse, Wave, Invisibility) on the fly, or remove the token's own ring (or light) entirely.
- **Global & Local Libraries:** GMs can build a "Global Library" of universal effects to use across the world. Set some of these Visages to "public" and they become visible for players to use. Players have a "Local Library" tied to their specific character sheet for their personal transformations. GMs can create local Visages for players and set them to "locked" (cannot be edited by the player) or "hidden" (cannot be seen by the player unless applied by the GM to their token).
- **Quick Visages:** Define a default image folder in your game settings to unlock the **Quick Visage** feature. The Selector HUD will automatically display any images from that folder (and its sub-folders) that match the token's name, allowing you to create a new Identity from a selected image and apply it immediately.

### The Interface

Visage was built with User Experience in mind, offering three distinct tools:

1. **The Visage Library:** The central hub for browsing, filtering, and organising Visages. GMs manage the world's "Global Library," while players manage their personal "Local Library." Apply a Visage to the selected tokens with a click, choosing who sees the overlays you apply from the bar at the foot of the window. The GM's **Token Manager** lists every token on the scene with what it is wearing, and opens any token's Selector HUD. The window works at any width: in a narrow window, the sidebar folds into a rail of icons.

   ![Visage Local Library](https://raw.githubusercontent.com/wiki/Filroden/visage/images/local_library.png)

2. **The Visage Editor:** A powerful workstation to build Visages, with three views. **Design** has a Layers list showing everything the Visage contains, a live preview stage showing the token's appearance and effects before you ever save or apply them, and the settings of the selected layer alongside. **Automation** writes its rules as plain sentences. **Audience** sets who sees the Visage and lists what an audience can and can't change.

   ![Visage Global Editor](https://raw.githubusercontent.com/wiki/Filroden/visage/images/global_editor.png)

3. **The Selector HUD:** A quick menu that appears next to a token on the canvas. The **Apply** tab finds a Visage as you type and applies it with a click; right-click an overlay to choose who sees it first. The **On this token** tab shows what the token is wearing, highest priority first: reorder overlays by dragging, hide them, change who sees them, or remove them. It also creates **Quick Visages**, and its **Pin toggle** turns it from a floating panel into a standard, resizable window.

   ![Visage Selector HUD](https://raw.githubusercontent.com/wiki/Filroden/visage/images/visage_selector_hud.png)

## Troubleshooting & Bug Reports

If you encounter an issue, please use the **Export Diagnostic Log** button located in the Visage module settings. This will download a JSON file containing your environment details and token state, which you can attach to your bug report to help me fix it faster.
