The Slash Commands utility provides a consistent, singleton-based interface for registering and managing slash commands in SillyTavern. It offers easy methods to register new commands, execute them programmatically, and manage the command lifecycle.

## Installation

To use the Slash Commands utility, import it from the SillyTavern Utils package:

```typescript
import { SlashCommandsUtil, slashCommandsUtil } from 'path/to/sillytavern-utils';
```

## Basic Usage

### Default slashCommandsUtil Instance

The utility provides a default singleton instance ready to use:

```typescript
import { slashCommandsUtil } from 'path/to/sillytavern-utils';

// Register a simple command
const success = slashCommandsUtil.registerSlashCommand(
  'hello',
  (namedArgs, unnamedArgs) => {
    return `Hello, ${unnamedArgs[0] || 'World'}!`;
  },
  {
    aliases: ['hi'],
    returns: 'Hello message',
    helpString: '<div>Say hello to someone</div>',
  }
);

if (success) {
  console.log('Slash command registered successfully');
} else {
  console.log('Failed to register slash command');
}
```

### Creating or Accessing Custom SlashCommandsUtil Instance

You can access the singleton instance using the static method:

```typescript
import { SlashCommandsUtil } from 'path/to/sillytavern-utils';

// Get the singleton instance
const slashCommandUtility = SlashCommandsUtil.getInstance();

// Use it to register commands
slashCommandUtility.registerSlashCommand(
  'status',
  () => {
    return 'System is operational';
  },
  {
    helpString: '<div>Get system status</div>'
  }
);
```

## Features

The Slash Commands utility provides:

- Register individual slash commands with name, callback, and options
- Register multiple commands at once
- Singleton-based access pattern for consistent usage

## API Reference

### SlashCommandsUtil Class

#### `getInstance(): SlashCommandsUtil`

Returns the singleton instance of SlashCommandsUtil:

```typescript
const slashCommandUtil = SlashCommandsUtil.getInstance();
```

#### `registerSlashCommand(name: string, callback: Function, options?: object): boolean`

Registers a new slash command:

```typescript
const success = slashCommandsUtil.registerSlashCommand(
  'greet',
  (namedArgs, unnamedArgs) => {
    const name = unnamedArgs[0] || 'Friend';
    return `Hello, ${name}!`;
  },
  {
    aliases: ['hello'],
    returns: 'Greeting message',
    helpString: '<div>Greet a user</div>',
    helpStringShort: '/greet [name] - Greet a user'
  }
);

if (success) {
  console.log('Command registered successfully');
} else {
  console.log('Failed to register command');
}
```

#### `registerMultipleSlashCommands(commands: Array): { success: number; failed: number; failedCommands: string[] }`

Registers multiple slash commands at once:

```typescript
const result = slashCommandsUtil.registerMultipleSlashCommands([
  {
    name: 'command1',
    callback: (namedArgs, unnamedArgs) => 'Command 1 executed',
    options: { helpString: '<div>Command 1 help</div>' }
  },
  {
    name: 'command2', 
    callback: (namedArgs, unnamedArgs) => 'Command 2 executed',
    options: { helpString: '<div>Command 2 help</div>' }
  }
]);

console.log(`Registered ${result.success} commands, ${result.failed} failed`);
```


## Complete Example

Here's a complete example showing different ways to use the Slash Commands utility:

```typescript
import { slashCommandsUtil } from 'path/to/sillytavern-utils';

function demonstrateSlashCommandsUtility() {
  // Register a simple command and check if registration was successful

  // Register a simple command
  const basicCommandRegistered = slashCommandsUtil.registerSlashCommand(
    'echo',
    (namedArgs, unnamedArgs) => {
      const message = unnamedArgs.join(' ') || 'No message provided';
      return `Echo: ${message}`;
    },
    {
      aliases: ['repeat'],
      returns: 'Echoed message',
      helpString: `
        <div>Echo command - repeats back your message</div>
        <div>
          <strong>Usage:</strong>
          <ul>
            <li><code>/echo [message]</code> - Echoes the provided message</li>
            <li><code>/repeat [message]</code> - Alias for echo</li>
          </ul>
        </div>
      `,
    }
  );

  if (basicCommandRegistered) {
    console.log('Echo command registered successfully');
  }

  // Register multiple commands at once
  const multipleResult = slashCommandsUtil.registerMultipleSlashCommands([
    {
      name: 'status',
      callback: () => {
        return 'System status: Operational';
      },
      options: {
        helpString: '<div>Get current system status</div>',
        returns: 'System status information'
      }
    },
    {
      name: 'uptime',
      callback: () => {
        return `Uptime: ${Date.now() % 100000} seconds`;
      },
      options: {
        helpString: '<div>Get system uptime</div>',
        returns: 'Uptime information'
      }
    }
  ]);

  console.log(`Multiple commands result: ${multipleResult.success} succeeded, ${multipleResult.failed} failed`);


  // Example of using named arguments
  slashCommandsUtil.registerSlashCommand(
    'config',
    (namedArgs, unnamedArgs) => {
      const action = unnamedArgs[0] || 'get';
      const key = namedArgs.key || 'default';
      const value = namedArgs.value || 'not set';
      
      if (action === 'set') {
        return `Setting ${key} = ${value}`;
      } else if (action === 'get') {
        return `Value of ${key} is: ${value}`;
      }
      return `Unknown action: ${action}`;
    },
    {
      helpString: `
        <div>Configuration command - manage settings</div>
        <div>
          <strong>Usage:</strong>
          <ul>
            <li><code>/config set --key=name --value=John</code> - Set a configuration value</li>
            <li><code>/config get --key=name</code> - Get a configuration value</li>
          </ul>
        </div>
      `,
    }
  );
}

// Call the function to demonstrate usage
demonstrateSlashCommandsUtility().catch(console.error);
```

## Best Practices

1. Check the return value of `registerSlashCommand` and `registerMultipleSlashCommands` to verify successful registration.

2. Use descriptive names and aliases for commands to make them user-friendly.

3. Provide helpful and clear help strings to guide users on how to use your commands.

4. Handle errors appropriately when registering commands.

5. Use the singleton instance (`slashCommandsUtil`) for consistency across your application rather than creating new instances.

6. When designing callbacks, properly handle both named and unnamed arguments to provide flexible command usage.

7. Be aware that the underlying SillyTavern slash command system must be available for command registration to succeed.