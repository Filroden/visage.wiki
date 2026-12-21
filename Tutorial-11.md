# Tutorial 11: For Some Eyes Only (Audiences)

**Goal:** Show an overlay to only some tokens. We will build four examples, from a simple illusion to an automated aura that each player only sees once their token is inside it. Along the way you will learn how to choose an audience as you apply a Visage, change it afterwards, check what each token sees, and build a region audience into a Visage. For a full description of the feature, see [[Audiences]].

## Prerequisites

- **Role:** Game Master (example 2 can also be done by a player)
- **Required Modules:** Visage. Example 4 also uses *Sequencer* and an effects library such as *JB2A*.
- **A scene with a few tokens:** some guards and NPCs owned by the GM, two or three player characters, and a monster for example 4.

## Concepts Covered

- Applying an overlay to only some tokens with **Show to**
- Using targeted tokens to choose an audience
- Hiding an overlay from some tokens with **Everyone except**
- Changing an audience after the overlay is applied
- Setting an audience for several tokens from the *Library*
- Checking what each token sees
- Building a region audience into a Visage in the *Editor's* **Audience** view
- Why an aura sized by a status effect needs an automation rule

## Before You Start: How to Check What a Token Sees

What you see depends on the token you have selected, just as with Foundry's vision:

- **Select a token** to see what it sees.
- **Release all tokens** (click an empty part of the canvas) to see the public appearance, which is what everyone sees unless an overlay was shown to "only" some tokens.

You'll use this to test every example. There's no need to log in as a player.

## Example 1: A Mind Illusion (Only)

*Aria has been charmed. To her, the guard, Dargrek, looks like her long-lost brother. Nobody else sees any change.*

