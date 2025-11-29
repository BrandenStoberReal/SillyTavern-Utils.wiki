The HTML utility provides a collection of functions for creating and managing HTML elements in SillyTavern extensions. It offers a consistent way to generate UI components like checkboxes, textboxes, buttons, and groups with proper styling and event handling.

## Installation

To use the HTML utility, import the functions from the SillyTavern Utils package:

```typescript
import {
  AddCheckbox,
  AddTextbox,
  AddButton,
  AddIconButton,
  AddGroup,
  AddGalleryContainer,
  AddVerticalContainer,
  AddHorizontalContainer,
  AddHeaderButton
} from 'sillytavern-utils';
```

## CSS Styling

The HTML utility components use CSS classes prefixed with `sillytavern-lib-` for consistent styling. To apply the default styles to your components, you need to import the CSS in one of the following ways:

### Import via JavaScript/TypeScript (Recommended)

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';

// Then use the HTML utility functions
import { AddCheckbox } from 'sillytavern-utils';

const parentElement = document.getElementById('my-form');
const checkbox = AddCheckbox(parentElement, { label: 'Enable Feature' }, (value) => {
  console.log('Checkbox value:', value);
});
```

### Import CSS directly

```typescript
import 'sillytavern-utils/dist/styles/index.css';
```

## Basic Usage

### Creating a Checkbox

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddCheckbox } from 'sillytavern-utils';

const parentElement = document.getElementById('my-form');

const checkbox = AddCheckbox(
  parentElement,
  {
    id: 'my-checkbox',
    label: 'Enable Feature',
    value: true,
    description: 'Toggle this feature on or off'
  },
  (value) => {
    console.log('Checkbox value changed:', value);
  }
);
```

### Creating a Textbox

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddTextbox } from 'sillytavern-utils';

const parentElement = document.getElementById('my-form');

const textbox = AddTextbox(
  parentElement,
  {
    id: 'my-textbox',
    label: 'Enter Name',
    value: 'Default Value',
    placeholder: 'Enter text here...',
    description: 'Enter the name for this setting'
  },
  (value) => {
    console.log('Textbox value changed:', value);
  }
);
```

### Creating a Button

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddButton } from 'sillytavern-utils';

const parentElement = document.getElementById('my-form');

const button = AddButton(
  parentElement,
  {
    id: 'my-button',
    text: 'Click Me',
    description: 'This button performs an action'
  },
  (event) => {
    console.log('Button clicked!');
  }
);
```

### Creating an Icon Button

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddIconButton } from 'sillytavern-utils';

const parentElement = document.getElementById('my-form');

const iconButton = AddIconButton(
  parentElement,
  {
    id: 'my-icon-button',
    text: 'Save',
    iconName: 'floppy-disk',
    iconPosition: 'left'
  },
  (event) => {
    console.log('Icon button clicked!');
  }
);
```

### Creating Groups

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddGroup } from 'sillytavern-utils';

const parentElement = document.getElementById('my-form');

const group = AddGroup(
  parentElement,
  {
    title: 'Advanced Settings',
    description: 'These are advanced configuration options'
  }
);
```

## Configuration Options

The HTML utility functions accept various configuration options:

### BaseOptions (shared by most components)
- `id` (optional): The ID of the element
- `label` (optional): The label text for the element
- `description` (optional): Description text to display below the element
- `value` (optional): The initial value of the element
- `class` (optional): Additional CSS classes to apply to the wrapper element
- `labelClass` (optional): Additional CSS classes to apply to the label element
- `attributes` (optional): Additional HTML attributes to apply to the element
- `includeDescription` (optional): Whether to include the description element (default: `true`)

### Specialized Options
- `CheckboxOptions`: Extends BaseOptions with boolean `value` property
- `TextboxOptions`: Extends BaseOptions with `placeholder` string property
- `RangeOptions`: Extends BaseOptions with numeric properties `min`, `max`, `step`
- `ButtonOptions`: Extends BaseOptions with required `text` property
- `IconOptions`: Extends BaseOptions with `iconName` and `iconClass` properties
- `IconButtonOptions`: Extends ButtonOptions with `iconName` and `iconPosition` properties
- `GroupOptions`: Extends BaseOptions with required `title` property

## API Reference

### Container Functions

#### `AddGroup(parent: HTMLElement, options: GroupOptions)`

Adds a group element (fieldset) to the specified parent element.

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddGroup } from 'sillytavern-utils';

const group = AddGroup(parentElement, {
  title: 'My Group',
  description: 'Group description',
  class: 'additional-class'
});
```

#### `AddGalleryContainer(parent: HTMLElement, options: BaseOptions)`

Adds a gallery container element to the specified parent element.

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddGalleryContainer } from 'sillytavern-utils';

const gallery = AddGalleryContainer(parentElement, {
  id: 'my-gallery',
  class: 'sillytavern-lib-gallery'
});
```

#### `AddVerticalContainer(parent: HTMLElement, options: BaseOptions)`

Adds a vertical container element to the specified parent element.

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddVerticalContainer } from 'sillytavern-utils';

const vertical = AddVerticalContainer(parentElement, {
  id: 'my-vertical',
  class: 'sillytavern-lib-vertical-group'
});
```

#### `AddHorizontalContainer(parent: HTMLElement, options: BaseOptions)`

Adds a horizontal container element to the specified parent element.

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddHorizontalContainer } from 'sillytavern-utils';

const horizontal = AddHorizontalContainer(parentElement, {
  id: 'my-horizontal',
  class: 'sillytavern-lib-horizontal-group'
});
```

