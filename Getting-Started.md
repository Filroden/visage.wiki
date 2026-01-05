# Getting Started

This guide will walk you through installing Visage and creating your first transformation. By the end of this page, you will have created a specific look for a character (a **Visage**) and a generic effect for the world (a **Mask**).

## 1. Installation & Activation

1. Open the **Add-on Modules** tab in the Foundry VTT Setup screen.
2. Click the **Install Module** Button.
2. Search for **Visage** and click **Install**.
3. Launch your World.
4. Go to the **Game Settings** tab  **Manage Modules**.
5. Enable **Visage** and click **Save Module Settings**.

## 2. Creating a Local Visage (Identity)

Let’s create a "Wild Shape" or "Disguise" for a specific character. This is a **Local Visage** because it belongs to that specific Token (or Actor if the token is linked).

### Step 1: Open the Actor's Visage Gallery

You can access an Actor's Visage Gallery in three ways:

* **From the Token HUD:** Right-click a token on the canvas, click the **Visage Icon** (a stacked identity card), and select the **Edit/Gallery** button (the cog icon) at the top of the Visage Selector HUD window.

![Open Visage Gallery from the Token HUD](https://github.com/Filroden/visage/blob/main/images/v2/token_hud.png?raw=true)

* **From the Actor Sheet:** Click the **Visage** button in the window header of any open Actor sheet. It will either be in the header or inside the header's context menu depending on your system.

![Open Visage Gallery from the Actor sheet](https://github.com/Filroden/visage/blob/main/images/v2/actor-mode-appv1.png?raw=true)
or
![Open Visage Gallery from the Actor sheet](https://github.com/Filroden/visage/blob/main/images/v2/actor-mode-appv2.png.png?raw=true)

* **From the Sidebar:** Right-click an Actor in the sidebar and select **Visage**.

![Open Visage Gallery from the Sidebar](https://github.com/Filroden/visage/blob/main/images/v2/actor-mode-sidebar.png?raw=true)

### Step 2: Create a New Visage

1. Once the **Visage Gallery** is open, you will see it is empty (except for a "Default" card representing the token's current look).
2. Click the **Create New** button (+ icon).
3. The **Visual Editor** will open.

### Step 3: Configure the Appearance

Let’s make a simple change:

1. **Label:** Name it something distinct, e.g., *"Wolf Form"* or *"Disguise Kit"*.
2. **Image:** Click the file picker next to the image path and select a different token image.
3. **Scale (Optional):** Change the scale to `80` (smaller) or `120` (larger) to see how the preview updates.
4. **Click Save.**

You will now see a new card in the Gallery representing this form.

## 3. Applying the Visage

Now that the form exists, let's use it during gameplay.

1. Close the Gallery.
2. Right-click your token to open the standard Foundry **Token HUD**.
3. Click the **Visage Mask Icon**. This opens the **Selector HUD**.
4. You will see your new *"Wolf Form"* tile next to the *"Default"* tile.
5. **Click the Wolf Form tile.**

Your token instantly transforms to match the new settings. To return to normal, open the Selector HUD again and click **Default**.

## 4. Creating a Global Mask (Effect)

Now let’s create an effect that the GM can use on *any* token, like "Enlarge".

### Step 1: Open the Mask Library

1. Look at the **Scene Controls** (the toolbar on the left of the screen).
2. Click the **Token Controls** layer (the orange person icon).
3. Click the **Visage Library** tool (the domino mask icon).

![Open Mask Library from the Scene Controls](https://github.com/Filroden/visage/blob/main/images/v2/mask_scene_control.png?raw=true)

4. Notice the window is Blue (Masks) rather than Gold (Visages).

### Step 2: Create the Mask

1. Click **Create New**.
2. **Label:** Name it *"Enlarged"*.
3. **Image:** Leave this blank if you want to keep the token's original image.
4. **Height and Width:** Click the checkboxes and enter 2 in each input.
5. **Click Save.**

### Step 3: Applying the Mask

There are two ways to apply a Mask:

1. **Drag and Drop:** Drag the card from the Mask Library window directly onto any token on the canvas.
2. **Selection:** Select one or more tokens, then click the **Apply** (Tick/Play) button on the card in the Mask Library.

Because this is a **Mask**, it layers on top. If you apply *"Enlarged"* to your *"Wolf Form"*, you become a Large Wolf. If you revert to *"Default"*, you become a Large Human.

## Summary

* **Visage Gallery (Gold):** Where you define looks for specific characters.
* **Mask Library (Blue):** Where you define looks and effects for everyone.
* **Selector HUD:** Where you swap Visages and manage Masks during the game.

## Next Steps

Now that you understand the basics, explore the interface in more detail:

* [[The Visage Selector HUD]] - Learn how to manage the "Stack" and revert layers.
* [[The Editor (Creating Visages and Masks)]] - Learn about Wildcards, Video tokens, and Mirroring.