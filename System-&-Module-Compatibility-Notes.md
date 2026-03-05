## Systems

### Pathfinder 2e (PF2E) Compatibility

In the PF2E system, a token's dimensions and image scale are strictly locked to the Actor's statistics to ensure game rules (like reach, flanking, and emanations) work correctly.

If the "Specific System Overrides" game setting is enabled by the GM, then the module handles this lock for you:

* **Automatic Unlock**: If you apply a Visage that modifies the **Dimensions (Width/Height)** or **Scale**, Visage will temporarily unlock the token to allow the transformation.
* **Automatic Restoration**: If you remove that Visage, or edit the stack so that no active layers are modifying the size, Visage will **re-enable the lock**.
  * **Note**: This immediately returns control to the PF2E system, which will snap the token back to the correct size for the Actor.

## Modules

### Baileywiki's Mass Edit and Scenescapes

**Currently Visage does not work well if Mass Edit is enabled because of the way Mass Edit needs to handle token appearances to support Scenescapes. An update to Visage will be released to fix this.**

### Tokenizer

Visage accepts Tokeniser filenames (which use cache busters after the file type).