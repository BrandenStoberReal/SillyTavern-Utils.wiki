Welcome to the documentation for SillyTavern-Utils, a comprehensive utility library for building SillyTavern extensions.

## Table of Contents

- [[Logging-Utility|Logging Utility]]
- [[UI-Utility|UI Utility]]
- [[ValueTracker-Utility|ValueTracker Utility]]
- [[Context-Utility|Context Utility]]
- [[Settings-Utility|Settings Utility]]
- [[Character-Utility|Character Utility]]
- [[Chat-Utility|Chat Utility]]

## Overview

SillyTavern-Utils provides a collection of utilities to help developers build extensions for SillyTavern. The library includes tools for logging, UI components, settings management, context access, and integration with the ValueTracker plugin.

## Installation

To use SillyTavern-Utils in your extension:

```bash
npm install sillytavern-utils
```

Or include it directly in your extension file:

```typescript
import { logger, AddCheckbox, SettingsManager } from './path/to/sillytavern-utils';
```

## Quick Start

Here's a quick example of using some of the utilities:

```typescript
import { logger, AddCheckbox, SettingsManager, createSettingsSchema } from 'sillytavern-utils';

// Use the logging utility
logger.info('Extension loaded successfully');

// Define settings schema
const settingsSchema = createSettingsSchema({
  enableFeature: {
    type: 'checkbox',
    label: 'Enable Feature',
    description: 'Enable the awesome feature',
    value: true
  }
});

// Create settings manager
const settingsManager = new SettingsManager(settingsSchema, 'myExtension');

// Use UI utilities to create components
const container = document.getElementById('my-extension-settings');
settingsManager.render(container);
```