The Settings utility provides a type-safe way to manage extension settings with an automatically generated UI.

## Table of Contents

- [SettingType](#settingtype)
- [SettingDefinition Interface](#settingdefinition-interface)
- [SettingsSchema Interface](#settingsschema-interface)
- [SettingsManager Class](#settingsmanager-class)
- [Helper Functions](#helper-functions)
- [Examples](#examples)

## SettingType

Defines the supported setting types:
- `'checkbox'`: Boolean toggle
- `'textbox'`: Text input
- `'range'`: Numeric range slider
- `'button'`: Clickable button. Note that the `SettingsManager` only renders the button; you need to add your own event
  listeners to implement its functionality.

## SettingDefinition Interface

Defines the configuration for a single setting:
- `type`: The setting type
- `label`: The display label for the setting
- `description`: Optional description text
- `value`: The default value for the setting
- `placeholder`: Placeholder text for textbox (optional)
- `min`: Minimum value for range (optional)
- `max`: Maximum value for range (optional)
- `step`: Step size for range (optional)

## SettingsSchema Interface

An index signature interface that maps setting keys to their definitions.

## SettingsManager Class

Manages extension settings with type-safe access and UI rendering. Settings are loaded automatically on instantiation
and saved automatically (using `saveSettingsDebounced()`) whenever `set()` is called.

### Constructor

```typescript
new SettingsManager(defaultSettings, moduleName)
```
- `defaultSettings`: The default settings schema
- `moduleName`: The name of the module for storing settings

### Methods

- `get(key)`: Gets the value of a setting
- `set(key, value)`: Sets the value of a setting and saves it
- `render(container)`: Renders the settings UI to a collapsible group within the specified container

## Helper Functions

- `createSettingsSchema(schema)`: Helper function to create a settings schema with proper typing
- `registerSettingsPanel(settingsManager, extensionId, extensionName, logger?)`: Registers a settings panel in the
  SillyTavern settings UI. This function will wait for the SillyTavern `APP_READY` event before rendering the settings.
  It uses jQuery to append the settings panel to the DOM.

The Settings utility automatically handles saving and loading settings from SillyTavern's extension settings.

## Examples

### Creating Settings Schema

```typescript
import { createSettingsSchema } from 'sillytavern-utils';

// Define your settings schema
const mySettingsSchema = createSettingsSchema({
  enableFeature: {
    type: 'checkbox',
    label: 'Enable Feature',
    description: 'Enable the awesome feature',
    value: true
  },
  maxRetries: {
    type: 'range',
    label: 'Max Retries',
    description: 'Maximum number of retry attempts',
    value: 3,
    min: 1,
    max: 10,
    step: 1
  },
  apiKey: {
    type: 'textbox',
    label: 'API Key',
    description: 'Enter your API key',
    value: '',
    placeholder: 'Enter API key here'
  },
  resetButton: {
    type: 'button',
    label: 'Reset Settings',
    description: 'Click to reset all settings to defaults'
  }
});
```

### Using SettingsManager

```typescript
import { SettingsManager, createSettingsSchema } from 'sillytavern-utils';

// Define settings
const mySettingsSchema = createSettingsSchema({
  enableFeature: {
    type: 'checkbox',
    label: 'Enable Feature',
    description: 'Enable the awesome feature',
    value: true
  },
  maxRetries: {
    type: 'range',
    label: 'Max Retries',
    description: 'Maximum number of retry attempts',
    value: 3,
    min: 1,
    max: 10,
    step: 1
  }
});

// Create a settings manager
const settingsManager = new SettingsManager(mySettingsSchema, 'myExtension');

// Get a setting value
const isEnabled = settingsManager.get('enableFeature');
console.log('Feature enabled:', isEnabled);

// Set a setting value
settingsManager.set('maxRetries', 5);

// Render settings UI to a container
const container = document.getElementById('settings-container');
settingsManager.render(container);
```

### Registering Settings Panel

```typescript
import { SettingsManager, createSettingsSchema, registerSettingsPanel } from 'sillytavern-utils';

// Define and create settings manager
const mySettingsSchema = createSettingsSchema({
  enableFeature: {
    type: 'checkbox',
    label: 'Enable Feature',
    description: 'Enable the awesome feature',
    value: true
  }
});

const settingsManager = new SettingsManager(mySettingsSchema, 'myExtension');

// Register the settings panel in SillyTavern
await registerSettingsPanel(
  settingsManager,
  'myExtension',
  'My Extension',
  console // Optional logger
);
```

### Working with Settings Values

```typescript
import { SettingsManager, createSettingsSchema } from 'sillytavern-utils';

const settingsSchema = createSettingsSchema({
  volume: {
    type: 'range',
    label: 'Volume',
    description: 'Set the volume level',
    value: 75,
    min: 0,
    max: 100,
    step: 5
  },
  playerName: {
    type: 'textbox',
    label: 'Player Name',
    description: 'Enter your player name',
    value: 'Player1',
    placeholder: 'Enter player name'
  },
  notificationsEnabled: {
    type: 'checkbox',
    label: 'Enable Notifications',
    description: 'Receive notifications for events',
    value: true
  }
});

const settingsManager = new SettingsManager(settingsSchema, 'gameExtension');

// Get current settings
const volume = settingsManager.get('volume');
const playerName = settingsManager.get('playerName');
const notifications = settingsManager.get('notificationsEnabled');

console.log(`Volume: ${volume}, Player: ${playerName}, Notifications: ${notifications}`);

// Update settings
settingsManager.set('volume', 85);
settingsManager.set('playerName', 'NewPlayerName');
settingsManager.set('notificationsEnabled', false);
```

### Complete Example with UI

```typescript
import { 
  SettingsManager, 
  createSettingsSchema, 
  registerSettingsPanel 
} from 'sillytavern-utils';

// Define settings schema
const appSettings = createSettingsSchema({
  autoSave: {
    type: 'checkbox',
    label: 'Auto Save',
    description: 'Automatically save settings',
    value: true
  },
  fontSize: {
    type: 'range',
    label: 'Font Size',
    description: 'Set the font size for UI elements',
    value: 16,
    min: 10,
    max: 24,
    step: 1
  },
  serverUrl: {
    type: 'textbox',
    label: 'Server URL',
    description: 'URL of the game server',
    value: 'https://api.example.com',
    placeholder: 'https://api.example.com'
  },
  resetButton: {
    type: 'button',
    label: 'Reset to Defaults',
    description: 'Reset all settings to default values'
  }
});

// Create settings manager
const appSettingsManager = new SettingsManager(appSettings, 'appSettings');

// Register panel in SillyTavern
await registerSettingsPanel(
  appSettingsManager,
  'appSettings',
  'Application Settings'
);

// Use the settings in your application
const autoSaveEnabled = appSettingsManager.get('autoSave');
const fontSize = appSettingsManager.get('fontSize');
const serverUrl = appSettingsManager.get('serverUrl');

console.log(`Auto Save: ${autoSaveEnabled}, Font Size: ${fontSize}, Server URL: ${serverUrl}`);
```