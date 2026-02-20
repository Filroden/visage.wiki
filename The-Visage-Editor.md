The **Visage Editor** is where you define the look and feel of your transformations. Whether you are creating a specific look for a character (Identity) or a generic effect for the world (Overlay), the interface is unified, giving you full control over every cosmetic aspect of the token.

## The Interface Layout

The editor is divided into a header (for Visage metadata), a large preview stage (to see when it will look like) and a side panel with two columns allowing you to configure core appearance and effects (dynamic ring, light, and (with Sequencer) visual and audio effects).

![The Editor interface layout](https://github.com/Filroden/visage/blob/main/images/v3/visage_local_editor.png?raw=true)

## Editor Header

The header contains information about the Visage to make it easier to find in the Visage Library.

![The Visage Editor header](https://github.com/Filroden/visage/blob/main/images/v3/editor_header.png?raw=true)

You can set:

* **Label:** The display name of the Visage (e.g., "Wolf Form" or "Invisibility"). This is just to help you find it. It is not applied to the token.
* **Visibility:** [Global Visages only] In the Global Visage Editor there is an additional toggle to make the Visage public or private. Public global visages become visible inside players' Selector HUDs and they can apply them to their own tokens.
* **Mode:** Set whether the Visage will be applied as an **Identity** or as an **Overlay**.
* **Category:** Use this to group items in the Library (e.g., "Dispositions", "Outfits", "Conditions"). You can enter anything here. It will show you a dropdown of existing categories and try to autocomplete as you type.
* **Tags:** Add searchable keywords to help find this item later (e.g., "Beast", "Fire", "Illusion"). You can enter anything here. It will show you a dropdown of existing categories and try to autocomplete as you type. Pressing Enter or Tab will "complete" the current tag (it will turn into a pill) and allow you start adding another.

## The Live Preview Stage

* **Live Preview:** The largest area is given to a live preview stage to show an approximation of how your token will look when this Visage is applied. If no token image is selected it will show the Visage icon instead (so you can still see the effects of scale, width/height or opacity changes). The stage can pan and zoom using the mouse of the icons which appear when you hover over the area. You can also reset the stage to fill the area with the token. You can also toggle a grid to show the current size of the token (in map grid units). This allows you to get a sense of how scale, width and height are affecting the token.

  ![The Visage Editor live preview stage](https://github.com/Filroden/visage/blob/main/images/v3/editor_live_preview.png?raw=true)

* **Visage metadata settings:** Beneath the stage is a summary of the main appearance settings showing exactly the same detail that will appear on the Visage's card inside the Library.

  ![The Visage Editor metadata settings](https://github.com/Filroden/visage/blob/main/images/v3/editor_metadata_settings.png?raw=true)

## The Appearance and Effects Settings

To the side of the live preview stage are tabs where you change the appearance of the token, any dynamic ring (or alternative subject textures) and add any visual or audio effects which can appear below or above the token.

### Appearance Tab

This section controls the standard token properties.

![The Visage Editor appearance tab](https://github.com/Filroden/visage/blob/main/images/v3/editor_appearance.png?raw=true)

You can set:

* **Name Override:** Changes the text displayed on the token's nameplate. This is perfect for disguises (e.g., an NPC named "Strahd" using a Visage to appear as "Vasili").
* **Image Path:** The file path to the token artwork. This supports static images (`.png`, `.webp`), video files (`.webm`, `.mp4`), and **Wildcards**.  See [[Advanced Features]] for details.
* **Actor Portrait:** The file path to the actor sheet portrait artwork.
* **Scale:** Adjusts the visual zoom of the artwork inside the token frame. Great for creating the illusion of size without changing the token's actual size.
* **Opacity:** Change if the token should be semi-transparent. Great for creating ghost effects, or to indicate invisibility.
* **Disposition:** Overrides the token's border colour:
  * **Friendly:** Green
  * **Neutral:** Yellow
  * **Hostile:** Red
  * **Secret:** Purple (Appears as owner's default to them, but has no border for others).
* **Width/Height:** Changes the physical grid size of the token (e.g., setting Width/Height to `2` makes the token take up a 2x2 space, effectively "Enlarging" it).
* **X/Y Anchor Points:** Set the image offset from the centre of the token's footprint.
* **Rotation Lock:** Set whether the token's image should rotate as it moves.
* **Mirroring:** Flips the image horizontally or vertically.

  **Note:** Both Rotation Locks and Mirroring have three states:

  * **Unset/no change:** this means the token will inherit these settings from the stack or the default token.
  * **Off/Standard:** this positively sets the token to rotate or to have the standard mirroring direction. This is useful to make sure your Visage overrides whatever is set on the token beneath it.
  * **On/Flipped:** this positively sets the token to have no rotation or to have the flipped mirroring direction.

### The Effects Tab

![The Visage Editor effects tab](https://github.com/Filroden/visage/blob/main/images/v3/visage_local_editor_effects.png)

Note: if you do not have the module Sequencer enabled then the Effects tab will only show the Light source card.

The tab is organised as follows:

* **Transition Timing**: If you have any visual or audio effects then this bar will be automatically enabled. You can set effect or token appearance changes to happen first and set a delay of between 0.1 and 3.0s between the two.

  ![The Transition Timing bar](https://github.com/Filroden/visage/blob/main/images/v3/visage_transition_timing.png)

* **Add Visual / Add Audio**: Buttons to create new visual and audio effects.
* **Dynamic Ring**: This card has only one control, **Visibility**. You can toggle the visibility of the dynamic ring on and off.
* **Light source**: This card has only one control, **Visibility**. You can toggle the visibility of the light source on and off. You can only change the light source settings if you toggle visibility on.
* **Foreground visual effects**
* **Background visual effects**
* **Audio effects**

Each Visual and Audio Effect Card has three controls:

* **Loop playback:** Toggle this control on (default) to play the effect on a continious loop. Toggle it off to only play it once, when the Visage is applied.

  ![The loop playback icon](https://github.com/Filroden/visage/blob/main/images/v3/visage_loop_effect.png)

* **Visibility:** You can toggle the visibility of each effect on and off. This affects both the live preview and the Visage itself. It allows you to create additional affects and enable/disable them without having to delete and recreate them.
* **Delete effect:** You can also delete each effect. A confirmation warning will appear.

Note: You can apply any number of visual or audio effects to the Visage on this tab. Effects are previewed in the live stage. Only one light source can be configured.

The order of effects can be changed within each group by dragging and dropping them. You can also move visual effects between the foreground and background groups and the module will automatically change the effect to appear either above or below the token.

![The Visage Editor effects tab showing effects being dragged and dropped](https://github.com/Filroden/visage/blob/main/images/v3/visage_reorder_effect_stack.png?raw=true)

### The Dynamic Ring Inspector

Clicking on the Dynamic Ring card will open the **Inspector** panel where you can configure specific settings for the ring.

![The Visage Editor dynamic ring tab](https://github.com/Filroden/visage/blob/main/images/v3/editor_dynamic_ring.png?raw=true)

You can set:

* **Colours:** Customise the **Ring Colour** (the glowing band) and the **Background Colour** (the fill behind the token).
* **Subject Texture Override:** *Advanced Feature.* You can set a separate image for the ring subject than the main token image. This is a core Foundry feature which allowed you to switch images by enabling and disabling the dynamic ring. Use the Appearance Tab image setting instead. Only use this override if you specifically need the Ring Subject to differ from the Token Image."
* **Subject Scale:** Adjusts how large the subject texture appears within the ring boundary. Again, Visage does this better via the Appearance tab.
* **Effects:** Checkboxes to apply one or more special ring animations:
  * **Pulse:** The ring pulses rhythmically (using the ring colour).
  * **Gradient:** Applies a colour gradient to the ring which spins slowly (using the ring colour and the ring background colour).
  * **Wave:** A ripple effect travels from the centre to the edge of the ring.
  * **Invisibility:** Masks the token subject, often used for stealth effects. This is better handled using opacity on the Appearance tab as it gives you more control.

### The Light Source Inspector

Clicking on the light source card will open the **Inspector** panel where you can configure specific settings for the light.

![The Visage Editor light source effects inspector](https://github.com/Filroden/visage/blob/main/images/v3/editor_effects_inspector_light_source.png)

### The Effect Inspector

Clicking on the visual or audio effect card will open the **Inspector** panel where you can configure specific settings for that effect.

#### Common Settings

* **Label:** An internal name for the effect to help you identify it in the stack.
* **Path:** The file path to the effect. You can use the File Picker to select a local file, or the Sequencer Database button to browse the Sequencer library where you can find and copy either the filepath or the Sequencer Database Key. You can use partial keys and Visage will randomly select any effect that matches the partial key. So "jb2a.bonfire" will randomly show any JB2A bonfire and "jb2a.bonfire.01.orange" will show a specific orange bonfire.

#### Visual settings

![The Visage Editor visual effects inspector](https://github.com/Filroden/visage/blob/main/images/v3/editor_effects_inspector.png?raw=true)

* **Scale:** Adjust the size of the effect relative to the token (e.g., 100% is normal size).
* **Opacity:** Controls the transparency of the effect (0.0 to 1.0).
* **Blend Mode:** Changes how the effect's colors interact with the token and background (options include Normal, Screen, Multiply, Overlay, Lighten, and Darken).
* **Rotation:** Set a static rotation in degrees. Check **Randomize** to apply a random rotation each time the effect is played.
* **Layer Priority:** Manually switch the effect between "Above" (Foreground) and "Below" (Background).

#### Audio settings

![The Visage Editor audio effects inspector](https://github.com/Filroden/visage/blob/main/images/v3/editor_effects_inspector_audio.png?raw=true)

* **Volume:** Controls the playback volume of the sound effect relative to your global volume settings.
