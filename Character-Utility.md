The Character utility provides helper functions for managing and interacting with character data in SillyTavern.

## Table of Contents

- [CharacterUtil Class](#characterutil-class)
- [Methods](#methods)
- [Examples](#examples)

## CharacterUtil Class

A utility class for managing character-specific data and actions.

### Constructor

```typescript
new CharacterUtil()
```

The default instance is available as `characterUtil`.

## Methods

- `getCharacterByGuid(guid)`: Retrieves a character by its unique GUID.
- `getCurrentCharacter()`: **(Deprecated)** Gets the currently selected character. It's recommended to use `getCurrentCharacterGuid` and `getCharacterByGuid` for better stability.
- `getCurrentCharacterGuid()`: Gets the GUID of the currently selected character.
- `getOrGenerateCharacterGuid(character)`: Gets the GUID for a character, generating and binding one if it doesn't exist.
- `getCharacterMetadata(guid)`: Gets the entire extension metadata object for a character by its GUID.
- `setCharacterMetadataValue(guid, key, value)`: Sets a specific key-value pair in a character's metadata.
- `getCharacterMetadataValue(guid, key)`: Gets a specific value from a character's metadata by key.
- `removeCharacterMetadata(guid, key)`: Removes a specific key from a character's metadata.
- `updateCharacterMetadata(guid, updates)`: Updates multiple key-value pairs in a character's metadata at once.
- `clearCharacterMetadata(guid)`: Clears all metadata for a character except for the GUID.
- `hasCharacterMetadataKey(guid, key)`: Checks if a specific key exists in a character's metadata.

## Examples

### Getting the Current Character

```typescript
import { characterUtil } from 'sillytavern-utils';

async function logCurrentCharacter() {
    const guid = await characterUtil.getCurrentCharacterGuid();
    if (guid) {
        const character = await characterUtil.getCharacterByGuid(guid);
        if (character) {
            console.log('Current character:', character.name);
            console.log('Description:', character.description);
        }
    } else {
        console.log('No character is currently selected.');
    }
}

logCurrentCharacter();
```

### Working with Character Extension Data

This example demonstrates how to save and retrieve custom data associated with a character using their GUID and the new
metadata functions.

```typescript
import { characterUtil } from 'sillytavern-utils';

async function manageCharacterNotes() {
    const guid = await characterUtil.getCurrentCharacterGuid();
    if (!guid) {
        console.log('No character selected.');
        return;
    }

    const noteKey = 'my_custom_notes';
    const newNote = 'This character has a secret alliance with the rebels.';

    // Set a custom note using the new metadata function
    await characterUtil.setCharacterMetadataValue(guid, noteKey, newNote);
    console.log('Note saved.');

    // Retrieve the custom note using the new metadata function
    const savedNote = await characterUtil.getCharacterMetadataValue(guid, noteKey);
    console.log('Retrieved note:', savedNote);
}

manageCharacterNotes();
```

### Generating a Unique ID for a Character

This example shows how to get a persistent unique identifier for the current character.

```typescript
import { characterUtil } from 'sillytavern-utils';

async function getCharacterGuid() {
    const guid = await characterUtil.getCurrentCharacterGuid();
    if (guid) {
        console.log(`The GUID for the current character is: ${guid}`);
    } else {
        console.log('No character selected.');
    }
}

getCharacterGuid();
```

### Generating a GUID for any Character Object

If you have a character object (for example, from iterating through `contextUtil.getCharacters()`), you can get or generate a GUID for it.

```typescript
import { characterUtil, contextUtil } from 'sillytavern-utils';

async function generateGuidsForAllCharacters() {
    const characters = await contextUtil.getCharacters();
    for (const character of characters) {
        const guid = await characterUtil.getOrGenerateCharacterGuid(character);
        console.log(`Character ${character.name} has GUID: ${guid}`);
    }
}

generateGuidsForAllCharacters();
```

### Working with Character Metadata

This example demonstrates how to work with character metadata using the new metadata functions.

```typescript
import { characterUtil } from 'sillytavern-utils';

async function manageCharacterMetadata() {
    const guid = await characterUtil.getCurrentCharacterGuid();
    if (!guid) {
        console.log('No character selected.');
        return;
    }

    // Set individual metadata values
    await characterUtil.setCharacterMetadataValue(guid, 'favorite_color', 'blue');
    await characterUtil.setCharacterMetadataValue(guid, 'win_count', 5);
    console.log('Metadata values set.');

    // Get a specific metadata value
    const favoriteColor = await characterUtil.getCharacterMetadataValue(guid, 'favorite_color');
    console.log('Favorite color:', favoriteColor);

    // Check if a metadata key exists
    const hasWinCount = await characterUtil.hasCharacterMetadataKey(guid, 'win_count');
    console.log('Has win count:', hasWinCount);

    // Update multiple metadata values at once
    const updates = {
        'last_encountered': new Date().toISOString(),
        'is_friendly': true,
        'quest_status': 'in_progress'
    };
    await characterUtil.updateCharacterMetadata(guid, updates);
    console.log('Multiple metadata values updated.');

    // Get the entire metadata object
    const metadata = await characterUtil.getCharacterMetadata(guid);
    console.log('Full metadata:', metadata);

    // Remove a specific metadata key
    await characterUtil.removeCharacterMetadata(guid, 'quest_status');
    console.log('Quest status removed.');
}

manageCharacterMetadata();
```

### Clearing Character Metadata

This example shows how to clear all metadata from a character while preserving its GUID.

```typescript
import { characterUtil } from 'sillytavern-utils';

async function clearCharacterMetadata() {
    const guid = await characterUtil.getCurrentCharacterGuid();
    if (!guid) {
        console.log('No character selected.');
        return;
    }

    // Clear all metadata except for the GUID
    const success = await characterUtil.clearCharacterMetadata(guid);
    if (success) {
        console.log('Character metadata cleared successfully, GUID preserved.');
    } else {
        console.log('Failed to clear character metadata.');
    }
}

clearCharacterMetadata();
```
