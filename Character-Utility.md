The Character utility provides helper functions for managing and interacting with character data in SillyTavern. This
utility features the CharacterUtil class for high-level operations and the SillyTavernCharacter class that can be
instantiated with either a GUID or legacy character array index.

## Table of Contents

- [CharacterUtil Class](#characterutil-class)
- [SillyTavernCharacter Class](#sillytaverncharacter-class)
- [Methods](#methods)
- [Examples](#examples)

## CharacterUtil Class

A utility class for managing character-specific data and actions.

### Constructor

```typescript
new CharacterUtil()
```

The default instance is available as `characterUtil`.

## SillyTavernCharacter Class

The SillyTavernCharacter class is a wrapper that provides utility methods for interacting with character data. It can be
instantiated with either a GUID string or a legacy character array index, making it flexible for both new and legacy
code.

### Constructor

```typescript
new SillyTavernCharacter(identifier)
```

- `identifier`: Either a GUID string or a legacy character array index

## Methods

### CharacterUtil Methods

- `fetchCharacter(identifier)`: Fetches a SillyTavernCharacter instance by GUID or legacy character array index.
- `getCurrentCharacter()`: Gets the currently selected character object.

### SillyTavernCharacter Methods

- `getCharacter()`: Gets the character object. This is primarily used internally and should seldom need to be manually
  invoked.
- `getOrGenerateGuid()`: Gets the GUID for the character, generating and binding one if it doesn't exist.
- `getLegacyIndex()`: Gets the character's legacy array index.
- `exists()`: Checks if the character exists.
- `getName()`: Gets the character's name.
- `getMetadata()`: Gets the character's metadata.
- `getMetadataValue(key)`: Gets a specific metadata value by key.
- `setMetadataValue(key, value)`: Sets a specific metadata value.
- `setMultipleMetadataValues(metadata)`: Sets multiple metadata values at once using an object of key-value pairs.

## Examples

### Creating Character Instances

```typescript
import { characterUtil } from 'sillytavern-utils';

// Create a character instance by GUID
const characterByGuid = characterUtil.fetchCharacter('unique-character-guid');

// Create a character instance by legacy index
const characterByIndex = characterUtil.fetchCharacter(0); // First character in array

// Create a character instance from active character
const characterByCurrent = characterUtil.getCurrentCharacter();
```

### Managing Character Data

Each SillyTavernCharacter instance manages its own character data. This example demonstrates how to work with data for a
single character instance.

```typescript
import {characterUtil, contextUtil} from 'sillytavern-utils';

async function manageIndividualCharacter() {
    const currentCharacter = await characterUtil.getCurrentCharacter();
    if (!currentCharacter) {
        console.log('No character selected.');
        return;
    }

    // Find the index of the current character in the character array
    const characters = await contextUtil.getCharacters();
    const currentCharacterIndex = characters.indexOf(currentCharacter);

    if (currentCharacterIndex === -1) {
        console.log('Current character not found in character list.');
        return;
    }

    // Each SillyTavernCharacter instance represents one specific character
    const characterInstance = characterUtil.fetchCharacter(currentCharacterIndex);

    // All operations on this instance affect only the character it represents
    console.log('Character exists:', await characterInstance.exists());
    console.log('Character name:', await characterInstance.getName());

    // Set custom metadata for this specific character instance
    const noteKey = 'my_custom_notes';
    const newNote = 'This character has a secret alliance with the rebels.';
    await characterInstance.setMetadataValue(noteKey, newNote);

    // Retrieve the custom metadata from this specific character instance
    const savedNote = await characterInstance.getMetadataValue(noteKey);
    console.log('Retrieved note:', savedNote);
}

manageIndividualCharacter();
```

### Working with Multiple Character Instances

This example demonstrates how different SillyTavernCharacter instances maintain separate data contexts.

```typescript
import { characterUtil } from 'sillytavern-utils';

async function workWithMultipleInstances() {
    // Create instances for different characters using GUIDs
    const heroCharacter = characterUtil.fetchCharacter('hero-character-guid');
    const villainCharacter = characterUtil.fetchCharacter('villain-character-guid');

    // Create instances using legacy indices
    const firstCharacter = characterUtil.fetchCharacter(0);  // First character in array
    const secondCharacter = characterUtil.fetchCharacter(1); // Second character in array

    // Each instance maintains its own data context
    console.log('Hero name:', await heroCharacter.getName());
    console.log('Villain name:', await villainCharacter.getName());

    // Setting data on one instance doesn't affect others
    await heroCharacter.setMetadataValue('allies', ['other_hero_1', 'other_hero_2']);
    await villainCharacter.setMetadataValue('allies', ['other_villain_1', 'other_villain_2']);

    console.log('Hero allies:', await heroCharacter.getMetadataValue('allies'));
    console.log('Villain allies:', await villainCharacter.getMetadataValue('allies'));
}

workWithMultipleInstances();

###
Setting
Multiple
Metadata
Values
at
Once

This
example
demonstrates
how
to
set
multiple
metadata
values
simultaneously
using the
setMultipleMetadataValues
method.

    ```typescript
import { characterUtil } from 'sillytavern-utils';

async function setMultipleMetadataExample() {
    const currentCharacter = await characterUtil.getCurrentCharacter();
    if (!currentCharacter) {
        console.log('No character selected.');
        return;
    }

    // Create a character instance
    const characterInstance = characterUtil.fetchCharacter(await currentCharacter.getLegacyIndex());

    // Set multiple metadata values at once
    const multipleMetadata = {
        'allies': ['ally1', 'ally2', 'ally3'],
        'enemies': ['enemy1', 'enemy2'],
        'location': 'Capital City',
        'quest_status': 'Active',
        'custom_notes': 'This character has special abilities.'
    };

    await characterInstance.setMultipleMetadataValues(multipleMetadata);

    // Verify the values were set
    console.log('Allies:', await characterInstance.getMetadataValue('allies'));
    console.log('Enemies:', await characterInstance.getMetadataValue('enemies'));
    console.log('Location:', await characterInstance.getMetadataValue('location'));
    console.log('Quest Status:', await characterInstance.getMetadataValue('quest_status'));
    console.log('Custom Notes:', await characterInstance.getMetadataValue('custom_notes'));
}

setMultipleMetadataExample();
```

### Generating GUIDs with Character Instances

Each character instance can generate or retrieve its own unique identifier.

```typescript
import {contextUtil, characterUtil} from 'sillytavern-utils';

async function generateGuidsForCharacters() {
    const characters = await contextUtil.getCharacters();

    // Process each character individually using its own instance
    for (let i = 0; i < characters.length; i++) {
        // Each character instance handles its own GUID independently
        const characterInstance = characterUtil.fetchCharacter(i);

        // This gets or generates a GUID specifically for this instance's character
        const guid = await characterInstance.getOrGenerateGuid();
        console.log(`Character ${characters[i].name} has GUID: ${guid}`);
    }
}

generateGuidsForCharacters();
```
