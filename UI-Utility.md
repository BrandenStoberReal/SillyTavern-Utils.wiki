The UI utility provides helper functions for creating HTML elements and managing slash commands in SillyTavern.

## Table of Contents

- [HTML Components](#html-components)
  - [Options Interfaces](#options-interfaces)
  - [Component Creation Functions](#component-creation-functions)
- [Slash Commands Utility](#slash-commands-utility)
- [Examples](#examples)

## HTML Components

All icons used throughout the UI components are sourced from the Font Awesome library.

### Options Interfaces

Different interfaces define the configuration options for various UI components:

#### BaseOptions
Basic options shared by most components:
- `id`: Unique identifier for the element
- `label`: Text label for the element
- `description`: Description text for the element
- `value`: Value of the component
- `class`: CSS classes to add to the component
- `labelClass`: CSS classes to add to the label
- `attributes`: Additional HTML attributes as key-value pairs
- `includeDescription`: Whether to include the description (default: true)

#### Specific Options Interfaces
- `CheckboxOptions`: Options for checkbox components (extends `BaseOptions`)
- `TextboxOptions`: Options for textbox components (extends `BaseOptions`) with additional `placeholder` property
- `RangeOptions`: Options for range slider components (extends `BaseOptions`) with additional `min`, `max`, and `step` properties
- `ButtonOptions`: Options for button components (extends `BaseOptions`) with additional `text` property
- `IconOptions`: Options for icon components (extends `BaseOptions`) with additional `iconName` and `iconClass` properties
- `IconButtonOptions`: Options for icon button components (extends `ButtonOptions`) with additional `iconName` and `iconPosition` properties
- `GroupOptions`: Options for group components (extends `BaseOptions`) with additional `title` property

#### HeaderButtonOptions Interface
Configuration for header buttons:
- `id`: Unique identifier for the button
- `iconName`: Name of the Font Awesome icon
- `title`: Tooltip text for the button
- `position`: Position of the button ('first', 'last', or a numeric index)
- `iconVariant`: The variant of the Font Awesome icon to use (e.g., 'solid', 'regular', 'light', 'duotone', 'thin').
  Defaults to 'solid'.

### Component Creation Functions

#### Container Components
- `createWrapper(options)`: Creates a wrapper element for UI components with configurable options
- `createLabel(forId, text, labelClass?)`: Creates a label element associated with a form control
- `createDescription(text)`: Creates a description element for UI components
- `AddGroup(parent, options)`: Adds a group element (fieldset) to the specified parent element
- `AddGalleryContainer(parent, options)`: Adds a gallery container element to the specified parent element
- `AddVerticalContainer(parent, options)`: Adds a vertical container element to the specified parent element
- `AddHorizontalContainer(parent, options)`: Adds a horizontal container element to the specified parent element

#### Input Components
- `AddCheckbox(parent, options, callback)`: Adds a checkbox element to the specified parent element
- `AddTextbox(parent, options, callback)`: Adds a textbox element to the specified parent element
- `AddRange(parent, options, callback)`: Adds a range slider element to the specified parent element, and displays the
  current value next to it.
- `AddButton(parent, options, callback)`: Adds a button element to the specified parent element
- `AddIconButton(parent, options, callback)`: Adds an icon button element to the specified parent element

#### Icon Components

- `createIcon(iconName, iconClass?, iconVariant?)`: Creates an icon element using Font Awesome classes

#### Header Components

- `AddHeaderButton(options)`: Adds a header button with a drawer functionality to the top header. When the button's
  drawer is opened, any other open drawers will be closed. The position of the button can be specified as 'first', '
  last', or a numeric index. If no position is specified, it will be prepended to the header.
  - Returns: `{content: HTMLElement, remove: () => void}` - An object containing the drawer content element and a function to remove the button

## Slash Commands Utility

### SlashCommandsUtil Class
A utility class for registering and managing SillyTavern slash commands.

#### Constructor
```typescript
new SlashCommandsUtil(options?)
```
Options can include:
- `logger`: Custom logger instance
- `prefix`: Logger prefix (default: 'SlashCommandsUtil')
- `prefix`: Logger prefix (default: 'SlashCommandsUtil')

#### Methods
- `registerSlashCommand(name, callback, options?)`: Register a new slash command
  - Parameters:
    - `name`: The command name (without the slash)
    - `callback`: The function to execute when the command is called. Can return a `string` or a `Promise<string>`.
    - `options`: Configuration options for the command (aliases, returns, helpString, helpStringShort)
  - Returns: boolean indicating success

- `registerMultipleSlashCommands(commands)`: Register multiple slash commands at once
  - Returns: `{ success: number, failed: number, failedCommands: string[] }`

- `unregisterSlashCommand(name)`: Unregister a slash command
  - Returns: boolean indicating success

- `unregisterMultipleSlashCommands(names)`: Unregister multiple slash commands at once
  - Returns: `{ success: number, failed: number, failedCommands: string[] }`

- `getAllCommands()`: Get all registered slash commands. Returns an array of `SillyTavern.SlashCommand` objects.

The default instance is available as `slashCommandsUtil`.

## Examples

### Creating UI Components

```typescript
import { AddCheckbox, AddTextbox, AddRange, AddGroup } from 'sillytavern-utils';

// Create a settings container
const settingsContainer = document.getElementById('my-settings');

// Add a group for settings
const settingsGroup = AddGroup(settingsContainer, {
  title: 'My Extension Settings',
  description: 'Configure the extension behavior'
});

// Add a checkbox
AddCheckbox(settingsGroup, {
  id: 'my-checkbox',
  label: 'Enable Feature',
  description: 'Enable the awesome feature',
  value: true
}, (value) => {
  console.log('Checkbox value changed:', value);
});

// Add a textbox
AddTextbox(settingsGroup, {
  id: 'my-textbox',
  label: 'API Key',
  description: 'Enter your API key',
  value: '',
  placeholder: 'Enter API key here'
}, (value) => {
  console.log('Textbox value changed:', value);
});

// Add a range slider
AddRange(settingsGroup, {
  id: 'my-range',
  label: 'Sensitivity',
  description: 'Adjust the sensitivity level',
  value: 50,
  min: 0,
  max: 100,
  step: 5
}, (value) => {
  console.log('Range value changed:', value);
});
```

### Creating Header Button

```typescript
import { AddHeaderButton } from 'sillytavern-utils';

// Add a header button with drawer functionality
const { content, remove } = AddHeaderButton({
  id: 'my-extension-button',
  iconName: 'fa-cog',
  title: 'My Extension Settings',
  position: 'first'
});

// Add content to the drawer
const settingsContent = document.createElement('div');
settingsContent.innerHTML = '<p>My Extension Settings Content</p>';
content.appendChild(settingsContent);
```

### Using Slash Commands

```typescript
import { SlashCommandsUtil } from 'sillytavern-utils';

const slashUtil = new SlashCommandsUtil();

// Register a simple slash command
slashUtil.registerSlashCommand('hello', (args, text) => {
  return 'Hello, world!';
}, {
  aliases: ['hi', 'greetings'],
  helpString: '<div>/hello command - Greets the user</div>',
  helpStringShort: '/hello command'
});

// Register multiple commands at once
slashUtil.registerMultipleSlashCommands([
  {
    name: 'echo',
    callback: (args, text) => {
      return `You said: ${text.join(' ')}`;
    },
    options: {
      helpString: '<div>/echo [text] - Echoes back the provided text</div>'
    }
  },
  {
    name: 'time',
    callback: (args, text) => {
      return `Current time: ${new Date().toLocaleTimeString()}`;
    }
  }
]);
```