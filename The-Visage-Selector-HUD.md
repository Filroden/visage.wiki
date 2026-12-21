The **Visage Selector HUD** is the main tool for controlling a token's appearance during play. It is designed to be lightweight and fast: swap Identities, add, hide or remove Overlays, and choose who sees them, all without opening a configuration window.

To open it, right-click any token you own on the canvas to open Foundry's Token HUD, then click the **Visage Icon** (a domino mask).

![Visage icon on token HUD](https://raw.githubusercontent.com/wiki/Filroden/visage/images/local_library_token_control.png)

The Selector HUD opens as a floating panel beside the token, to its left or right depending on the space available, and above any window already open. It is never taller than the space left on screen. Clicking anywhere outside it closes it, so only one floating HUD is open at a time. The GM can also open any token's HUD from the [[The Visage Library|Library's]] Token Manager.

![Visage Selector HUD](https://raw.githubusercontent.com/wiki/Filroden/visage/images/visage_selector_hud.png)

## The Header

- **The title** names the token.
- **Open the library** (the book icon): opens the token's Local Library.
- **Pin** (the pin icon): turns the floating panel into a standard, resizable window that stays open.

## The Apply Tab

The **Apply** tab lists the Visages you can apply to this token.

- **Search:** Filters the tiles by name and tag as you type.
- **All / This actor's:** Shows every Visage this token can use (its own, and any Global Visages the GM has made public), or only its actor's own. Your choice is remembered.
- **Apply as identity / Apply as overlay:** The tiles, grouped by mode. Click a tile to apply it straight away.
- **Quick Visages:** If you have set a **Quick Visage Image Directory** in the game settings, any images in that folder or its sub-folders that match the token's name are shown below the tiles. Click one to create a new Local Identity from it and apply it at once. See [[Game Settings]].

  ![Visage Selector HUD in window mode showing the Quick Visage grid](https://raw.githubusercontent.com/wiki/Filroden/visage/images/visage_selector_hud_quick_visages.png)

### Choosing Who Sees an Overlay

An overlay can be shown to only some tokens, or to everyone except some. See [[Audiences]].

- **The "Show overlays to" bar** at the foot of the tab sets the audience for every overlay you apply while the HUD is open. Click its button to open **Show to**. The bar resets when the HUD closes. Identities, and Visages with their own region audience, ignore it.
- **Right-click an overlay's tile** to open **Show to** for that Visage, with its own **Apply** button.
- **Right-click an identity's tile** and Visage explains that identities are seen by everyone, and suggests an overlay instead.

![Show to](https://raw.githubusercontent.com/wiki/Filroden/visage/images/audiences_show_to.png)

## The On This Token Tab

The **On this token** tab shows what the token is wearing. Its count says how many Visages are applied.

![The On this token tab](https://raw.githubusercontent.com/wiki/Filroden/visage/images/visage_selector_hud_stack.png)

- **Overlays, highest priority first:** The top overlay is applied last, so it wins wherever two overlays change the same thing. For each overlay you can:
  - **drag** it by its handle to change its priority;
  - **show or hide** it with the eye, without removing it (any one-time effects play again when it is shown);
  - **see and change who sees it:** an overlay with an audience shows a label under its name, such as *Seen by Aria* or *Hidden from Guard 2*. Hover over the label to see anything the audience leaves out; click it, or right-click the row, to change the audience;
  - **remove** it with the close icon.

  Local Overlays are gold and Global Overlays are blue. An overlay the GM has applied from a Hidden Visage shows a padlock: players can't move or remove it.
- **Identity:** The identity applied, if any, with a button to remove it.
- **The token's own look:** What the token looks like with no Visages, at the bottom of the stack.
- **Remove all layers:** Removes every overlay.

To return the token to its original form, remove its identity and click **Remove all layers**.

## The Visage Tiles

Each tile is a live preview of the Visage: the token's art, its **Dynamic Ring** and any video, at the Visage's opacity (against a chequerboard background).

- **The Default tile** (marked with stars) returns the token to its own look, removing its identity but keeping its overlays.
- **The applied identity** is marked with a magenta tick.
- **A stacked edge** means the Visage picks a random image (a wildcard) each time it is applied.
- **The nameplate** across the foot of the art shows the token name the Visage sets, if it sets one.
- **Icons in the corners:**
  - **More changes** (a list with a tick): the Visage changes more than its art shows.
  - **Region** (a grid): the Visage has its own region audience, so it is only seen inside its region.
  - **Warning:** the Visage uses a module that isn't active (*Sequencer* or *Token Magic FX*).
  - **Automation** (the power icon, bottom corner): the Visage has automation rules. It is filled green while automation is on. Click it to switch automation on or off.

**Hover over a tile's art** to see everything it changes, one line for each kind of change: image, portrait, ring, size and scale, disposition, light, effects, audience, automation and tags.

![Visage Selector HUD tile tooltip](https://raw.githubusercontent.com/wiki/Filroden/visage/images/visage_selector_hud_effects_tooltip.png)
