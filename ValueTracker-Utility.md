The ValueTracker API utility provides a comprehensive wrapper for interacting with the ValueTracker plugin API in SillyTavern.

## Table of Contents

- [ValueTrackerError Class](#valuetrackererror-class)
- [ValueTrackerAPI Class](#valuetrackerapi-class)
  - [Registration Methods](#registration-methods)
  - [Caching Methods](#caching-methods)
  - [Character Management Methods](#character-management-methods)
  - [Instance Management Methods](#instance-management-methods)
  - [Data Management Methods](#data-management-methods)
  - [Cross-Extension Reading Methods](#cross-extension-reading-methods)
- [Convenience Functions](#convenience-functions)
- [Examples](#examples)

## ValueTrackerError Class
A custom error class for ValueTracker API errors:
- `statusCode`: The HTTP status code of the error
- `details`: Additional error details

## ValueTrackerAPI Class
Main API class for interacting with the ValueTracker plugin.

### Caching

The `ValueTrackerAPI` class includes an automatic caching mechanism for GET requests to improve performance and reduce
the number of API calls. By default, responses are cached for 5 minutes. The following methods are cached:

- `getAllCharacters()`
- `getCharacter(id)`
- `getAllInstancesForCharacter(characterId)`
- `getInstance(id)`
- `getInstanceData(id)`
- `getInstanceDataKey(id, key)`

The cache can be cleared manually using the `clearCache()` method.

### Constructor
```typescript
new ValueTrackerAPI(extensionId?)
```
- `extensionId`: Optional extension ID to use for API requests

### Registration Methods
- `setExtensionId(extensionId)`: Set the extension ID for this API instance
- `getExtensionId()`: Get the current extension ID
- `registerExtension(extensionId)`: Register an extension with the ValueTracker plugin
- `deregisterExtension(extensionId)`: Deregister an extension from the ValueTracker plugin

### Caching Methods
- `clearCache()`: Clear the internal cache
- `removeCacheEntries(...keys)`: Remove specific cache entries

### Character Management Methods
- `getAllCharacters()`: Get all characters
- `getCharacter(id)`: Get a specific character by ID
- `createOrUpdateCharacter(characterData)`: Create or update a character
- `deleteCharacter(id)`: Delete a character by ID

### Instance Management Methods
- `getAllInstancesForCharacter(characterId)`: Get all instances for a character
- `getInstance(id)`: Get a specific instance by ID
- `createOrUpdateInstance(instanceData)`: Create or update an instance
- `deleteInstance(id)`: Delete an instance by ID
- `deleteAllInstancesForCharacter(characterId)`: Delete all instances for a character

### Data Management Methods
- `getInstanceData(id)`: Get all data for a specific instance
- `getInstanceDataKey(id, key)`: Get a specific data key for an instance
- `createOrUpdateInstanceData(id, key, value)`: Create or update a data key-value pair for an instance
- `createOrUpdateInstanceDataAlt(id, key, value)`: Alternative method to create or update a data key-value pair for an instance
- `deleteInstanceDataKey(id, key)`: Delete a specific data key for an instance
- `clearInstanceData(id)`: Clear all data for an instance
- `overrideInstanceData(id, data)`: Override all data for an instance with new data
- `mergeInstanceData(id, data)`: Merge new data with existing data for an instance
- `removeInstanceDataKeys(id, keys)`: Remove specific data keys from an instance

### Cross-Extension Reading Methods
- `getCrossExtensionCharacter(extensionId, id)`: Get a character from another extension
- `getCrossExtensionInstance(extensionId, id)`: Get an instance from another extension
- `getCrossExtensionInstanceData(extensionId, id)`: Get all data for an instance from another extension
- `getCrossExtensionInstanceDataKey(extensionId, id, key)`: Get a specific data key for an instance from another extension
- `getAllCrossExtensionCharacters(extensionId)`: Get all characters from another extension
- `getCrossExtensionInstancesByCharacter(extensionId, characterId)`: Get all instances for a character from another extension

The default instance is available as `valueTrackerAPI`.

### Convenience Functions

- `initializeValueTrackerAPI(extensionId)`: Initialize the ValueTracker API with an extension ID and clears the cache.
- `getValueTrackerExtensionId()`: Get the current extension ID used by the API

## Examples

### Basic Usage

```typescript
import { ValueTrackerAPI } from 'sillytavern-utils';

const api = new ValueTrackerAPI('my-extension-id');

// Register extension
await api.registerExtension('my-extension-id');

// Create a character
await api.createOrUpdateCharacter({
  id: 'char-123',
  name: 'My Character'
});

// Create an instance for the character
await api.createOrUpdateInstance({
  id: 'inst-456',
  characterId: 'char-123',
  name: 'My Instance'
});

// Store data in the instance
await api.createOrUpdateInstanceData('inst-456', 'health', 100);
await api.createOrUpdateInstanceData('inst-456', 'level', 5);

// Retrieve data from the instance
const healthData = await api.getInstanceDataKey('inst-456', 'health');
console.log('Health:', healthData); // { health: 100 }
```

### Managing Character Data

```typescript
import { valueTrackerAPI } from 'sillytavern-utils';

// Get all characters
const characters = await valueTrackerAPI.getAllCharacters();

// Get a specific character with all instances
const character = await valueTrackerAPI.getCharacter('char-123');

// Delete a character
await valueTrackerAPI.deleteCharacter('char-123');

// Get all instances for a character
const instances = await valueTrackerAPI.getAllInstancesForCharacter('char-123');
```

### Working with Instance Data

```typescript
import { valueTrackerAPI } from 'sillytavern-utils';

// Get all data for an instance
const allData = await valueTrackerAPI.getInstanceData('inst-456');

// Update multiple data fields at once
await valueTrackerAPI.mergeInstanceData('inst-456', {
  health: 85,
  mana: 50,
  experience: 1200
});

// Override all data for an instance
await valueTrackerAPI.overrideInstanceData('inst-456', {
  status: 'active',
  level: 7,
  items: ['sword', 'shield', 'potion']
});

// Remove specific data keys
await valueTrackerAPI.removeInstanceDataKeys('inst-456', ['tempData', 'cache']);
```

### Cross-Extension Data Access

```typescript
import { valueTrackerAPI } from 'sillytavern-utils';

// Access data from another extension
const otherCharacter = await valueTrackerAPI.getCrossExtensionCharacter('other-extension-id', 'char-789');
const otherInstanceData = await valueTrackerAPI.getCrossExtensionInstanceData('other-extension-id', 'inst-999');
const specificValue = await valueTrackerAPI.getCrossExtensionInstanceDataKey('other-extension-id', 'inst-999', 'score');
```

### Using Convenience Functions

```typescript
import { initializeValueTrackerAPI, getValueTrackerExtensionId } from 'sillytavern-utils';

// Initialize the API with your extension ID
initializeValueTrackerAPI('my-extension-id');

// Get the current extension ID
const currentId = getValueTrackerExtensionId();
console.log('Current extension ID:', currentId);
```