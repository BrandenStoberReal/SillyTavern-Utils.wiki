This utility provides a type-safe way to manage extension settings in SillyTavern extensions with built-in UI rendering capabilities.

## Features

- Type-safe settings management
- Automatic UI rendering for settings
- Support for multiple setting types (checkbox, textbox, range, button)
- Integration with SillyTavern's settings system
- Compatibility with existing UI utilities

## Installation

The settings utility is part of the sillytavern-utils package and can be imported as follows:

```typescript
import { SettingsManager, createSettingsSchema, registerSettingsPanel } from 'sillytavern-utils';
```

## Usage

### 1. Define Settings Schema

Create a schema that defines your extension's settings:

```typescript
import { createSettingsSchema } from 'sillytavern-utils';

const myExtensionSchema = createSettingsSchema({
    debugMode: {
        type: 'checkbox',
        label: 'Debug Mode',
        description: 'Enable debug logging in the browser console.',
        value: false,
    },
    apiEndpoint: {
        type: 'textbox',
        label: 'API Endpoint',
        description: 'The endpoint URL for API requests.',
        value: 'https://api.example.com',
        placeholder: 'https://api.example.com',
    },
    maxRetries: {
        type: 'range',
        label: 'Max Retries',
        description: 'Maximum number of retry attempts for failed requests.',
        value: 3,
        min: 1,
        max: 10,
        step: 1,
    },
} as const);
```

### 2. Create Settings Manager

Instantiate a SettingsManager with your schema:

```typescript
import { SettingsManager } from 'sillytavern-utils';

const settingsManager = new SettingsManager(myExtensionSchema, 'MyExtension');
```

### 3. Access Settings

Get and set setting values:

```typescript
// Get a setting value
const debugMode = settingsManager.get('debugMode');

// Set a setting value
settingsManager.set('debugMode', true);
```

### 4. Render Settings UI

Render the settings UI in any container:

```typescript
const container = document.getElementById('my-settings-container');
settingsManager.render(container);
```

### 5. Register Settings Panel

Register the settings panel with SillyTavern:

```typescript
import { registerSettingsPanel } from 'sillytavern-utils';
import { Logger } from 'sillytavern-utils';

const logger = new Logger({ prefix: 'MyExtension' });

registerSettingsPanel(
    settingsManager,
    'my-extension',  // extension ID
    'My Extension',  // extension name
    logger           // optional logger
);
```

## Supported Setting Types

- `checkbox`: Boolean settings
- `textbox`: Text input settings
- `range`: Numeric range slider settings
- `button`: Action buttons (for triggering events)

## Example Complete Implementation

```typescript
import { SettingsManager, createSettingsSchema, registerSettingsPanel } from 'sillytavern-utils';
import { Logger } from 'sillytavern-utils';

// Define schema
const mySchema = createSettingsSchema({
    debugMode: {
        type: 'checkbox',
        label: 'Debug Mode',
        description: 'Enable debug logging in the browser console.',
        value: false,
    },
    apiEndpoint: {
        type: 'textbox',
        label: 'API Endpoint',
        description: 'The endpoint URL for API requests.',
        value: 'https://api.example.com',
        placeholder: 'https://api.example.com',
    },
    maxRetries: {
        type: 'range',
        label: 'Max Retries',
        description: 'Maximum number of retry attempts for failed requests.',
        value: 3,
        min: 1,
        max: 10,
        step: 1,
    },
} as const);

// Create settings manager
const settingsManager = new SettingsManager(mySchema, 'MyExtension');

// Create logger instance
const logger = new Logger({ prefix: 'MyExtension' });

// Register settings panel with SillyTavern
registerSettingsPanel(settingsManager, 'my-extension', 'My Extension', logger);

// Use settings in your extension
function doSomething() {
    const debugMode = settingsManager.get('debugMode');
    const apiEndpoint = settingsManager.get('apiEndpoint');
    const maxRetries = settingsManager.get('maxRetries');

    if (debugMode) {
        logger.info('Debug mode is enabled');
    }

    // Use the settings values in your logic
}
```