![Tutorial 11, example 1 as seen in the Selector HUD](https://raw.githubusercontent.com/wiki/Filroden/visage/images/tutorial_11_01.png)

### Phase 1: Create the Overlay

1. **Open the Dargrek's Selector HUD:** Right-click Dargrek's token, then click the *Visage Icon* (a domino mask).
2. **Open its Local Library:** Click *Open the library* (the book icon) in the HUD's header.
3. **Create a new Visage:** Click the **+** button. In the *Editor*, set the **Label** to `Long-lost Brother` and set **Mode** to **Overlay**.

   > **Note:** Audiences are for overlays only. An identity is who the token is, so everyone sees it.

4. **Change the image:** Select the *Token Appearance* layer, tick **Image** and choose your brother's token art.
5. **Save** the Visage and close the Library.

### Phase 2: Apply It for Aria Only

1. **Target Aria's token:** Hover over Aria's token and press `T` (or right-click it and use Foundry's target button).
2. **Open Dargrek's Selector HUD** again. Your new overlay is on the **Apply** tab.
3. **Right-click the `Long-lost Brother` tile.** **Show to** opens beside it.
4. **Choose Only**, then click **Use targeted tokens**. Aria is ticked in the list, with a *Targeted* badge.
5. **Read the Shown line:** it says *image*. Nothing is left out, because this Visage only changes the image.
6. **Click Apply.**

### Testing It Out

![Tutorial 11, example 1 changing who sees it from the On this token tab](https://raw.githubusercontent.com/wiki/Filroden/visage/images/tutorial_11_01.gif)

- **Select Aria:** Dargrek is her brother.
- **Select Filroden:** Dargrek is a guard.
- **Release all tokens:** as the GM with nothing selected you see the public appearance, so Dargrek is a guard.
- **Open the guard's HUD** and go to the **On this token** tab. The overlay's row says *Seen by Aria*.

## Example 2: A Disguise Seen Through (Everyone Except)

*Sten has disguised himself as a member of the City Watch. It fools everyone, until Dargrek notices his boots are wrong.*

![Tutorial 11, example 2](https://raw.githubusercontent.com/wiki/Filroden/visage/images/tutorial_11_02.png)

This example can be done by Sten's player, as long as the GM hasn't turned off **Players can set audiences** (see [[Game Settings]]).

### Phase 1: Apply the Disguise to Everyone

1. **Create a Local Overlay** for Sten called `City Watch Uniform`, changing his image (as in example 1).
2. **Apply it** by clicking its tile in Sten's Selector HUD. With no audience chosen, everyone sees it.

### Phase 2: Guard 2 Sees Through It

1. **Open Sten's Selector HUD** and go to the **On this token** tab.
2. **Right-click the `City Watch Uniform` row.** **Show to** opens.
3. **Choose Except** and tick **Dargrek** in the list.
4. **Click Apply.** The overlay isn't applied again, so nothing flickers. The row now says *Hidden from Guard 2*.

   > **Tip:** You can change the audience as often as you like. Click the *Hidden from Dargrek* label to open Show to again.

### Testing It Out

- **Select Filroden or Aria:** Sten is in uniform.
- **Select Dargrek:** Sten is in his own clothes.
- **Release all tokens:** you see Sten in uniform. An "everyone except" overlay is part of the public appearance, because most tokens see it.

> **Note:** A player's Show to only lists the tokens they can see right now, and their labels only name those tokens. If Dargrek walks out of Sten's sight, Sten's player sees *Hidden from some tokens*, so nothing gives away where Dargrek has gone.

## Example 3: Several Tokens at Once, From the Library

*A hallucinogenic gas fills the room. To Aria, every guard looks like a nightmare. You want to apply the illusion to all the guards at once, without anyone else glimpsing it.*

![Tutorial 11, example 3](https://raw.githubusercontent.com/wiki/Filroden/visage/images/tutorial_11_03.png)

1. **Create a Global Overlay** called `Nightmare` in the *Global Library*, changing the image (see [[Tutorial 2]] for creating global Visages). Leave its sharing as **Private**: players don't need to apply it themselves.
2. **Select every guard** on the canvas.
3. **Target Aria's token.**
4. **Set the Library's audience first:** At the foot of the *Global Library*, click the button beside **Show overlays to:** (it says *Everyone*). Choose **Only**, click **Use targeted tokens**, then **Done**. The button now says *Only 1 token*.
5. **Click Apply** on the `Nightmare` card. Every selected guard gets the overlay, seen only by Aria.

Why set the audience first? If you applied the overlay to everyone and then narrowed it, every player would see the guards change for a moment. Choosing the audience before applying means only Aria ever sees it.

> **Note:** The bar stays set while the Library is open, so every overlay you apply from it uses that audience. It resets when the Library closes. Identities always ignore it, and so do Visages with their own region audience (example 4). You can also right-click a card's Apply button or its art to open Show to for just that Visage.

### Testing It Out

- **Select Aria:** every guard is a nightmare.
- **Select Filroden,** or release all tokens: they are guards.
- **Open the Token Manager** (the *Manage tokens* button). Each guard's row ends *1 with an audience*, in magenta, the colour Visage uses for audiences.

## Example 4: A Hidden Fear Aura (Tokens Inside Its Region)

*A demon radiates a fear aura. Each player should only see the aura once their own token is inside it, at the moment the game makes them roll. Its size comes from the status effect, and it should vanish when the effect ends.*

This is the most complete example. It combines three things: an automation rule, effects sized by a radius read from the status effect, and a region audience.

![Tutorial 11, example 4](https://raw.githubusercontent.com/wiki/Filroden/visage/images/tutorial_11_04.gif)

### What the Game System Needs to Provide

- **A status effect** for the aura on the demon's token (we'll call it `Fear Aura`).
- **A scene region attached to the demon's token** covering the aura. Some systems create and attach this region themselves when the status effect is applied (e.g., *Rolemaster Unified* names it after the effect). In other systems you can draw a region and attach it to the token in the region's settings.
- **Optionally, the aura's radius on the effect,** so the drawn aura matches the rules.

### Phase 1: Create the Overlay and Its Effects

1. **Create a Global Overlay** called `Fear Aura`.
2. **Add a visual effect** (the **+** button above the Layers list, then *Visual effect*). Choose an aura from your effects library, for example `jb2a.template_circle.aura.02.loop.large.pinkpurple`, and set **Loop** on and the **Layer Priority** to below the token.
3. **Size it by a radius:** Set **Size** to **Radius** and type a fallback radius (for example `15`, in the scene's units).
4. **Read the radius from the effect:** In **Read from**, click the picker button and choose the radius on the status effect. It fills in an `@effect.` path (in *Rolemaster Unified*, `@effect.system.radius`). See [[Effects]].
5. **Optionally add a second effect,** such as a ring at the aura's edge (`jb2a.token_border.circle.static.dark_red.001`), sized the same way.

### Phase 2: Add the Automation Rule

1. **Switch to the Automation view.**
2. **Add a Status Effect condition** for `Fear Aura`, active.
3. **Make sure the rule applies the Visage when it starts and removes it when it ends,** and that automation is switched on. See [[Automation]].

> **Why does this need automation?**
> An `@effect.` radius is read from the status effect that **triggered** the Visage. If you apply the Visage yourself, nothing triggered it, so there's no effect to read and the fallback radius is used. With an automation rule:
>
> - the radius comes from the right effect (if several match, the largest is used);
> - the aura grows or shrinks when the effect's radius changes, for as long as the Visage stays applied;
> - the aura disappears when the status effect ends.
>
> The automation decides **whether** the demon wears the aura. The audience decides **who sees it**.

### Phase 3: Set the Region Audience

1. **Switch to the Audience view.**
2. **Choose Tokens inside its region.**
3. **Name the region:** Type `Fear Aura`, or pick it from the suggestions. If the region doesn't exist yet (it often doesn't until the effect is applied), just type its name. Leave the field empty to use any region attached to the knight.
4. **Read the In words box,** which describes the rule in a sentence, and the **What an audience can change** list. Both effects have a tick. If you had added a light to the Visage, it would be listed as *left out for everyone*.
5. **Save** the Visage.

### Testing It Out

1. **Apply the `Fear Aura` status effect to the demon** using your system's normal tools. The automation applies the Visage, and the system creates the region.
2. **Release all tokens:** as the GM you see the aura, so you always know where it is.
3. **Select Bob the Bard, outside the aura:** no aura.
4. **Move Bob into the aura:** the aura appears as he enters, and disappears again if he leaves.
5. **Open the demon's Selector HUD:** the overlay's row says *Seen inside its region*.
6. **Remove the status effect:** the aura is gone for everyone.

## Pro-Tips & Creative Ideas

- **Check before you apply:** **Show to** always lists what a Visage will show and what it will leave out. An audience can change how a token looks (image, opacity, name, ring, effects and sounds), never how it works (size, disposition, light, rotation lock, portrait, filters). See [[Audiences]].
- **Familiars and summons:** Audiences are tokens, not players. An illusion shown only to Aria's character won't appear when her player selects her familiar.
- **The GM's view:** As GM, select a token to see exactly what it sees. It's the quickest way to roleplay a room where some guards are fooled and some aren't.
- **In macros:** **Copy Macro API** in a card's menu gives you the command to apply a Visage. Add an audience to it, for example `{ audience: { only: "targets" } }`. See [[Audiences]].
