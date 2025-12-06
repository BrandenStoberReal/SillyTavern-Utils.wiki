The logging utility provides a configurable and consistent logging framework for extensions.

## Table of Contents

- [LogLevel Enum](#loglevel-enum)
- [LoggerOptions Interface](#loggeroptions-interface)
- [Logger Class](#logger-class)
- [Convenience Functions](#convenience-functions)
- [Examples](#examples)

## LogLevel Enum

Defines the available log levels with numeric values:

- `DEBUG` (0): Detailed diagnostic information
- `INFO` (1): General information messages
- `WARN` (2): Warning messages
- `ERROR` (3): Error messages
- `NONE` (4): No logging

## LoggerOptions Interface

Configuration options for the Logger:

- `level`: The log level (default: `LogLevel.INFO`)
- `prefix`: Prefix text for log messages (default: 'OutfitsExtension')
- `timestamp`: Whether to include timestamps (default: true)

## Logger Class

A configurable logger class that provides consistent logging throughout the application.

### Constructor

```typescript
new Logger(options?: LoggerOptions)
```

### Methods

- `debug(message, ...optionalParams)`: Logs a formatted debug message to the console (including timestamp, prefix, and
  level) if the current log level allows it
- `info(message, ...optionalParams)`: Logs a formatted info message to the console (including timestamp, prefix, and
  level) if the current log level allows it
- `warn(message, ...optionalParams)`: Logs a formatted warning message to the console (including timestamp, prefix, and
  level) if the current log level allows it
- `error(message, ...optionalParams)`: Logs a formatted error message to the console (including timestamp, prefix, and
  level) if the current log level allows it
- `setLevel(level)`: Sets the log level for this logger instance
- `setPrefix(prefix)`: Sets the prefix for this logger instance
- `static getDefaultLogLevel()`: Gets the default log level used when creating new Logger instances

## Convenience Functions

- `logDebug(message, ...optionalParams)`: Logs a debug message using the default logger instance
- `logInfo(message, ...optionalParams)`: Logs an info message using the default logger instance
- `logWarn(message, ...optionalParams)`: Logs a warning message using the default logger instance
- `logError(message, ...optionalParams)`: Logs an error message using the default logger instance

The default logger instance is available as `logger`.

## Examples

### Basic Usage

```typescript
import { Logger, LogLevel } from 'sillytavern-utils';

const logger = new Logger({
  level: LogLevel.DEBUG,
  prefix: 'MyExtension',
  timestamp: true
});

logger.info('Application started');
logger.error('An error occurred', error);
logger.warn('This is a warning message');
logger.debug('Debug information', { data: 'example' });
```

### Using Convenience Functions

```typescript
import { logInfo, logError } from 'sillytavern-utils';

logInfo('Simple info message');
logError('An error occurred', new Error('Something went wrong'));
```

### Changing Logger Settings

```typescript
import { logger, LogLevel } from 'sillytavern-utils';

// Change log level
logger.setLevel(LogLevel.WARN);

// Change prefix
logger.setPrefix('MyCustomExtension');

// Log with new settings
logger.info('This will not appear because level is WARN');
logger.warn('This warning will appear with new prefix');
```