Beyond the token's own appearance, a Visage can set or remove the token's **Dynamic Ring** and **Light Source**, and (with the *Sequencer* or *Token Magic FX* modules) add **visual effects**, **audio effects**, **TokenMagic filters** and **macros**. Each of these is a layer in the Layers list of [[The Visage Editor]].

![Visage Local Editor showing a visual effect's settings](https://raw.githubusercontent.com/wiki/Filroden/visage/images/local_editor_effects.png)

## Working with Layers

- **Adding an effect:** Click the **+** button at the top of the Layers list and choose **Visual effect**, **Audio effect**, **TokenMagic filter** or **Macro**. The new effect is selected so you can set it up straight away.

  > **Note:** Visual effects are only offered when the *Sequencer* module is active, and TokenMagic filters only when the *Token Magic FX* module is active. Audio effects work without *Sequencer* when you give them a normal file path; only the Sequencer Database button needs it. You can also add a macro by dragging it from Foundry's sidebar onto the editor.

- **Where effects appear:** Visual effects are listed under **Above Token** or **Below Token**, depending on their **Layer Priority** setting. Audio effects have their own group, and TokenMagic filters and macros are listed under **Not shown in preview**, because they only run on a real token.
- **Order:** Drag effects to change their order within their group.
- **Switching on and off:** Click the eye on an effect to switch it on or off. This affects both the preview and the saved Visage.
  - The **Dynamic Ring** and **Light Source** are always in the list and cannot be deleted. They have no eye: in their settings you choose **Inherit**, **On** or **Off** instead (see below).
  - A switched-off effect keeps its settings and is saved with the Visage, but does not play or apply until you switch it on again. This lets you keep alternative effects ready without deleting them.
- **Effect controls:** When an effect is selected, the header of its settings has:
  - **Loop Effect** (visual and audio effects only): on by default, so the effect plays continuously while the Visage is applied. Switch it off to play the effect once, when the Visage is applied.
  - **Switch on or off:** the same as the eye in the Layers list.
  - **Delete layer:** removes the effect after asking you to confirm.

  > **Note:** You can add as many visual effects, audio effects, filters and macros as you like, but a Visage has only one Dynamic Ring and one Light Source.

## Inherit, On and Off

The Dynamic Ring and the Light Source each have three choices at the top of their settings:

- **Inherit** (the default): the Visage leaves the ring or light as it is, whether that's the token's own or one set by a Visage beneath this one in the stack.
- **On:** the Visage replaces the ring or light with its own settings, all of them. A setting left empty is Foundry's default, not the token's.
- **Off:** the Visage removes the ring or light, with all its settings.

When several Visages are applied, the highest one that chooses **On** or **Off** decides. The settings are kept whichever you choose, so choosing **On** again brings them back. The row in the Layers list shows your choice (*Inherited*, *Off*, or for the light its radii), and the Selector HUD and Library tooltips list a ring or light that a Visage switches off.

> **Note:** Visages made before 5.15 had only an on/off switch. A ring or light that was switched on is now **On**, and one that was switched off is now **Inherit**, which is what it always did.

## The Dynamic Ring

- **Colours:** The **Ring Colour** (the glowing band) and the **Background Colour** (the fill behind the token).
- **Subject:** The **Subject Texture Override** (only use this if the ring's subject needs to differ from the token image) and the **Subject Scale** (how large the subject appears within the ring).
- **Ring Effects:** Checkboxes for **Pulse**, **Gradient**, **Background Wave** and **Invisibility**.

The header has a copy button (fill the ring settings from a token) and a clear button (reset the ring and set it back to **Inherit**). Copying doesn't change your Inherit, On or Off choice.

> **Important:** When a token's ring has a **Subject Texture Override**, Foundry draws that texture inside the ring instead of the token image. A Visage that changes only the **Image** and inherits the ring therefore doesn't show its new image on such a token. Set the ring to **On** with its own Subject Texture Override (or none, to show the Visage's image), or to **Off** to remove the ring. Many system and module token presets use subject textures, so this matters most for Visages you apply to tokens made that way.

## The Light Source

- **Light:** Dim Radius, Bright Radius, Colour, Colour Intensity, Luminosity (positive values create light, negative values create darkness), Emission Angle and Priority.
- **Animation:** The Animation Type, with its Speed and Intensity. Only animation types marked with an asterisk (\*) are animated in the preview; all types work on the canvas.

The header has a copy button (fill the light settings from a token) and a clear button (reset the light and set it back to **Inherit**). Copying doesn't change your Inherit, On or Off choice.

**Lighting and Vision for RMU:** If the *Lighting and Vision for RMU* module is active, the Light section also shows:

- **Base Illumination:** The light's tier (from *Pitch Black* to *Bright*).
- **RMU Modifiers:** Checkboxes to flag the light as **Magical**, **Utterlight/dark** or **Constant**.

Visage follows the RMU lighting rules to prevent invalid combinations. For example, ticking *Utter* also ticks *Magical*, and ticking *Constant* clears *Magical* and *Utter*. Copying the light from a token also copies these RMU settings.

*Note: When an RMU light is configured on a Visage, the Selector HUD and Gallery tooltips show its RMU Base Illumination tier (for example "RMU Light Source: Extremely Dark") instead of the standard dim and bright radii.*

See [[System & Module Compatibility Notes]] for more information.

## Visual and Audio Effects

**Source** (both types):

- **Label:** A name for the effect, to help you identify it in the Layers list.
- **File Path:** The file to play. Use the file picker to choose a file, or the Sequencer Database button to browse the Sequencer library and copy a database key. You can use partial keys: when the Visage is applied, Visage picks one of the files that match and keeps it. Switching the layer off and on, reloading the canvas, and every other user all play that same file; applying the Visage again picks a new one. File patterns (such as `folder/*.webm`) are different: Sequencer picks from them each time the effect plays. In the editor's preview, an effect keeps its pick while you edit; **Replay and re-pick** picks again.
- **Start Delay (s):** How long before (negative) or after (positive) the token's appearance change the effect starts, in seconds.

**Placement** (visual effects):

- **Layer Priority:** Whether the effect is drawn **Above Token** or **Below Token**.
- **Size:** Choose **Scale** or **Radius**.
  - **Scale (%):** The size of the effect relative to the token.
  - **Radius:** The effect is sized by a distance on the scene instead, for auras and other areas. See [Effects Sized by a Radius](#effects-sized-by-a-radius).
- **Rotation (°):** A fixed rotation in degrees, or tick **Randomize** for a random rotation.
- **Bind Rotation:** Whether the effect rotates with the token. On by default.
- **Offset X / Offset Y:** Moves the effect, in token units (a value of `1` moves it by the token's full width or height). Both accept any number typed into their box.
- **Bind to Sprite:** Whether the effect follows the token's image or stays attached to the token's position on the grid. On by default. (Not offered for an effect sized by a radius, which always stays centred on the token's position.)

**Look** (visual effects):

- **Opacity:** The transparency of the effect.
- **Blend Mode:** How the effect's colours mix with the token and background.
- **Tint Colour:** A colour tint for the effect (image or video).

**Advanced Sequencer Settings** (visual effects, collapsed by default and highlighted when any of them are set):

- **Rendering & Playback:** **Mask to Token** (clips the effect to the token's artwork) and **Constrained by Walls** (stops the effect showing through walls).
- **Fade In Transitions:** Duration (ms) and Animation Easing.
- **Scale In Transitions:** Duration (ms), Scale Multiplier and Animation Easing.

  > **Note:** A Scale Multiplier greater than one makes the effect start large and shrink to its normal size over the duration, using the chosen easing. A value less than one makes it start small and grow.

**Playback** (audio effects):

- **Volume:** The volume of the sound, relative to your own volume settings.
- **Fade In / Fade Out (ms):** How quickly the sound fades in or out, in milliseconds. Set it to 0 for no fading.

## Effects Sized by a Radius

A visual effect sized by a **Radius** covers a circle of that radius on the scene, measured from the centre of the token, whatever the token's size or image scale. This is ideal for auras, and especially for auras whose size comes from the game itself (for example, a spell whose radius depends on its level).

When you set **Size** to **Radius**, the Placement section shows:

- **Radius:** A radius in the scene's units (for example feet or metres, as set in the scene's grid settings).
- **Read from:** An optional path to a number in the game's data, which is used instead of the typed radius. While a path is entered, the radius above is labelled *(fallback value)*: it is only used when the path can't be read. Click the button next to the field to open the **Attribute Picker**.
  - `@effect.` paths (for example `@effect.flags.world.aura.radius`) read from the status effect that triggered the Visage. The Visage needs an [[Automation]] rule with an **Effect** condition for this: it is that condition's effect that the path is read from. If the condition has a value test, only the matching effects that pass it are used.
  - `@actor.` paths (for example `@actor.system.aura.radius`) read from the token's actor.
- **Reads as:** A line under the path showing what it reads as on the token selected on the canvas (or, without one, the Visage's own actor), and which effect the value came from. When the path can't be read, it says why (for example the Visage has no Effect condition, the token has no matching effect, or the value isn't a number) and what happens instead.
- **Fit the art to the radius:** On by default. See [Fitting the Art](#fitting-the-art) below.

How the radius is worked out:

- **The path comes first.** If it gives a number, that number is used. A number stored as text (such as `"15"`) counts.
- **Otherwise the typed radius is used.**
- **With neither, the effect isn't played.** Both fields are outlined, a warning shows under them, and the effect's row in the Layers list shows a warning icon. Visage never guesses a size, because an aura drawn at the wrong size looks real and would mislead your players.
- **Several matching effects:** If the Visage's condition matches more than one effect on the token, the largest radius is used. When that effect ends, the next largest takes over.
- **Changing values:** On a Visage applied by its [[Automation]], Visage checks the value whenever the token's effects or actor change. While the Visage stays applied, a change from one number to another resizes the effect where it is: the same art at its new size, with its loop starting again, and without fading out and in or playing its sounds and macros again. If the value disappears, or appears where there was none, the Visage is removed and applied again.
- **Visages you apply yourself:** The radius is read once, when the Visage is applied, and isn't followed after that. Apply the Visage again to pick up a new value.

> **Note:** The radius is in the same units as the scene. The preview has no scene, so it assumes 5 units per square and draws a dashed ring at the radius, so you can compare the art with it.

### Fitting the Art

Sequencer sizes an effect by its whole frame, but most effect art doesn't reach the edge of its frame. A glowing ring, for example, may be drawn at only half the frame's width. With **Fit the art to the radius** on, Visage measures where the art actually ends when the Visage is applied, and scales the effect so that edge sits on the radius. Faint haze and the odd stray speck beyond the edge are ignored.

- The line under the setting shows how far the art reaches (for example "The art reaches 62% of the way to its frame's edge"). The refresh button measures the art again, if you have replaced the file since.
- **Art with a clearly defined edge works best.** Art with a wide, soft glow is fitted to the outside of its glow, so its bright part can sit a little inside the radius.
- Turn the setting off for art that is drawn right up to the edge of its frame.
- **Database paths that name several files:** one of the files is picked when the Visage is applied, and kept while it stays applied, even when the effect is resized or redrawn. Applying the Visage again picks a new one. The preview keeps its pick while you edit; **Replay and re-pick** picks again.
- **File patterns** (such as `folder/aura-*.webm`) are picked by Sequencer itself, so their art can't be measured. The frame's edge sits on the radius instead.

### The Attribute Picker for Radius Paths

When you open the Attribute Picker from **Read from**, it lists only numbers, and lets you choose where to browse:

- **Triggering effect:** Choose an effect on the sample token from the list. Effects that match the Visage's Effect condition come first. The path you pick is read from whichever effect triggers the Visage, not only the one you browsed.
- **Actor:** The actor's own data.

Picking a value fills in the full path, with its `@effect.` or `@actor.` prefix.

## TokenMagic Filters

- **Label:** A name for the filter, to help you identify it in the Layers list.
- **TMFX Preset:** A list of every registered Token Magic FX preset (core presets, Community Gallery presets and any you have made yourself).
- **Custom JSON Payload:** For power users, a raw JSON array that defines your own filter. *Note: If this field is filled in, it overrides the preset chosen above.*
- **Start Delay (s):** How long before (negative) or after (positive) the token's appearance change the filter is applied, in seconds.

> **Strict JSON for custom payloads:** If you copy filter parameters from a standard TokenMagic FX macro, be aware that Visage needs **strict JSON**. Standard JavaScript objects (which Foundry macros often use) cannot be read and are ignored.
>
> **Converting macro code to JSON:** Paste the whole TokenMagic macro into the Custom JSON Payload box and click **Format as JSON**. Visage removes the macro wrapper, extracts the filter parameters, adds any missing quotes and converts hex colours to decimal for you.
>
> Alternatively, you can convert the code yourself with your browser's developer console:
>
> 1. Press F12 to open your browser tools and go to the Console tab.
> 2. Type `JSON.stringify(`
> 3. Paste your TokenMagic array.
> 4. Type `)` and press Enter.
> 5. The console shows a strict JSON string that you can paste into Visage.

> **Preview note:** Token Magic FX filters need a real token on the canvas to render, so **they cannot be shown on the preview stage** (which is why they are listed under *Not shown in preview*). To see the filter, apply the Visage to a token on the scene.

## Macros

- **Label:** A name for the macro, to help you identify it in the Layers list.
- **Macro UUID:** The Foundry UUID of the macro (for example `Macro.2rLaa0AlFD9KDdgl`). Dragging a macro onto the editor fills this in for you.
- **Start Delay (s):** How long before (negative) or after (positive) the token's appearance change the macro runs, in seconds.

## The Timeline

Click **Timeline** at the top of the Layers list to open the Effect Timeline. Drag an effect's block along the timeline to change when it starts. If blocks overlap, the timeline stacks them so they are always visible. Changes made in the timeline update each effect's Start Delay.

![Visage Timeline](https://raw.githubusercontent.com/wiki/Filroden/visage/images/local_timeline.png)
