This guide will walk you through installing the module and creating your first Visages. By the end of this page, you will have created a specific look for a character (an **Identity**) and a generic effect (a **Overlay**).

## 1. Installation & Activation

1. Open the **Add-on Modules** tab in the Foundry VTT Setup screen.
2. Click the **Install Module** Button.
3. Search for **Visage** and click **Install**.
4. Launch your World.
5. Go to the **Game Settings** tab  **Manage Modules**.
6. Enable **Visage** and click **Save Module Settings**.

## 2. Creating a Local Identity

Let’s create a "Wild Shape" or "Disguise" for a specific character. This is a **Local Visage** because it belongs to that specific Token (or Actor if the token is linked).

<video src="https://raw.githubusercontent.com/Filroden/visage/main/images/v3/create_wolf_form.mp4" 
       controls="controls" muted="muted" playsinline="playsinline" 
       style="max-width: 100%; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.3);">
</video>

### Step 1: Open the token's Visage Local Library

You can access an token's Visage Local Library in three ways:

* **From the Token HUD:** Right-click your token on the canvas, click the **Visage Icon** (a domino mask), and select the **Configure** button (the cog icon) at the top of the Visage Selector HUD.

  ![Open Visage Local Library from the Token HUD](https://github.com/Filroden/visage/blob/main/images/v3/local_library_token_control.png?raw=true)

* **From the Actor Sheet:** Click the **Visage** button in the window header of any open Actor sheet. It will either be in the header or inside the header's context menu depending on your system.

  ![Accessing Local Library via Actor Sheet](https://github.com/Filroden/visage/blob/main/images/v3/actor_mode_appv1.png?raw=true)\
  ![Accessing Local Library via Actor Sheet](https://github.com/Filroden/visage/blob/main/images/v3/actor_mode_appv2.png?raw=true)

* **From the Sidebar:** Right-click an Actor in the sidebar and select **Visage**.

  ![Accessing Local Library via Actor Sidebar](https://github.com/Filroden/visage/blob/main/images/v3/actpr_mode_sidebar.png?raw=true)

### Step 2: Create a new Visage

1. Once the **Visage Local Library** is open, you will see it is empty.
2. Click the **Create New Local Layer** button.
3. The **Visage Editor** will open.

### Step 3: Configure the Visage

Let’s make a simple change:

1. **Reset**: By default, when you create a new Local Visage, it will use the your token's default settings. For this tutorial, click 'Reset Settings' to make sure we start with a blank slate.
2. **Label:** Name it something distinct, e.g., *"Wolf Form"* or *"Server Disguise"*. This is the name that will only appear in the Library.
3. **Mode:** Make sure the mode is set to "Identity" so that this Visage is applied as a change to the base token rather than as an overlay.
4. **Image:** On the Appearance tab to the side of the preview stage, click the checkbox next to Image and click the file picker next to the image path. Find your chosen new look.
5. **Scale (Optional):** Change the scale to `80` (smaller) or `150` (larger) to see how the preview updates.
6. **Click "Save Local Layer":** The power of Visage is that any setting you do not set allows that Visage to inherit the property from the default token settings. So if you do not set name, or disposition, etc. it will just use the existing token's settings.

   ![Wolf Form settings](https://github.com/Filroden/visage/blob/main/images/v3/wolf_form.png?raw=true)

You will now see a new card in the Local Library representing this form.

### Step 4: Applying the Visage

Now that the form exists, let's use it during gameplay.

1. Close the Gallery.
2. Right-click your token to open the standard Foundry **Token HUD**.
3. Click the **Visage Mask Icon**. This opens the **Selector HUD**.
4. You will see your new *"Wolf Form"* tile next to the *"Default"* tile.
5. **Click the Wolf Form tile.**

Your token instantly transforms to match the new settings. To return to normal, open the Selector HUD again and click **Default**.

## 3. Creating a Global Overlay

Now let’s create an effect that the GM can use on *any* token, like "Enlarge".

<video src="https://raw.githubusercontent.com/Filroden/visage/main/images/v3/create_enlarge_overlay.mp4" 
       controls="controls" muted="muted" playsinline="playsinline" 
       style="max-width: 100%; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.3);">
</video>

### Step 1: Open the Visage Global Library

1. Look at the **Scene Controls** (the toolbar on the left of the screen).
2. Click the **Token Controls** layer (the orange person icon).
3. Click the **Visage's GLobal Library** tool (the domino mask icon).
4. Notice the window is 🔵 Blue (for Global) rather than 🟡 Gold (Local).

   ![Open Visage Global Library from the Scene Controls](https://github.com/Filroden/visage/blob/main/images/v3/global_library_scene_control.png?raw=true)

### Step 2: Create the Overlay Visage

1. Click **Create New Global Layer** button.
2. **Label:** Name it *"Enlarge"*.
3. **Image:** Leave this blank if you want to keep the token's original image.
4. **Height and Width:** Click the checkboxes and enter 2 in each input.
5. **Click "Save Global layer":** Again, anything left blank will inherit its settings. As an Overlay, it will inherit from any Overlay already under it in the stack, or from an Identity (if one is applied) or, finally, from the token's default settings.

   ![Enlarge settings](https://github.com/Filroden/visage/blob/main/images/v3/enlarge.png?raw=true)

### Step 3: Applying the Overlay

There are two ways to apply a Overlay:

1. **Drag and Drop:** Drag the Visage card from the Global Library window directly onto any token on the canvas.
2. **Selection:** Select one or more tokens, then click the **Apply** (Tick/Play) button on the card in the Visage Global Library.

Because this is a **Overlay**, it layers on top. If you apply *"Enlarge"* to your *"Wolf Form"*, you become an even larger wolf (see how the Wolf_form's 150% scale is preserved). If you revert the token to *"Default"*, you are still Enlarged until you remove the Overlay.

## Note: Ghost Edit Protection

If you try to edit your token settings normally while a Visage is active, Visage will temporarily revert the token so you edit the token's default settings, not the Visage. See [[Advanced Features]] for details.
