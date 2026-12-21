# What's New in Visage 6

Visage 6 is the biggest release since Visage began. Overlays can now be shown to only some tokens, and the Selector HUD, the Library and the Visage Editor have all been redesigned around it, with a new look.

Visage 6 is for Foundry VTT v14. Your Visages, and the Visages already applied to your tokens, carry on working as before: nothing needs converting.

## Features

### Audiences

Show an overlay to only some tokens, while everyone else sees the token as it really is. See [[Audiences]] for how it works and [[Tutorial 11]] for worked examples.

- **Three kinds of audience:**
  - **Only these tokens:** an illusion in one character's mind.
  - **Everyone except these tokens:** a disguise that some characters have seen through.
  - **Tokens inside its region:** an aura that each player only sees once their token is inside it.
- **Audiences are tokens, not players.** What a user sees follows the token they are looking through, as Foundry's vision does. Select a different token and the view changes with it, on that user's screen only, without changing the token.
- **The GM's view:** with nothing selected, the GM sees the public appearance (and every region aura, so they know where their auras are). Select a token to see exactly what it sees.
- **Looks, not mechanics:** an audience can change a token's image (with its scale, mirroring, anchor and fit), opacity, name, dynamic ring, visual effects and sounds. Its size, disposition, light, rotation lock, portrait, Token Magic FX filters and animated sprite sheets stay the same for everyone, so the shared board stays fair. While an overlay has an audience, those parts apply to nobody.
- **Overlays only:** an identity is who the token is, so everyone sees it. Visage explains this if you try to give an identity an audience.
- **Effects and sounds follow the audience:** each user's screen plays an overlay's effects and sounds only while that user can see it.
- **Players can set audiences** on overlays on tokens they own. The GM can turn this off with the new **Players can set audiences** setting.
- **No spoilers:** a player choosing an audience only sees the tokens they can see right now, and an overlay's label never names or counts a token out of their view.

### Show To

- **Choose the audience before applying,** so nobody else ever glimpses the overlay. A "Show overlays to" bar in the Selector HUD and in the Library sets the audience for every overlay you apply while the window is open.
- **Right-click an overlay's tile** (or a card's Apply button or art in the Library) to choose an audience for that one Visage, with its own Apply button.
- **Use your targeted tokens** with one click, or tick tokens from the scene's list.
- **See what will be shown and what will be left out** before you apply. A Visage that only changes things an audience can't show (a light, say) can't be given one, and Visage says why.
- **Change an audience later** from the token's **On this token** tab, without applying the overlay again.

### Region Audiences and the Editor's Audience View

- **A new Audience view** in the Visage Editor, beside Design and Automation, builds a region audience into the Visage itself. It applies however the Visage is applied, by hand or by automation.
- **Name the region,** or leave the name empty for any region attached to the token. Suggestions list the scene's regions attached to tokens. The region doesn't need to exist yet: many game systems only create it when the status effect is applied.
- **Built on Foundry's region attachment,** so "inside" means exactly what your game system means, and two monsters with auras of the same name don't interfere.
- **"In words"** describes the rule in a sentence, and **What an audience can change** lists every change the Visage makes with a tick or a warning, following your unsaved edits.

### A Redesigned Selector HUD

- **Apply tab:** search Visages by name or tag as you type, filter between all Visages and the actor's own, click a tile to apply it, and set the "Show overlays to" bar.
- **On this token tab:** what the token wears, highest priority first. Reorder overlays by dragging, hide them, see and change their audience, or remove them. The identity and the token's own look sit underneath.
- **Opens above other windows,** is never taller than the space left on screen, and closes when you click elsewhere, so only one floating HUD is open at a time. Pin it to keep it open as a window.

### One Visage Card Everywhere

- **The Selector HUD and the Library show Visages the same way.**
- **What a Visage changes is visible at a glance:** a stacked edge for a random (wildcard) image, a nameplate for the token name it sets, and icons for more changes, a region audience, a missing module and automation (click it to switch automation on or off).
- **Hover over a card's art** to see everything it changes, one line per kind of change.
- **The applied identity** is marked with a magenta tick.

### A Redesigned Library

- **A new Token Manager** lists every token on the scene, with what it is wearing (and how many overlays have an audience), a button to ping it and a button to open its Selector HUD beside the row.
- **Works at any width:** in a narrow window the sidebar folds into a rail of icons, and the window can be much narrower than before (down to 19rem, or 36rem with the Token Manager open).
- **Search** now sits in the filter bar, with the tags and quick filters.
- **"Make it an overlay / identity"** has moved into each card's menu, and the GM sees each card's sharing as an icon among its actions.

### A New Look

- **A new colour theme** with clearer contrast in Foundry's light and dark modes, in both the gold (local) and blue (global) themes.
- **Magenta** marks applied Visages, the selected layer and audiences. Green now only means "on".
- **New fonts chosen for legibility:** Atkinson Hyperlegible for the interface, with Sora for titles and Barlow Semi Condensed for values.

## Improvements

- **Region conditions notice regions that move:** an automation's region condition now reacts when a region is created, moved, resized or deleted over a token that doesn't move. Previously it waited until the token itself moved.
- **"Status effect" everywhere:** the interface now says "status effect" instead of "active effect".
- **Text fits better** at large font sizes, in French and right to left, checked by an automated layout test across every window.
- **Visage's windows are protected from Foundry's own styles,** which had added text shadows to tooltips, the wrong font to buttons and extra spacing to lists.

## Bug Fixes

- **Apply as Overlay / Apply as Identity** in a Global Library card's menu now applies the Visage to the selected tokens. Previously it did nothing, and the menu stayed open.
- **The Library only says a Visage was applied when it was,** and counts only the tokens it was applied to. Previously it said so even when the apply was refused.
- **Reverting a token, or leaving the scene, now stops sounds still waiting for their delay or still loading.** Previously such a sound could start playing after the token was reverted.

## Under the Hood

- **Each client draws its own view:** an overlay with an audience is shown on each client by overriding the token's prepared data, never by writing to the token. The token's data always holds the appearance most users see, and Visage stops anything from saving an illusion back to the token.
- **API:** `apply` takes an `audience` option, and new `setAudience`, `getAudience` and `isVisibleHere` methods manage audiences from macros. A new `visageViewChanged` hook fires on a client when what its user sees changes. See [[Advanced Features]].
- **Data:** a Visage can have a root `audience` (a region rule), and an applied layer can have an `audience` (only, except or region). Neither needs a migration: a Visage or layer without one is seen by everyone.
- **GM-routed changes:** a player's change waiting when a GM connects is sent to the new GM.
- **Migrations:** each data migration step now carries its own version.
- **The theme is generated** from colour tokens checked for contrast, and the fonts ship with their licences (SIL Open Font License), listed in the README.
- **Tests:** a new two-client audiences suite, and new layout checks for the HUD, the Library at narrow widths, Show to and the Editor's Audience view.

## Things to Know

- **Audiences aren't secret.** The audience and the hidden overlay are stored on the token, which every user's game receives. Someone who inspects the token's data can see them, just as with hidden tokens.
- **Other modules see the public appearance.** Modules that read a token's data (rather than what is drawn) see the token without overlays meant for only some tokens.
- **Animated sprite sheets** (*Dylan's Animated Tokens*) can't follow an audience: an illusion over a sprite-sheet token shows the token's own sheet.
- **A token shared at Observer** only sees illusions meant for it while its owner has it selected.
