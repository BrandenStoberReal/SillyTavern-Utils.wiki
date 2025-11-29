The Context utility provides a consistent, singleton-based interface for interacting with SillyTavern's context and reading specific data from it. It offers access to various aspects of the SillyTavern application state including chat data, characters, groups, settings, and other contextual information.

## Installation

To use the Context utility, import it from the SillyTavern Utils package:

```typescript
import { ContextUtil, contextUtil } from 'path/to/sillytavern-utils';
```

## Basic Usage

### Default ContextUtil Instance

The utility provides a default singleton instance ready to use:

```typescript
import { contextUtil } from 'path/to/sillytavern-utils';

// Using the default contextUtil instance to get chat information
const chat = await contextUtil.getChat();
const characters = await contextUtil.getCharacters();
const userName = await contextUtil.getUserName();
const characterName = await contextUtil.getCharacterName();

console.log(`Current user: ${userName}, character: ${characterName}`);
console.log(`Chat messages: ${chat.length}`);
console.log(`Available characters: ${characters.length}`);
```

### Creating or Accessing Custom ContextUtil Instance

You can access the singleton instance using the static method:

```typescript
import { ContextUtil } from 'path/to/sillytavern-utils';

// Get the singleton instance
const contextUtility = ContextUtil.getInstance();

// Use it to access context data
const maxContext = await contextUtility.getMaxContext();
console.log(`Max context length: ${maxContext}`);
```

## Features

The Context utility provides access to various aspects of SillyTavern's context:

- Chat messages and metadata
- Character and group information
- User and character names
- Chat, character, and group IDs
- Extension settings and configuration
- Chat completion and text completion settings
- Power user settings
- Tags and localization
- Token counting and parameter substitution

## API Reference

### ContextUtil Class

#### `getInstance(): ContextUtil`

Returns the singleton instance of ContextUtil:

```typescript
const contextUtil = ContextUtil.getInstance();
```

#### `fetchSillyTavernContext(): Promise<ISillyTavernContext>`

Fetches the current SillyTavern context from the global scope:

```typescript
const context = await contextUtil.fetchSillyTavernContext();
```

#### `getChat(): Promise<ISillyTavernContext['chat'][]>`

Returns the current chat messages:

```typescript
const chat = await contextUtil.getChat();
console.log(`Current chat has ${chat.length} messages`);
```

#### `getCharacters(): Promise<ISillyTavernContext['characters'][]>`

Returns the available characters:

```typescript
const characters = await contextUtil.getCharacters();
console.log(`Available characters: ${characters.length}`);
```

#### `getGroups(): Promise<ISillyTavernContext['groups'][]>`

Returns the available groups:

```typescript
const groups = await contextUtil.getGroups();
console.log(`Available groups: ${groups.length}`);
```

#### `getUserName(): Promise<string>`

Returns the current user's name:

```typescript
const userName = await contextUtil.getUserName();
console.log(`Current user: ${userName}`);
```

#### `getCharacterName(): Promise<string>`

Returns the current character's name:

```typescript
const characterName = await contextUtil.getCharacterName();
console.log(`Current character: ${characterName}`);
```

#### `getCharacterId(): Promise<string>`

Returns the current character ID:

```typescript
const characterId = await contextUtil.getCharacterId();
console.log(`Character ID: ${characterId}`);
```

#### `getGroupId(): Promise<string>`

Returns the current group ID:

```typescript
const groupId = await contextUtil.getGroupId();
if (groupId) {
  console.log(`Group ID: ${groupId}`);
}
```

#### `getChatId(): Promise<string>`

Returns the current chat ID:

```typescript
const chatId = await contextUtil.getChatId();
console.log(`Chat ID: ${chatId}`);
```

#### `getMaxContext(): Promise<number>`

Returns the maximum context length:

```typescript
const maxContext = await contextUtil.getMaxContext();
console.log(`Max context length: ${maxContext}`);
```

#### `getChatMetadata(): Promise<any>`

Returns the chat metadata:

```typescript
const metadata = await contextUtil.getChatMetadata();
console.log('Chat metadata:', metadata);
```

#### `getExtensionSettings(): Promise<ISillyTavernContext['extensionSettings']>`

Returns the extension settings:

```typescript
const extensionSettings = await contextUtil.getExtensionSettings();
console.log('Extension settings:', extensionSettings);
```

#### `isInGroupChat(): Promise<boolean>`

Checks if currently in a group chat:

```typescript
const inGroupChat = await contextUtil.isInGroupChat();
if (inGroupChat) {
  console.log('Currently in group chat');
} else {
  console.log('Currently in private chat');
}
```

#### `getChatMessage(index: number): Promise<ISillyTavernContext['chat'][0] | undefined>`

Gets a specific chat message by index:

```typescript
const firstMessage = await contextUtil.getChatMessage(0);
if (firstMessage) {
  console.log('First message:', firstMessage);
}

const lastMessage = await contextUtil.getChatMessage(-1);  // This won't work, need to use getLastMessage
```

#### `getLastMessage(): Promise<ISillyTavernContext['chat'][0] | undefined>`

