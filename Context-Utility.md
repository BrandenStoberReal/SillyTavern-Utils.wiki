The Context utility provides helper functions for interacting with SillyTavern context and reading specific data.

## Table of Contents

- [ContextUtil Class](#contextutil-class)
- [Methods](#methods)
- [Examples](#examples)

## ContextUtil Class

A utility class for accessing and reading SillyTavern context data.

### Constructor

```typescript
new ContextUtil()
```

## Methods

- `fetchSillyTavernContext()`: Fetch the current SillyTavern context
- `getChat()`: Read the current chat
- `getCharacters()`: Read the current characters
- `getGroups()`: Read the current groups
- `getUserName()`: Get the current user's name
- `getGroupId()`: Get the current group ID
- `getChatId()`: Get the current chat ID
- `getMaxContext()`: Get the current max context length
- `getChatMetadata()`: Get the chat metadata
- `getExtensionSettings()`: Get extension settings
- `isInGroupChat()`: Check if currently in a group chat
- `getChatMessage(index)`: Get specific chat message by index
- `getLastMessage()`: Get the last chat message
- `getMenuType()`: Get the current menu type
- `reloadCurrentChat()`: Reload the current chat
- `getChatCompletionSettings()`: Get chat completion settings
- `getTextCompletionSettings()`: Get text completion settings
- `getPowerUserSettings()`: Get power user settings
- `getTags()`: Get tags
- `getCurrentLocale()`: Get current locale
- `getTokenCount(str, padding?)`: Get token count for a string
- `substituteParams(content, _name1?, _name2?, _original?, _group?, _replaceCharacterCard?, additionalMacro?, postProcessFn?)`: Substitute parameters in a string using SillyTavern's built-in function

The default instance is available as `contextUtil`.

## Examples

### Basic Context Access

```typescript
import {contextUtil, characterUtil} from 'sillytavern-utils';

const contextUtil = new ContextUtil();

// Get current user and character names
const userName = await contextUtil.getUserName();
const currentCharacter = await characterUtil.getCurrentCharacter();
const characterName = currentCharacter ? currentCharacter.name : 'Unknown Character';

console.log(`Chat between ${userName} and ${characterName}`);
```

### Working with Chat Data

```typescript
import { contextUtil } from 'sillytavern-utils';

// Get the current chat
const chat = await contextUtil.getChat();

// Get the last chat message
const lastMessage = await contextUtil.getLastMessage();
console.log('Last message:', lastMessage);

// Get a specific message by index
const firstMessage = await contextUtil.getChatMessage(0);
console.log('First message:', firstMessage);

// Get the current context length
const maxContext = await contextUtil.getMaxContext();
console.log('Max context length:', maxContext);
```

### Checking Chat Type

```typescript
import {contextUtil, characterUtil} from 'sillytavern-utils';

// Check if in group chat
const inGroup = await contextUtil.isInGroupChat();
if (inGroup) {
  const groupId = await contextUtil.getGroupId();
  console.log('In group chat with ID:', groupId);
} else {
    const currentCharacter = await characterUtil.getCurrentCharacter();
    const characterName = currentCharacter ? currentCharacter.name : 'Unknown Character';
    console.log('In character chat with:', characterName);
}
```

### Working with Settings

```typescript
import { contextUtil } from 'sillytavern-utils';

// Get extension settings
const extensionSettings = await contextUtil.getExtensionSettings();
console.log('Extension settings:', extensionSettings);

// Get completion settings
const chatSettings = await contextUtil.getChatCompletionSettings();
const textSettings = await contextUtil.getTextCompletionSettings();
const powerUserSettings = await contextUtil.getPowerUserSettings();
```

### Token and Content Operations

```typescript
import { contextUtil } from 'sillytavern-utils';

// Get token count for a string
const tokenCount = await contextUtil.getTokenCount("Hello, world!");
console.log(`Token count: ${tokenCount}`);

// Substitute parameters in content
const contentWithParams = await contextUtil.substituteParams(
  "Hello {{user}}, this is {{char}}!",
  "Alice",  // _name1 (user name)
  "Bob"     // _name2 (character name)
);
console.log(contentWithParams); // "Hello Alice, this is Bob!"
```

### Working with Characters and Groups

```typescript
import {contextUtil, characterUtil} from 'sillytavern-utils';

// Get all characters
const characters = await contextUtil.getCharacters();
console.log(`There are ${characters.length} characters`);

// Get a specific character by GUID
if (characters.length > 0) {
    const firstCharacter = characters[0];
    const guid = await characterUtil.getOrGenerateCharacterGuid(firstCharacter);
    const fetchedCharacter = await characterUtil.getCharacterByGuid(guid);
    console.log('First character (fetched by GUID):', fetchedCharacter);
}

// Get all groups if in group mode
const groups = await contextUtil.getGroups();
console.log(`There are ${groups.length} groups`);

// Get menu type
const menuType = await contextUtil.getMenuType();
console.log('Current menu type:', menuType);
```

### Advanced Context Operations

```typescript
import { contextUtil } from 'sillytavern-utils';

// Get chat metadata
const metadata = await contextUtil.getChatMetadata();
console.log('Chat metadata:', metadata);

// Get tags
const tags = await contextUtil.getTags();
console.log('Available tags:', tags);

// Get current locale
const locale = await contextUtil.getCurrentLocale();
console.log('Current locale:', locale);

// Reload current chat
await contextUtil.reloadCurrentChat();
console.log('Chat reloaded');
```