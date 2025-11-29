# Bundling sillytavern-utils Styles with Webpack

This document explains how to properly bundle CSS from the `sillytavern-utils` library into a single CSS file using Webpack, which is especially useful when you want to combine your project's CSS with styles from `sillytavern-utils`.

## The Problem

When developing a Webpack-based SillyTavern extension using `sillytavern-utils`, you may encounter scenarios where you want to:
- Include CSS from the `sillytavern-utils` library in your project
- Bundle all CSS (both your own and from `sillytavern-utils`) into a single output file
- Ensure the CSS is processed and minified properly during the build process

The challenge arises with `sillytavern-utils` because:
- It dynamically injects CSS at runtime via the `sillytavern-utils/styles` import
- The CSS is not processed by Webpack's CSS extraction plugins by default
- You want to bundle everything into a single CSS file in the `dist` directory

## Solution Overview

The approach uses PostCSS with the `postcss-import` plugin to resolve and inline CSS imports at build time, allowing Webpack to properly bundle all CSS into a single file. This replaces the runtime CSS injection with build-time CSS inclusion.

## Step-by-Step Guide

### 1. Install Required Dependencies

First, install the necessary packages:

```bash
npm install --save-dev postcss postcss-import postcss-loader css-loader mini-css-extract-plugin
```

### 2. Update Webpack Configuration

Update your `webpack.config.js` to include PostCSS in the CSS processing pipeline:

```javascript
const path = require('path');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  // ... other configuration
  module: {
    rules: [
      {
        test: /\.css$/,
        use: [
          MiniCssExtractPlugin.loader,
          'css-loader',
          'postcss-loader'
        ],
        include: [path.resolve(__dirname, 'src'), path.resolve(__dirname, 'node_modules')],
      },
      // ... other rules
    ]
  },
  plugins: [
    new MiniCssExtractPlugin({
      filename: 'style.css', // Output filename for the bundled CSS
    }),
    // ... other plugins
  ],
  // ... rest of configuration
};
```

### 3. Create PostCSS Configuration

Create a `postcss.config.cjs` (or `postcss.config.js` depending on your project type) file in your project root:

```javascript
module.exports = {
  plugins: [
    require('postcss-import')(),
    // Add other PostCSS plugins as needed (e.g., autoprefixer)
  ]
}
```

**Note:** If your project uses ES modules (has `"type": "module"` in package.json), use `.cjs` extension for the PostCSS config file.

### 4. Update CSS Files

In your project's CSS files, use standard `@import` statements to include the `sillytavern-utils` CSS:

```css
@import "sillytavern-utils/src/styles/index.css";

/* Your extension-specific styles */
.my-extension-setting {
  /* custom styling */
}
```

### 5. Remove Redundant JavaScript Imports

If you previously imported CSS in your JavaScript/TypeScript files like:

```javascript
import 'sillytavern-utils/styles'; // This dynamically injects CSS at runtime
```

You can remove this import since the CSS is now being included via PostCSS and will be part of the bundled CSS file.

### 6. Update JavaScript Imports

Keep JavaScript-specific imports for library functionality:

```javascript
// Import only the functionality you need, not the styles
import { AddHeaderButton, Logger } from 'sillytavern-utils';
```

## Considerations and Best Practices

### ES Module Projects

If your project has `"type": "module"` in package.json, you must use `.cjs` extension for PostCSS configuration files since PostCSS doesn't natively support ES modules.

### Library Compatibility

This approach works best with `sillytavern-utils` because:
- It has CSS files available in its source distribution
- It doesn't require runtime CSS injection for basic functionality

Some other libraries may still require runtime CSS injection for dynamic features.

### Performance

- The final CSS is bundled into a single file, reducing HTTP requests
- CSS is processed through the same pipeline as your project CSS (minification, etc.)
- Build times may increase slightly due to additional processing

### Alternative Approach: Manual Copy

If PostCSS doesn't work for some reason, you can manually copy the `sillytavern-utils` CSS content to your project and import it directly, but this approach is harder to maintain across library updates.

## Troubleshooting

### Module Resolution Issues

If PostCSS can't resolve a module with an `@import` statement, try:

1. Using a relative path to the node_modules directory
2. Checking if `sillytavern-utils` exposes CSS files in its package exports
3. Verifying the correct path to the CSS file within the library

### Build Errors

Common errors and solutions:

- `"postcss-loader" not found`: Install `postcss-loader` as a dev dependency
- `module is not defined`: Rename config file from `.js` to `.cjs` if using ES modules
- CSS not being bundled: Check that the `MiniCssExtractPlugin` is correctly configured

## Example

Here's a complete example of how this setup might look in a SillyTavern extension:

**src/css/style.css:**
```css
@import "sillytavern-utils/src/styles/index.css";

/* Extension-specific styles */
#my-extension-settings {
  padding: 15px;
  border-top: 1px solid #4a4a4a;
}
```

**src/index.ts:**
```javascript
import './css/style.css';  // Only import the CSS file, not sillytavern-utils/styles
import { AddHeaderButton, Logger } from 'sillytavern-utils';  // Import JS functionality separately

// Your extension code
```

This setup ensures all CSS (both `sillytavern-utils` and your extension's styles) is bundled into a single file while keeping JavaScript imports clean and functional.

Remember to reference the output CSS file in your ``manifest.json``.