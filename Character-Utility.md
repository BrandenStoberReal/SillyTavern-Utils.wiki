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
- `getCharacterExtensionFieldByGuid(guid, key)`: Retrieves a value from a character's extension data using its GUID.
- `setCharacterExtensionFieldByGuid(guid, key, value)`: Sets a value in a character's extension data using its GUID.
- `getOrGenerateCharacterGuid(character)`: Gets the GUID for a character, generating and binding one if it doesn't exist.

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

This example demonstrates how to save and retrieve custom data associated with a character using their GUID.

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

    // Set a custom note
    await characterUtil.setCharacterExtensionFieldByGuid(guid, noteKey, newNote);
    console.log('Note saved.');

    // Retrieve the custom note
    const savedNote = await characterUtil.getCharacterExtensionFieldByGuid(guid, noteKey);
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
