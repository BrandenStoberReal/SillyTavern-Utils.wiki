The Chat utility provides helper functions for managing and interacting with chat data in SillyTavern.

## Table of Contents

- [ChatUtil Class](#chatutil-class)
- [Methods](#methods)
- [Examples](#examples)

## ChatUtil Class

A utility class for managing chat-specific data and actions.

### Constructor

```typescript
new ChatUtil()
```

The default instance is available as `chatUtil`.

## Methods

### Metadata Management

- `getChatMetadata()`: Get the current chat metadata object
- `setChatMetadata(key, value)`: Set a value in chat metadata
- `getChatMetadataValue(key)`: Get a value from chat metadata
- `removeChatMetadata(key)`: Remove a value from chat metadata
- `updateChatMetadata(updates)`: Update multiple values in chat metadata
- `clearChatMetadata()`: Clear all chat metadata
- `hasChatMetadataKey(key)`: Check if a key exists in chat metadata

### Chat Information

- `getChatId()`: Get the current chat ID
- `getChatMessages()`: Get the current chat messages
- `getChatMessageCount()`: Get the number of chat messages
- `getChatMessage(index)`: Get a specific chat message by index
- `getLastMessage()`: Get the last chat message
- `getMaxContextLength()`: Get the current max context length
- `getTokenCount(str, padding?)`: Get token count for a string

### Message Filtering

- `getUserMessages()`: Get user messages from the chat
- `getCharacterMessages()`: Get character messages from the chat
- `getSystemMessages()`: Get system messages from the chat
- `getUserMessageCount()`: Count user messages in the chat
- `getCharacterMessageCount()`: Count character messages in the chat

### Chat Operations

- `addMessage(message)`: Add a new message to the chat
- `deleteLastMessage()`: Delete the last message from the chat
- `saveChat()`: Save the current chat
- `reloadCurrentChat()`: Reload the current chat
- `clearChat()`: Clear the current chat
- `printMessages()`: Print all messages in the current chat (for debugging)

## Examples

### Managing Chat Metadata

```typescript
import {chatUtil} from 'sillytavern-utils';

// Set and retrieve metadata
await chatUtil.setChatMetadata('session_id', 'abc123');
const sessionId = await chatUtil.getChatMetadataValue('session_id');
console.log('Session ID:', sessionId);

// Update multiple entries
await chatUtil.updateChatMetadata({
    gameState: {score: 500, level: 10},
    settings: {autoSave: true}
});

// Check if a key exists
const hasKey = await chatUtil.hasChatMetadataKey('gameState');
console.log('Has game state:', hasKey);

// Remove specific entries
await chatUtil.removeChatMetadata('session_id');
```

### Processing Chat Messages

```typescript
import {chatUtil} from 'sillytavern-utils';

// Get all user messages
const userMessages = await chatUtil.getUserMessages();
console.log(`User sent ${userMessages.length} messages`);

// Count different message types
const userCount = await chatUtil.getUserMessageCount();
const characterCount = await chatUtil.getCharacterMessageCount();
const systemMessages = await chatUtil.getSystemMessages();

console.log(`Chat contains ${userCount} user messages, ${characterCount} character messages, and ${systemMessages.length} system messages`);

// Get the last message
const lastMessage = await chatUtil.getLastMessage();
if (lastMessage) {
    console.log('Last message:', lastMessage.mes);
}
```

### Working with Individual Messages

```typescript
import {chatUtil} from 'sillytavern-utils';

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

// Get a specific message by index
const firstMessage = await chatUtil.getChatMessage(0);
if (firstMessage) {
    console.log('First message:', firstMessage.mes);
}

// Get message count
const messageCount = await chatUtil.getChatMessageCount();
console.log(`Total messages: ${messageCount}`);
```

### Adding and Removing Messages

```typescript
import {chatUtil} from 'sillytavern-utils';

// Create a new message
const newMessage = {
    name: 'System',
    is_user: false,
    is_system: true,
    send_date: new Date().toISOString(),
    mes: 'New system notification'
};

// Add the message to the chat
const success = await chatUtil.addMessage(newMessage);
if (success) {
    console.log('Message added successfully');
} else {
    console.log('Failed to add message');
}

// Delete the last message
const deleted = await chatUtil.deleteLastMessage();
if (deleted) {
    console.log('Last message deleted');
}
```

### Chat Operations

```typescript
import {chatUtil} from 'sillytavern-utils';

// Get chat ID
const chatId = await chatUtil.getChatId();
console.log('Current chat ID:', chatId);

// Get max context length
const maxContext = await chatUtil.getMaxContextLength();
console.log('Max context length:', maxContext);

// Save the chat
await chatUtil.saveChat();
console.log('Chat saved');

// Reload the chat
await chatUtil.reloadCurrentChat();
console.log('Chat reloaded');

// Clear chat if needed
// await chatUtil.clearChat();
```

### Complete Example

```typescript
import {chatUtil} from 'sillytavern-utils';

async function analyzeCurrentChat() {
    // Get basic chat information
    const chatId = await chatUtil.getChatId();
    const messageCount = await chatUtil.getChatMessageCount();
    const maxContext = await chatUtil.getMaxContextLength();

    console.log(`Chat ID: ${chatId}`);
    console.log(`Message count: ${messageCount}`);
    console.log(`Max context: ${maxContext}`);

    // Get different types of messages
    const userMessages = await chatUtil.getUserMessages();
    const characterMessages = await chatUtil.getCharacterMessages();
    const systemMessages = await chatUtil.getSystemMessages();

    console.log(`User messages: ${userMessages.length}`);
    console.log(`Character messages: ${characterMessages.length}`);
    console.log(`System messages: ${systemMessages.length}`);

    // Get last message and its token count
    const lastMessage = await chatUtil.getLastMessage();
    if (lastMessage) {
        const tokenCount = await chatUtil.getTokenCount(lastMessage.mes);
        console.log(`Last message token count: ${tokenCount}`);
        console.log(`Last message: ${lastMessage.mes.substring(0, 50)}...`);
    }

    // Update metadata with analysis results
    await chatUtil.updateChatMetadata({
        analysis: {
            timestamp: new Date().toISOString(),
            userMessageCount: userMessages.length,
            characterMessageCount: characterMessages.length,
            totalTokens: (await Promise.all(userMessages.map(msg => chatUtil.getTokenCount(msg.mes)))).reduce((sum, count) => sum + count, 0)
        }
    });
}

// Run the analysis
analyzeCurrentChat();
```