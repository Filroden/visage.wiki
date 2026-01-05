The **Editor** is where you define the look and feel of your transformations. Whether you are creating a specific look for a character (Visage) or a generic effect for the world (Mask), the interface is unified, giving you full control over every cosmetic aspect of the token.

## 1. The Interface Layout

The editor is divided into three distinct columns, allowing you to configure metadata, core appearance, and ring effects simultaneously.

![The Editor interface layout](https://github.com/Filroden/visage/blob/main/images/v2/mask_editor.png.png?raw=true)

### Column 1: Preview & Identity

* **Live Preview:** The top of this column displays a real-time card preview of your settings. As you adjust options (like scale, ring colour, or disposition), this card updates instantly, allowing you to visualiSe the result before saving.
* **Label:** The display name of the Visage/Mask (e.g., "Wolf Form" or "Invisibility"). This is just to help you find it. It is not applied to the token.
* **Category:** Use this to group items in the Gallery/Library (e.g., "Dispositions", "Outfits", "Conditions").
* **Tags:** Add searchable keywords to help find this item later (e.g., "Beast", "Fire", "Illusion").

### Column 2: Appearance

This section controls the standard token properties:

* **Name Override:** Changes the text displayed on the token's nameplate. This is perfect for disguises (e.g., an NPC named "Strahd" using a visage to appear as "Vasili").
* **Image Path:** The file path to the token artwork. This supports static images (`.png`, `.webp`), video files (`.webm`, `.mp4`), and **Wildcards** (see below).
* **Scale:** Adjusts the visual zoom of the artwork inside the token frame. Great for creating the illusion of size.
* **Mirroring:** Flips the image Horizontally or Vertically. Useful for facing tokens left/right.
* **Disposition:** Overrides the token's border colour:
  * **Friendly:** Green
  * **Neutral:** Yellow
  * **Hostile:** Red
  * **Secret:** Purple (Appears as owner's default to them, but has no border for others).
* **Dimensions:** Changes the physical grid size of the token (e.g., setting Width/Height to `2` makes the token take up a 2x2 space, effectively "Enlarging" it).

### Column 3: Dynamic Ring

This section provides full control over the Foundry Dynamic Token Ring system:

* **Enable Ring:** Checking this box activates the dynamic ring for this Visage.
* **Colours:** Customise the **Ring Colour** (the glowing band) and the **Background Colour** (the fill behind the token).
* **Subject Texture:** *Advanced Feature.* You can set a separate image for the ring subject than the main token image.
* **Subject Scale:** Adjusts how large the token appears within the ring boundary.
* **Effects:** Checkboxes to apply one or more special ring animations:
  * **Pulse:** The ring throbs rhythmically.
  * **Gradient:** Applies a colour gradient to the ring which spins slowly.
  * **Wave:** A ripple effect travels from the centre to the edge of the ring.
  * **Invisibility:** Masks the token subject, often used for stealth effects.

## 2. Advanced Features

### Wildcards

Visage supports standard wildcard matching to randomise appearances. If you point a Visage to a folder using `*`, it will select a random image from that folder every time the Visage is applied.

* **Pattern:** Use `*` to match any string of characters and `?` to match any single character.
* **Example:** `tokens/wolves/wolf_*.png`
* **Result:** Randomly selects `wolf_01.png`, `wolf_black.png`, `wolf_alpha.png`, etc. but not "Werewolf_01.png".

### Video Tokens

You can use animated files (`.webm`, `.mp4`) in the Image Path field. The **Live Preview** card and the token on the canvas will automatically play the animation.

### Partial Overrides (Inheritance)

When creating a **Mask**, you do not need to fill in every field. Masks uses a "Transparency" system:

* **If a field is left blank, the token keeps its current value.**
  * **Example:** If you create a Mask called "Bloodied" and *only* set the **Ring Colour** to Red, applying it to a token will turn its ring red but keep its original Image, Name, and Scale intact.
  * **Example:** If you create a Mask called "Giant Size" and *only* set the **Dimensions** to `3x3`, applying it will make the token Huge, but keep its original artwork.

If more than one mask changes the same field, the one at the top of the stack "wins".

This allows you to create versatile effects that stack on top of any token.