Gets the last chat message:

```typescript
const lastMessage = await contextUtil.getLastMessage();
if (lastMessage) {
  console.log('Last message:', lastMessage);
}
```

#### `getCharacterById(id: number): Promise<ISillyTavernContext['characters'][0] | undefined>`

Gets a character by its array index ID:

```typescript
const character = await contextUtil.getCharacterById(0);
if (character) {
  console.log('First character:', character);
}
```

#### `getMenuType(): Promise<string>`

Gets the current menu type:

```typescript
const menuType = await contextUtil.getMenuType();
console.log(`Current menu type: ${menuType}`);
```

#### `reloadCurrentChat(): Promise<void>`

Reloads the current chat:

```typescript
await contextUtil.reloadCurrentChat();
console.log('Chat reloaded');
```

#### `getChatCompletionSettings(): Promise<ISillyTavernContext['chatCompletionSettings']>`

Gets chat completion settings:

```typescript
const chatSettings = await contextUtil.getChatCompletionSettings();
console.log('Chat completion settings:', chatSettings);
```

#### `getTextCompletionSettings(): Promise<ISillyTavernContext['textCompletionSettings']>`

Gets text completion settings:

```typescript
const textSettings = await contextUtil.getTextCompletionSettings();
console.log('Text completion settings:', textSettings);
```

#### `getPowerUserSettings(): Promise<ISillyTavernContext['powerUserSettings']>`

Gets power user settings:

```typescript
const powerUserSettings = await contextUtil.getPowerUserSettings();
console.log('Power user settings:', powerUserSettings);
```

#### `getTags(): Promise<ISillyTavernContext['tags']>`

Gets available tags:

```typescript
const tags = await contextUtil.getTags();
console.log('Available tags:', tags);
```

#### `getCurrentLocale(): Promise<string>`

Gets the current locale:

```typescript
const locale = await contextUtil.getCurrentLocale();
console.log(`Current locale: ${locale}`);
```

#### `getTokenCount(str: string, padding?: number): Promise<number>`

Gets the token count for a string:

```typescript
const tokenCount = await contextUtil.getTokenCount('Hello world!', 10);
console.log(`Token count: ${tokenCount}`);
```

#### `substituteParams(content: string, _name1?: string, _name2?: string, _original?: string, _group?: string, _replaceCharacterCard?: boolean, additionalMacro?: any, postProcessFn?: (x: any) => any): Promise<string>`

Substitutes parameters in a string using SillyTavern's built-in function:

```typescript
const substituted = await contextUtil.substituteParams('{{user}} said: {{char}}', 'Alice', 'Bob');
console.log(`Substituted string: ${substituted}`);
```

## Complete Example

Here's a complete example showing different ways to use the Context utility:

```typescript
import { contextUtil } from 'path/to/sillytavern-utils';

async function demonstrateContextUtility() {
  try {
    // Get basic context information
    const userName = await contextUtil.getUserName();
    const characterName = await contextUtil.getCharacterName();
    console.log(`User: ${userName}, Character: ${characterName}`);

    // Check if in group chat
    const inGroup = await contextUtil.isInGroupChat();
    console.log(`In group chat: ${inGroup}`);

    // Get chat messages
    const chat = await contextUtil.getChat();
    console.log(`Chat has ${chat.length} messages`);

    // Get the last message
    const lastMessage = await contextUtil.getLastMessage();
    if (lastMessage) {
      console.log('Last message:', lastMessage);
    }

    // Get characters and groups
    const characters = await contextUtil.getCharacters();
    const groups = await contextUtil.getGroups();
    console.log(`Available: ${characters.length} characters, ${groups.length} groups`);

    // Get settings
    const maxContext = await contextUtil.getMaxContext();
    console.log(`Max context: ${maxContext}`);

    // Token counting
    const tokens = await contextUtil.getTokenCount('Hello, this is a test message.');
    console.log(`Token count: ${tokens}`);

    // Get locale
    const locale = await contextUtil.getCurrentLocale();
    console.log(`Current locale: ${locale}`);

    // Get extension settings
    const extSettings = await contextUtil.getExtensionSettings();
    console.log('Extension settings loaded');

    // Parameter substitution
    const content = '{{user}} sent a message to {{char}}';
    const substituted = await contextUtil.substituteParams(content);
    console.log('Substituted content:', substituted);

  } catch (error) {
    console.error('Error using Context utility:', error);
  }
}

// Call the function to demonstrate usage
demonstrateContextUtility();
```

## Best Practices

1. Always use async/await when calling Context utility methods as they are asynchronous.

2. Check for undefined values when accessing specific messages or characters, as they may not exist:

```typescript
const lastMessage = await contextUtil.getLastMessage();
if (lastMessage) {
  // Process the message
}
```

3. Use the singleton instance (`contextUtil`) for consistency across your application rather than creating new instances.

4. Handle errors appropriately when the SillyTavern context is not available, as the utility will throw an error in such cases.

5. Make sure to check if you're in a group chat when your code logic needs to behave differently based on the chat type.