The **Selector HUD** is your primary tool for controlling token appearance during gameplay. It is designed to be lightweight and fast, allowing you to swap forms or remove effects without opening a configuration window and changing settings each time.

To access the Visage Selector HUD, right-click any token you own on the canvas to open the standard Foundry Token HUD, then click the **Visage Icon**.

![Token HUD showing the Visage icon](https://github.com/Filroden/visage/blob/main/images/v2/token_HUD.png?raw=true)

## 1. The Visage Tiles and Mask Stack

The main area of the Visage Selector HUD displays a grid of all **Local Visages** (Identities) available to that character. These represent the "Base Forms" the character can assume.

### The Visage Tiles

Each tile is a live preview of what the token will look like if you click it.

* **Default Tile:** The first tile is always the **Default** form. Clicking this returns the token to its original (or prototype) appearance (stripping the active Visage but keeping any active Masks).
* **Live Preview:** The image shown is not just a thumbnail; it renders the actual token art, including any **Dynamic Ring** effects (Pulse, Wave, etc.) and video animations. It also shows the token at the selected opacity (against a chequerboard background to help see it is active).

### Badges & Indicators

To help you identify forms at a glance, tiles display "Chips" and "Badges" around the border to indicate specific data changes.

![Visage Tiles showing chips and badges](https://github.com/Filroden/visage/blob/main/images/v2/visage_selector_hud_chips.png?raw=true)

* Top left corner: **Default** The top left tile is always the Default and shows a gold icon.
* Top border: **Scale/Dimensions:** If a form changes the token's size (e.g., `2x2`) or scale (e.g., `150%`), a small chip will appear showing the new values. If the size is standard (`1x1`, `100%`), this chip is hidden to reduce clutter.
* Top right corner: **Active Visage** A green icon is shown in the top right corner of the Visage currently applied to the token.

* Middle left border: **Rotation Lock**: If the token image has its rotation locked.
* Centre: **Token Preview and Token Name** A preview of the token image and any Dynamic Ring will be shown, along with the token name that will be applied to the token.

* Bottom left corner: **Random Image** If your image includes wildcards an icon will show in the bottom left corner. Applying this Visage again will choose a random image matching your wildcard settings.
* Bottom border: **Disposition:** If a disposition is set it will be shown here in in the usual Foundry colours.
* Bottom right corner: **Flip/Mirror** If a Horizontal or Vertical flip has been applied, a purple icon will appear in the bottom right corner.

## 2. The Active Mask Stack

Above the grid is the **Active Stack**. This list displays any **Masks** currently layered on top of the token. Remember: Masks are "Overrides", they sit on top of your Identity.

### Managing Masks

* **Viewing Effects:** Each item in the stack shows the Mask's name.
* **Removing a Mask:** Click the **X** (Remove) button next to a specific mask to remove just that effect. The token will instantly update, recalculating its appearance based on the remaining layers.
* **Removing all Masks:** Click the **Remove All Masks** button below the list of Masks to remove all Masks from the token.

### Restore Default Token

If you want to reset the token to their "True Form":

* Click the **Default Visage** (top left tile) and click the **Remove All Masks** button.

## 3. Quick Actions

The header of the HUD provides quick access to deeper configuration:

* **Visage Gallery:** Clicking the **Cog** icon opens the full **Visage Gallery** for this token, allowing you to create new forms or edit existing ones.