**Audiences** let an overlay be seen by only some tokens. Everyone else sees the token as it really is. Use them for illusions that live in one character's mind, disguises that some characters have seen through, and auras that stay hidden until you step inside them.

This page describes how audiences work. For worked examples, from a simple illusion to a hidden aura, see [[Tutorial 11]].

![Show to, choosing who sees an overlay](https://raw.githubusercontent.com/wiki/Filroden/visage/images/audiences_show_to.png)

## The Kinds of Audience

| Audience | Who sees the overlay | Set from |
| :--- | :--- | :--- |
| **Everyone** (the default) | Every token, as with any Visage | |
| **Only** these tokens | The tokens you choose, and nobody else | Show to, in the Selector HUD or the Library |
| **Everyone except** these tokens | Every token but the ones you choose | Show to, in the Selector HUD or the Library |
| **Tokens inside its region** | Tokens inside a region attached to the token wearing the overlay | The Editor's **Audience** view |

**Only** and **Everyone except** belong to one use of a Visage: you choose them when you apply it, and they stay with that overlay on that token. **Tokens inside its region** belongs to the Visage itself: it is set in the Editor, and applies however and wherever the Visage is applied.

An audience is a set of **tokens**, not players. This matters when a player owns several tokens (a character and a familiar, say), or when the GM runs a room full of guards: each token can see something different.

## Overlays Only

Only overlays can have an audience. An identity is who the token is, so everyone sees it. If you try to give an identity an audience, Visage tells you why and suggests an overlay instead:

> Identities are seen by everyone. Use an overlay to show something to only some tokens.

## What an Audience Can Change

An audience changes how a Visage **looks**, never how the token **works**. Each user's screen can draw the token differently, but the board is shared: if a token were three squares wide on one screen and one square wide on another, movement and measurement would break.

| Can be shown to the audience | Can't be shown, so nobody gets it |
| :--- | :--- |
| Image (with its scale, mirroring, anchor and fit) | Size |
| Opacity | Disposition |
| Name | Light |
| Dynamic ring | Rotation lock |
| Visual effects (*Sequencer*) | Portrait |
| Sounds (*Sequencer*) | *Token Magic FX* filters |
| | Animated sprite sheets (*Dylan's Animated Tokens*) |

When a Visage with an audience also changes something in the right-hand column, that part is **left out for everyone**: nobody gets it, not even the audience. The overlay keeps it, so showing the overlay to everyone again brings it back.

Visage tells you about this before you apply anything:

- **Show to** lists what will be **Shown** and what will be **Left out** for the Visage you are applying.
- On the **On this token** tab of the Selector HUD, the audience label's tooltip names anything left out.
- If a Visage only changes things that are left out (a light, say), Show to is disabled and says why, for example "This Visage only changes light, which everyone shares."
- The Editor's **Audience** view lists every change the Visage makes with a tick or a warning. See [[The Visage Editor]].

## Who Is Looking

What a user sees depends on the token they are looking through, the same way Foundry's vision works:

- **A player with a token selected** sees what that token sees. With several tokens selected, an overlay shows if **any** of them is in its audience. Selecting a different token changes the view at once, on that player's screen only.
- **A player with nothing selected** sees through the tokens with sight whose actor they **own**.
  > **Note:** A token shared with players at *Observer* doesn't count here. Foundry still lets observers look through it, but for audiences it only counts while its owner has it selected. This stops one player from glimpsing an illusion meant for another player's character.
- **The GM with nothing selected** sees the **public appearance**: overlays shown to everyone or to "everyone except" some tokens are drawn, and overlays shown to "only" some tokens are not. Region overlays are the exception: the GM sees every one of them, so you can see where your auras are.
- **The GM with a token selected** sees what that token sees. Select a guard to check whether the illusion fools them, then release it to see the public appearance again.

Effects and sounds follow the same rules: each screen plays an overlay's effects only while that user can see it.

## Applying With an Audience

Choosing the audience **before** applying means nobody else ever glimpses the illusion.

### In the Selector HUD

- **The "Show overlays to" bar** at the foot of the **Apply** tab sets the audience for every overlay you apply while the HUD is open. It resets when the HUD closes. Identities, and Visages with their own region rule, ignore it.
- **Right-click an overlay's tile** to open Show to for that Visage, with its own **Apply** button.

### In the Library

- **The "Show overlays to" bar** at the foot of the Library works the same way, for every overlay you apply from the Library while it is open.
- **Right-click a card's Apply button or its art** to open Show to for that Visage, with its own **Apply** button.
- In the Global Library, Visages are applied to the tokens selected on the canvas. With no tokens selected, Show to lists the scene's tokens so you can set the bar first.

### Show to

![Show to](https://raw.githubusercontent.com/wiki/Filroden/visage/images/audiences_show_to.png)

- **Everyone / Only / Except:** Choose the kind of audience.
- **Use targeted tokens:** Ticks the tokens you have targeted. Targeting is the quickest way to point at other tokens in Foundry.
- **Tokens on this scene:** Tick the tokens to include (or, with **Except**, to leave out). Badges show which token is wearing the overlay, which tokens are targeted, and who owns each token. A player only sees the tokens they can see right now (including through senses such as tremorsense, but never tokens the GM has hidden); the GM sees every token.
- **Shown / Left out:** What this Visage will show to the audience and what it will leave out for everyone.

## Changing an Audience Later

Open the token's Selector HUD and go to the **On this token** tab. An overlay with an audience shows who sees it under its name, for example "Seen by Guard 1" or "Hidden from Guard 2". Click that label, or right-click any overlay's row, to open Show to and change the audience. The overlay isn't applied again, so its effects carry on.

A player's labels only name tokens that player can see right now. Tokens out of view are neither named nor counted, so a label never gives away a token the player can't see. With none in view, it reads "Seen by some tokens" or "Hidden from some tokens".

Applying the same Visage again keeps the audience it had, unless you choose a new one.

## Region Audiences

A **region audience** shows an overlay to the tokens inside a region attached to the token wearing it. It is made for auras that a game system draws as a scene region: the aura appears to a player at exactly the moment their token enters it.

- **Set it in the Editor:** Open the Visage, choose the **Audience** view, and choose **Tokens inside its region**. See [[The Visage Editor]].
- **The region name:** Type the name of the region, or pick it from the suggestions (for a Local Visage, the regions attached to its own token; for a Global Visage, the regions on the current scene attached to any token). Leave it empty to use **any** region attached to the token. The region doesn't need to exist yet: many systems only create it when the status effect is applied.
- **Only the token's own regions:** Visage only looks at regions attached to the token wearing the overlay (Foundry's region attachment). Two monsters with auras of the same name don't interfere with each other.
- **Inside means what Foundry means:** Visage uses Foundry's own test of which tokens are inside a region, so odd shapes and elevation limits work as the game system expects.
- **Until the region exists,** only the GM sees the overlay.
- **On the token**, the overlay's row in the Selector HUD reads **Seen inside its region**, and its card in the Library and Selector HUD shows a region icon. The rule belongs to the Visage, so change it in the Editor rather than with Show to.

Visage refuses to save a region audience on an identity, or on a Visage with nothing an audience can be shown. The rule is kept while you edit, so switching the Visage back to an overlay (or choosing **Everyone**) fixes it.

> **Tip:** Region audiences pair well with automation and with effects sized by a radius read from a status effect. See [[Tutorial 11]], example 4.

## Players and Audiences

Players can set audiences on overlays applied to tokens they own, unless the GM turns this off with the **Players can set audiences** setting (see [[Game Settings]]). With it off, Show to is disabled for players and says the GM has turned it off. A Visage's own region rule always applies, whoever applies it.

The GM can see and remove any overlay, whatever its audience.

## Things to Know

- **Not a secret.** The audience and the hidden overlay are stored on the token, which every user's game receives. Someone who inspects the token's data can see them. This is normal for Foundry (hidden tokens work the same way).
- **Other modules see the public appearance.** The token's data holds what most users see. An overlay shown to only some tokens is drawn on their screens alone and never written to the token's data, so modules that read the data (rather than what is drawn) see the token without it.
- **Audiences belong to one scene.** An audience lists tokens on the scene of the token wearing the overlay.

## In Macros

The API takes an audience when applying a Visage, and can change one later:

```javascript
const api = game.modules.get("visage").api;

// Apply an overlay that only the targeted tokens see
await api.apply(token.id, "visageId", { audience: { only: "targets" } });

// Hide an applied overlay from two tokens
await api.setAudience(token.id, "visageId", { except: [guard1.id, guard2.id] });

// Show it to the tokens inside the token's region called "Fear Aura"
await api.setAudience(token.id, "visageId", { region: "Fear Aura" });

// Show it to everyone again
await api.setAudience(token.id, "visageId", null);
```

`only` and `except` take token ids, token documents, tokens on the canvas, or `"targets"` for your targeted tokens. `{ region: true }` means any region attached to the token. See [[Advanced Features]] for the rest of the API.
