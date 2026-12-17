Automation tells Visage to watch the game and apply or remove the Visage by itself. To set it up, switch the **View** in the header of [[The Visage Editor]] to **Automation**.

![Visage Global Editor Automation view](https://raw.githubusercontent.com/wiki/Filroden/visage/images/global_editor_automation.png)

## How a Rule Works

Each Visage has one rule, written as a sentence: *"Apply this Visage while **all** (or **any**) of these are true, and remove it when they stop being true"*, followed by a list of conditions.

- **All or any:** Click **all** or **any** in the sentence. With **all**, every condition must be true for the Visage to apply. With **any**, one true condition is enough.
- **A state, not a moment:** The conditions describe a state rather than an event. The Visage stays applied for as long as the rule is true and is removed as soon as it stops being true. To react to a different situation (for example one look during combat and another once it ends), duplicate the Visage and give the copy its own conditions.
- **In words:** Underneath the conditions, the **In words** panel describes the whole rule in plain language (for example "Applied while the token is in combat and system.attributes.hp.value is at or below 50% of its maximum. Removed when that stops being true."). It updates as you edit, so you can check the rule reads the way you expect. The same description appears as a tooltip on the automation button of the Visage's card in the Visage Library.

## The Automation Header

- **Apply automatically:** The green power button switches automation on or off for this Visage. It is the same button shown on the Visage's card in the Visage Library, so you can also switch automation on or off there without opening the editor. While automation is off, you can still edit the rule; it just does not apply until you switch it back on.
- **Priority Level:** Decides what happens when several automated Visages apply to a token at the same time. For Identities, the one with the highest number wins. For Overlays, higher numbers are placed higher in the token's stack.

## Conditions

Add a condition with the **Attribute**, **Effect** or **Event** buttons under the list. Each condition is a short sentence you edit in place. Every condition has two buttons:

- **Switch on or off:** A switched-off condition is ignored by the rule, but kept so you can switch it back on later.
- **Delete condition:** Removes the condition.

### Attribute Conditions

Checks data stored on the actor (like hit points, armour class or name). The sentence reads: *[data path] read as [type] is [comparison] [value]*.

- **Actor Data Path:** The path to the data (for example `system.attributes.hp.value`). Click the button next to the field to open the **Attribute Picker**.
- **Read as:** Whether the data is **a number**, **text** or **true or false**. The rest of the sentence changes to match.
  - **Numbers** are compared with **at or below**, **below**, **equal to**, **not equal to**, **above** or **at or above**. A number stored as text (such as `"15"`) counts as a number; empty text and true or false don't. A number can be compared **(as a value)** or as a **percent** of a maximum. In percent mode, the sentence adds *"of [maximum path]"*: type the path of the maximum (for example `system.attributes.hp.max`) or leave it empty and Visage will find the maximum automatically.
  - **Text** is compared with **is**, **is not** or **contains**.
  - **True or false** is compared with **true** or **false**.

#### The Attribute Picker

The Attribute Picker shows a searchable list of the data stored on the actor, so you do not need to know the path in advance.

> *Note: The Attribute Picker only shows "base" attributes (data permanently saved on the actor). To use a "derived" attribute (a value the game system calculates while you play), find its path in your browser's console (`F12`) and type it into the data path field. See [[Tutorial 10]] for how to do this.*

### Effect Conditions

Checks the status effects on the token (Visage's name for Foundry's "Active Effects", which include statuses such as Prone as well as effects from spells and items). The sentence reads: *[status] or [effect name] is [applied / not applied]*.

- **Status Effect ID:** A list of your game system's status effects (like *Prone* or *Invisible*). It also includes the status effects on the actor of the token selected on the canvas (or, with no token selected, a local Visage's own actor), so a global Visage can use them too. A status the condition already uses always stays in the list, even after its effect ends.
- **Or Name of Status Effect:** If the effect you want is not in the list, leave the list on *Custom or None* and type the effect's exact name here.
- **Trigger State:** **applied** (the rule is true while the token has the effect) or **not applied** (the rule is true while it does not).

#### Testing a Value on the Status Effect

An Effect condition set to **applied** can also test a value stored on the status effect it matches, for example *"Blessed is applied, where the status effect's `flags.world.level` read as a number is at or above 3"*.

> **Note:** Not all game systems have values on their status effects. The Attribute Picker shows what yours do.

- **Add a test:** Click **Add a test on the status effect** at the end of the condition's sentence. The test reads like an [Attribute Condition](#attribute-conditions): a data path, what to read it as, a comparison and a value (a number can also be compared as a percent of a maximum).
- **The path is inside the status effect** (for example `flags.world.level` or `system.level`), with no prefix. Click the button next to the field to open the **Attribute Picker**, which lists the values on the status effects of the selected token's actor (or the Visage's own actor), with the ones this condition matches first. The path is read from whichever status effect matches the condition, not only the one you browsed.
- **When it's met:** The condition is met while at least one matching status effect passes the test. A status the token has without an effect behind it (rare, but some systems do this) has nothing to read, so it doesn't meet a condition with a test.
- **Remove the test:** Click the **✕** at the end of the test.

> **Note:** A test only makes sense for **applied**, so it's hidden while the condition is set to **not applied**. It isn't lost: switch back to **applied** and it reappears.

> **Tip:** A visual effect sized by a radius can read its radius from the effect that triggers the Visage, using an `@effect.` path. The first enabled **applied** Effect condition that matches the token's effects supplies them (with a test, only the matching effects that pass it). While the Visage stays applied, a change to that value resizes the effect where it is. See [[Effects]].

### Event Conditions

Checks something about the token or the scene. Choose the **Event Type**, and the rest of the sentence changes to suit it:

- **Combat Encounter:** Whether the token is in combat.
- **Token Elevation:** Compares the token's elevation with a value.
- **Token Facing:** Whether the token's rotation is between (or outside) two angles.
- **Scene Darkness:** Compares the scene's darkness level (from `0` to `1`) with a value, to follow day and night.
- **Scene Global Illumination:** Whether the scene's global illumination is on.
- **Scene Region:** Whether the token is inside (or outside) a region, chosen by the region's ID or name.
- **Targeted by Player:** Whether the token is targeted.
- **Time of Day:** Whether Foundry's world time is inside (or outside) a time window.
- **Scene Weather:** Whether a weather effect is active in the scene. Choose it from the list or type a custom weather ID.
- **Hide/Show Token:** Whether the token is hidden from players.

  > **Note:** This condition only reacts to the token being hidden or revealed after the Visage's automation is switched on, so it does not immediately apply to every hidden token on the scene.