### Input Functions

#### `AddCheckbox(parent: HTMLElement, options: CheckboxOptions, callback: (value: boolean) => void)`

Adds a checkbox element to the specified parent element and returns the checkbox input element.

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddCheckbox } from 'sillytavern-utils';

const checkbox = AddCheckbox(parentElement, {
  id: 'checkbox-id',
  label: 'Checkbox Label',
  value: true,
  description: 'Checkbox description'
}, (value) => {
  console.log('Checkbox is now:', value);
});
```

#### `AddTextbox(parent: HTMLElement, options: TextboxOptions, callback: (value: string) => void)`

Adds a textbox element to the specified parent element and returns the textbox input element.

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddTextbox } from 'sillytavern-utils';

const textbox = AddTextbox(parentElement, {
  id: 'textbox-id',
  label: 'Textbox Label',
  value: 'Default value',
  placeholder: 'Placeholder text'
}, (value) => {
  console.log('Textbox value:', value);
});
```

#### `AddButton(parent: HTMLElement, options: ButtonOptions, callback: (event: MouseEvent) => void)`

Adds a button element to the specified parent element and returns the button element.

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddButton } from 'sillytavern-utils';

const button = AddButton(parentElement, {
  id: 'button-id',
  text: 'Button Text',
  label: 'Button Label'
}, (event) => {
  console.log('Button clicked');
});
```

#### `AddIconButton(parent: HTMLElement, options: IconButtonOptions, callback: (event: MouseEvent) => void)`

Adds an icon button element to the specified parent element and returns the button element.

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddIconButton } from 'sillytavern-utils';

const iconButton = AddIconButton(parentElement, {
  id: 'icon-button-id',
  text: 'Button Text',
  iconName: 'gear',
  iconPosition: 'left'
}, (event) => {
  console.log('Icon button clicked');
});
```

### Special Functions

#### `AddHeaderButton(options: HeaderButtonOptions)`

Adds a header button with a drawer functionality to the top header.

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';
import { AddHeaderButton } from 'sillytavern-utils';

const { content, remove } = AddHeaderButton({
  id: 'my-header-button',
  iconName: 'cog',
  title: 'My Extension Settings',
  position: 'first'
});

// Add content to the drawer
content.innerHTML = '<p>Drawer content goes here</p>';

// Later, remove the button if needed
// remove();
```

`HeaderButtonOptions` includes:
- `id`: The ID for the button container
- `iconName`: The Font Awesome icon name
- `title`: The title/tooltip for the button
- `position`: Where to place the button ('first', 'last', or a number index)

## Helper Functions

The HTML utility also provides several helper functions for creating common elements:

### `createWrapper(options: BaseOptions)`

Creates a wrapper element for UI components with configurable options.

### `createLabel(forId: string, text: string, labelClass?: string)`

Creates a label element associated with a form control.

### `createDescription(text: string)`

Creates a description element for UI components.

### `createIcon(iconName: string, iconClass?: string)`

Creates an icon element using Font Awesome classes.

## Complete Example

Here's a complete example showing how to use the HTML utility to build a form with CSS styling:

```typescript
// Import the styles to apply default CSS to generated components
import 'sillytavern-utils/styles';

import {
  AddGroup,
  AddCheckbox,
  AddTextbox,
  AddButton,
  AddIconButton,
  AddHorizontalContainer
} from 'sillytavern-utils';

// Get parent element
const parentElement = document.getElementById('settings-container');

// Create a group
const settingsGroup = AddGroup(parentElement, {
  title: 'Settings',
  description: 'Configure your settings here'
});

// Add a checkbox
AddCheckbox(settingsGroup, {
  id: 'feature-toggle',
  label: 'Enable Feature',
  value: true,
  description: 'Toggle this feature on or off'
}, (value) => {
  console.log('Feature enabled:', value);
});

// Add a textbox
AddTextbox(settingsGroup, {
  id: 'user-name',
  label: 'User Name',
  value: 'Default User',
  placeholder: 'Enter your name'
}, (value) => {
  console.log('Name changed to:', value);
});

// Add a horizontal container for buttons
const buttonContainer = AddHorizontalContainer(settingsGroup, {
  class: 'button-row'
});

// Add a regular button
AddButton(buttonContainer, {
  id: 'save-button',
  text: 'Save'
}, (event) => {
  console.log('Settings saved');
});

// Add an icon button
AddIconButton(buttonContainer, {
  id: 'reset-button',
  text: 'Reset',
  iconName: 'undo',
  iconPosition: 'left'
}, (event) => {
  console.log('Settings reset');
});
```

## Styling

The HTML utility automatically applies CSS classes prefixed with `sillytavern-lib-` to ensure consistent styling with the SillyTavern UI. Standard CSS classes applied include:

- `sillytavern-lib-option` - Wrapper for options
- `sillytavern-lib-option-label-input` - Wrapper for label and input elements
- `sillytavern-lib-option-description` - Description elements
- `sillytavern-lib-group` - Group/fieldset elements
- `sillytavern-lib-gallery` - Gallery containers
- `sillytavern-lib-vertical-group` - Vertical containers
- `sillytavern-lib-horizontal-group` - Horizontal containers

## Best Practices

1. Always provide meaningful labels and descriptions for accessibility.
2. Use consistent IDs for elements to allow for proper form management.
3. Handle user input in the callback functions appropriately.
4. Use the container functions to group related elements logically.
5. Clean up header buttons using the `remove` function when no longer needed.