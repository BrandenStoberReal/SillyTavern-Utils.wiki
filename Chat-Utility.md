# Chat Utility

The Chat Utility provides a comprehensive set of methods for managing chat-related operations in SillyTavern. It
includes functionality for metadata management, message retrieval, and chat operations.

## Import

```typescript
import {chatUtil} from 'sillytavern-utils';
```

## Methods

### Metadata Management

#### `getChatMetadata(): Promise<any>`

Get the current chat metadata object.

```typescript
const metadata = await chatUtil.getChatMetadata();
if (metadata) {
    console.log('Current metadata:', metadata);
}
```

#### `setChatMetadata(key: string, value: any): Promise<boolean>`

Set a value in chat metadata.

**Parameters:**

- `key`: The metadata key to set
- `value`: The value to set

**Returns:** `true` if successful, `false` otherwise

```typescript
const success = await chatUtil.setChatMetadata('gameState', {score: 100, level: 5});
if (success) {
    console.log('Metadata updated successfully');
}
```

#### `getChatMetadataValue(key: string): Promise<any>`

Get a value from chat metadata.

**Parameters:**

- `key`: The metadata key to retrieve

**Returns:** The value stored at the key, or `null` if not found

```typescript
const gameState = await chatUtil.getChatMetadataValue('gameState');
console.log('Game state:', gameState);
```

#### `removeChatMetadata(key: string): Promise<boolean>`

Remove a value from chat metadata.

**Parameters:**

- `key`: The metadata key to remove

**Returns:** `true` if successful, `false` otherwise

```typescript
const success = await chatUtil.removeChatMetadata('gameState');
if (success) {
    console.log('Game state removed from metadata');
}
```

#### `updateChatMetadata(updates: Record<string, any>): Promise<boolean>`

Update multiple values in chat metadata.

**Parameters:**

- `updates`: An object with key-value pairs to update in metadata

**Returns:** `true` if successful, `false` otherwise

```typescript
const success = await chatUtil.updateChatMetadata({
    gameState: {score: 150, level: 6},
    playerStatus: 'alive'
});
```

#### `clearChatMetadata(): Promise<boolean>`

Clear all chat metadata.

**Returns:** `true` if successful, `false` otherwise

```typescript
const success = await chatUtil.clearChatMetadata();
if (success) {
    console.log('All metadata cleared');
}
```

#### `hasChatMetadataKey(key: string): Promise<boolean>`

Check if a key exists in chat metadata.

**Parameters:**

- `key`: The metadata key to check

**Returns:** `true` if the key exists, `false` otherwise

```typescript
const hasKey = await chatUtil.hasChatMetadataKey('gameState');
if (hasKey) {
    console.log('Game state exists in metadata');
}
```

### Chat Information

#### `getChatId(): Promise<string | null>`

Get the current chat ID.

**Returns:** The current chat ID, or `null` if unavailable

```typescript
const chatId = await chatUtil.getChatId();
if (chatId) {
    console.log('Current chat ID:', chatId);
}
```

#### `getChatMessages(): Promise<ChatMessage[]>`

Get the current chat messages.

**Returns:** Array of chat messages, or empty array if unavailable

```typescript
const messages = await chatUtil.getChatMessages();
console.log(`Chat has ${messages.length} messages`);
```

#### `getChatMessageCount(): Promise<number>`

Get the number of chat messages.

**Returns:** Number of chat messages, or 0 if unavailable

```typescript
const count = await chatUtil.getChatMessageCount();
console.log(`Total messages: ${count}`);
```

#### `getChatMessage(index: number): Promise<ChatMessage | undefined>`

Get a specific chat message by index.

**Parameters:**

- `index`: The index of the message to retrieve

**Returns:** The chat message at the specified index, or `undefined` if not found

```typescript
const firstMessage = await chatUtil.getChatMessage(0);
if (firstMessage) {
    console.log('First message:', firstMessage.mes);
}
```

#### `getLastMessage(): Promise<ChatMessage | undefined>`

Get the last chat message.

**Returns:** The last chat message, or `undefined` if no messages exist

```typescript
const lastMessage = await chatUtil.getLastMessage();
if (lastMessage) {
    console.log('Last message:', lastMessage.mes);
}
```

#### `getMaxContextLength(): Promise<number>`

Get the current max context length.

**Returns:** The max context length, or 0 if unavailable

```typescript
const maxContext = await chatUtil.getMaxContextLength();
console.log('Max context length:', maxContext);
```

#### `getTokenCount(str: string, padding?: number): Promise<number>`

Get token count for a string.

**Parameters:**

- `str`: The string to count tokens for
- `padding`: Optional padding value

**Returns:** Token count, or 0 if unavailable

```typescript
const tokenCount = await chatUtil.getTokenCount("Hello, world!");
console.log('Token count:', tokenCount);
```

