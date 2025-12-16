# Visage Module: Public API Documentation

The **Visage** module exposes a public API that allows other modules, system macros, or advanced users to programmatically interact with its core functionality, such as switching actor forms.

The API is accessible via `game.modules.get('visage').api`.

-----

## Accessing the API

To access any of the functions described below, you must first get a reference to the API object:

```javascript
const visageAPI = game.modules.get('visage')?.api;

if (!visageAPI) {
    console.error("Visage API is not available.");
    return;
}
// Now you can call the functions, e.g., visageAPI.setVisage(...)
````

-----

## API Methods

### 1\. setVisage

The core function to switch the specified Token to the specified appearance form and apply its configured overrides.

| Parameter | Type     | Description                                                                                                                                                                                |
| :-------- | :------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `actorId` | `string` | The ID of the Actor document associated with the token. |
| `tokenId` | `string` | The ID of a specific Token on the canvas to update immediately. |
| `formKey` | `string` | The unique identifier (UUID) of the appearance form to switch to (e.g., `"a1b2c3d4e5f6g7h8"`). Use the string literal `"default"` to switch to the Token's captured default image, name, scale, and disposition. |

**Signature:**

```typescript
(actorId: string, tokenId: string, formKey: string): Promise<boolean>
```

**Returns:**

* `Promise<true>` on success.
* `Promise<false>` if the Actor, Token, or the specified `formKey` is not found, or if the update fails.

**Details:**

This function updates the token's `name`, `texture.src`, `texture.scaleX`, `texture.scaleY`, `width`, `height`, `disposition` and dynamic `ring`configuration based on the data saved for the specified `formKey`. If the `formKey` is `"default"`, it restores the values captured automatically by Visage. If the configured disposition for the form is set to `"Default (No Change)"` (`null` internally), the token's disposition will *not* be modified by this call when switching to that form. If the saved visage has a blank name or image path, this function will automatically use the token's captured default name/image instead.

**Example:** Switch a specific token to a 'Wolf' form

```javascript
visageAPI.setVisage("actor-id-12345", "token-id-67890", "a1b2c3d4e5f6g7h8");
```

### 2\. getForms

Retrieves a standardised array of all available alternate visages for a given Actor.

| Parameter | Type     | Description                          |
| :-------- | :------- | :----------------------------------- |
| `actorId` | `string` | The ID of the Actor document to query. |
| `tokenId` | `string` (optional) | The ID of a specific Token. If provided, its defaults will be used for fallbacks. If omitted, the Actor's prototype token data will be used instead. |

**Signature:**

```typescript
(actorId: string, tokenId?: string): Array<object> | null
```

**Returns:**

* An `Array` of visage objects, where each object has the following structure:
  * `key` (string): The internal unique identifier (UUID) for the visage.
  * `name` (string): The resolved display name. If the visage had a blank name, this will be the default name (either from the token or the prototype).
  * `path` (string): The resolved image file path. If the visage had a blank path, this will be the default image path.
  * `scale` (number): The configured scale factor for the visage (e.g., `1.0`, `1.2`, `-0.8`).
  * `disposition` (number | null): The configured disposition override value (`1`: Friendly, `0`: Neutral, `-1`: Hostile, `-2`: Secret) or `null` if the visage is set to "Default (No Change)".
  * `ring` (object | null): The Dynamic Ring configuration object. Contains { `enabled`, `subject`, `colors`, `effects` }. Returns null or an empty object if no ring overrides are set.
  * `width` (number): The token's width in grid spaces (e.g., 1).
  * `height` (number): The token's height in grid spaces (e.g., 2).
* Returns `null` if no alternate forms are defined or the Actor is not found.

**Example 1: Using only an Actor ID**

```javascript
// This will use the actor's prototype token for fallbacks
const forms = visageAPI.getForms("actor-id-12345");

// forms might look like:
// [ 
//   { 
//     key: "a1...", 
//     name: "Wolf", 
//     path: "path/to/wolf.webp", 
//     scale: 1.2,
//     width: 1,
//     height: 1,
//     disposition: -1,
//     ring: { enabled: false } // Ring explicitly disabled
//   }, 
//   { 
//     key: "b2...", 
//     name: "Spectral Form", 
//     path: "path/to/ghost.webp", 
//     scale: 1.0,
//     width: 2,
//     height: 2,
//     disposition: -2, // Secret
//     ring: { 
//        enabled: true, 
//        colors: { ring: "#00FF00", background: "#000000" }, 
//        effects: 2 // Pulse
//     } 
//   } 
// ]

```

### 3\. isFormActive

Checks if the specified appearance form is currently active on a specific Token.

| Parameter | Type     | Description                                                                 |
| :-------- | :------- | :-------------------------------------------------------------------------- |
| `actorId` | `string` | The ID of the Actor document associated with the token.                     |
| `tokenId` | `string` | The ID of the token on the canvas to check.                                 |
| `formKey` | `string` | The unique identifier (UUID) of the appearance form to check (e.g., `"default"`, `"a1b2c3..."`, etc). |

**Signature:**

```typescript
(actorId: string, tokenId: string, formKey: string): boolean
```

**Returns:**

* `true` if the token's currently applied form key matches the one provided, otherwise `false`.

**Example:**

```javascript
if (visageAPI.isFormActive("actor-id-12345", "token-id-67890", "a1b2c3d4e5f6g7h8")) {
    console.log("The token is in its default form.");
}
```

### 4\. resolvePath

A utility function to resolve a file path that may contain a Foundry VTT wildcard (`*`) into a single, concrete image path. This is primarily used for displaying a single image in UI previews.

| Parameter | Type     | Description                                |
| :-------- | :------- | :----------------------------------------- |
| `path`    | `string` | The file path (which may include a wildcard). |

**Signature:**

```typescript
(path: string): Promise<string>
```

**Returns:**

* A `Promise` that resolves to the concrete file path. If the path does not contain a wildcard, the original path is returned. If resolution fails (e.g., no matching files), the original path is returned as a fallback.

**Example:**

```javascript
const wildcardPath = "path/to/images/*.webp";
const resolved = await visageAPI.resolvePath(wildcardPath);
// resolved might be: "path/to/images/wolf-03.webp"
```

-----

## Note on Token vs. Actor IDs

The Visage API methods generally require both an `actorId` and a `tokenId` because the custom visage configurations are stored on the Actor Document, but the visual changes (image, name, scale, disposition) must be applied to the specific Token Document on the canvas. The currently active form is also tracked per-token.

The Visage API methods like `setVisage` and `isFormActive` require both an `actorId` and a `tokenId` because the custom visage configurations are stored on the Actor Document, but the visual changes (image, name, scale, disposition) must be applied to the specific Token Document on the canvas. The currently active form is also tracked per-token. The `getForms` method is an exception, as it can function with just an `actorId` (falling back to prototype token data), but providing a `tokenId` will yield more accurate results for default values.

You can reliably get both IDs from any selected Token instance (`token`) on the canvas using:

```javascript
const tokenId = token.id;
const actorId = token.actor.id; // Works for both linked and unlinked tokens
```