### Message Filtering

#### `getUserMessages(): Promise<ChatMessage[]>`

Get user messages from the chat.

**Returns:** Array of user messages, or empty array if unavailable

```typescript
const userMessages = await chatUtil.getUserMessages();
console.log(`User sent ${userMessages.length} messages`);
```

#### `getCharacterMessages(): Promise<ChatMessage[]>`

Get character messages from the chat.

**Returns:** Array of character messages, or empty array if unavailable

```typescript
const characterMessages = await chatUtil.getCharacterMessages();
console.log(`Character sent ${characterMessages.length} messages`);
```

#### `getSystemMessages(): Promise<ChatMessage[]>`

Get system messages from the chat.

**Returns:** Array of system messages, or empty array if unavailable

```typescript
const systemMessages = await chatUtil.getSystemMessages();
console.log(`Found ${systemMessages.length} system messages`);
```

#### `getUserMessageCount(): Promise<number>`

Count user messages in the chat.

**Returns:** Number of user messages, or 0 if unavailable

```typescript
const userCount = await chatUtil.getUserMessageCount();
console.log(`User sent ${userCount} messages`);
```

#### `getCharacterMessageCount(): Promise<number>`

Count character messages in the chat.

**Returns:** Number of character messages, or 0 if unavailable

```typescript
const characterCount = await chatUtil.getCharacterMessageCount();
console.log(`Character sent ${characterCount} messages`);
```

### Chat Operations

#### `addMessage(message: ChatMessage): Promise<boolean>`

Add a new message to the chat.

**Parameters:**

- `message`: The message object to add

**Returns:** `true` if successful, `false` otherwise

```typescript
const newMessage = {
    name: 'User',
    is_user: true,
    is_name: true,
    send_date: Date.now(),
    mes: 'Hello, character!'
};

const success = await chatUtil.addMessage(newMessage);
if (success) {
    console.log('Message added successfully');
}
```

#### `deleteLastMessage(): Promise<boolean>`

Delete the last message from the chat.

**Returns:** `true` if successful, `false` otherwise

```typescript
const success = await chatUtil.deleteLastMessage();
if (success) {
    console.log('Last message deleted');
}
```

#### `saveChat(): Promise<boolean>`

Save the current chat.

**Returns:** `true` if successful, `false` otherwise

```typescript
const success = await chatUtil.saveChat();
if (success) {
    console.log('Chat saved successfully');
}
```

#### `reloadCurrentChat(): Promise<boolean>`

Reload the current chat.

**Returns:** `true` if successful, `false` otherwise

```typescript
const success = await chatUtil.reloadCurrentChat();
if (success) {
    console.log('Chat reloaded');
}
```

#### `clearChat(): Promise<boolean>`

Clear the current chat.

**Returns:** `true` if successful, `false` otherwise

```typescript
const success = await chatUtil.clearChat();
if (success) {
    console.log('Chat cleared');
}
```

#### `printMessages(): Promise<boolean>`

Print all messages in the current chat (for debugging).

**Returns:** `true` if successful, `false` otherwise

```typescript
const success = await chatUtil.printMessages();
if (success) {
    console.log('Messages printed to console');
}
```

## Examples

### Managing Chat Metadata

```typescript
// Set and retrieve metadata
await chatUtil.setChatMetadata('session_id', 'abc123');
const sessionId = await chatUtil.getChatMetadataValue('session_id');

// Update multiple entries
await chatUtil.updateChatMetadata({
    gameState: {score: 500, level: 10},
    settings: {autoSave: true}
});

// Remove specific entries
await chatUtil.removeChatMetadata('session_id');
```

### Processing Chat Messages

```typescript
// Get all user messages
const userMessages = await chatUtil.getUserMessages();

// Count different message types
const userCount = await chatUtil.getUserMessageCount();
const characterCount = await chatUtil.getCharacterMessageCount();

console.log(`Chat contains ${userCount} user messages and ${characterCount} character messages`);
```

### Working with Individual Messages

```typescript
// Get the last message
const lastMessage = await chatUtil.getLastMessage();
if (lastMessage && lastMessage.is_user) {
    console.log('Last message was from user:', lastMessage.mes);
}

// Get token count for a message
if (lastMessage) {
    const tokens = await chatUtil.getTokenCount(lastMessage.mes);
    console.log(`Last message has ${tokens} tokens`);
}
```

## Error Handling

All methods in the Chat Utility use the logging system instead of throwing exceptions. When an operation fails, the
method will return a default value (like `null`, `false`, or an empty array) and log an error message. This allows your
code to handle failures gracefully without needing try-catch blocks around every call.

## Notes

- All methods are asynchronous and return Promises
- The utility automatically handles context retrieval using the ContextUtil
- Methods return appropriate success/failure indicators where applicable
- The utility follows consistent logging practices across the project