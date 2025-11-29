## Overview
This documentation explains the recommended approach for loading CSS files in SillyTavern extensions using the Webpack-based build system. The approach demonstrated in this Outfit Tracking Extension serves as a best practice for extension developers.

## Prerequisites

Before implementing CSS loading in your extension, ensure you have:

1. A Webpack-based build system configured
2. The necessary CSS-related loaders and plugins installed:
   - `css-loader`
   - `mini-css-extract-plugin`
   - `postcss-loader` (optional, for PostCSS processing)

## Directory Structure

The recommended directory structure for CSS files is:

```
your-extension/
├── src/
│   ├── css/
│   │   ├── style.css          # Main CSS file
│   │   └── components/        # Optional: separate CSS files for components
│   │       └── ...
│   └── ...
├── dist/
│   ├── index.js               # Bundled JavaScript
│   └── style.css              # Bundled CSS
├── webpack.config.js
└── ...
```

## Step-by-Step Implementation

### 1. Create CSS Files

Create your CSS files in the `src/css/` directory. For example, `src/css/style.css`:

```css
@import "sillytavern-utils/src/styles/index.css";

/* Your extension's specific styles */
#your-extension-settings {
    padding: 15px;
    border-top: 1px solid #4a4a4a;
}

#your-extension-settings .inline-help {
    margin-bottom: 15px;
    color: #ccc;
}
```

### 2. Webpack Configuration

Configure your `webpack.config.js` to handle CSS files:

```javascript
import path from 'node:path';
import {fileURLToPath} from 'node:url';
import TerserPlugin from 'terser-webpack-plugin';
import MiniCssExtractPlugin from 'mini-css-extract-plugin';

const __dirname = import.meta.dirname ?? path.dirname(fileURLToPath(import.meta.url));

export default {
    entry: path.join(__dirname, 'src/index.ts'), // or .js
    output: {
        path: path.join(__dirname, 'dist/'),
        filename: 'index.js',
    },
    resolve: {
        extensions: ['.ts', '.js', '.css'],
    },
    module: {
        rules: [
            {
                test: /\.ts$/,
                use: 'ts-loader',
                exclude: /node_modules/,
            },
            {
                test: /\.css$/,
                use: [
                    MiniCssExtractPlugin.loader,
                    'css-loader',
                    'postcss-loader',
                ],
                include: [path.resolve(__dirname, 'src'), path.resolve(__dirname, 'node_modules')],
            },
            {
                test: /\.html$/,
                use: {loader: 'html-loader'},
            },
        ],
    },
    plugins: [
        new MiniCssExtractPlugin({
            filename: 'style.css',
        }),
    ],
    optimization: {
        minimizer: [
            new TerserPlugin({
                extractComments: false,
                terserOptions: {
                    format: {
                        comments: false,
                    },
                },
            }),
        ],
    },
};
```

### 3. Package.json Dependencies

Ensure your `package.json` includes the necessary dependencies:

```json
{
  "devDependencies": {
    "css-loader": "^7.1.2",
    "mini-css-extract-plugin": "^2.9.4",
    "postcss-loader": "^8.2.0",
    "postcss": "^8.5.6",
    "postcss-import": "^16.1.1",
    "style-loader": "^4.0.0"  // Only needed if using style-loader instead of MiniCssExtractPlugin
  }
}
```

### 4. Manifest Configuration

In your `manifest.json`, specify both the JavaScript and CSS files:

```json
{
  "display_name": "Your Extension Name",
  "loading_order": 1,
  "requires": [],
  "optional": [],
  "js": "dist/index.js",
  "css": "dist/style.css",  // This is the key part for CSS loading
  "author": "Your Name",
  "version": "1.0.0",
  "homePage": "https://github.com/your-repo",
  "auto_update": true
}
```

### 5. Import CSS in Your Code (Optional)

If you want to bundle your CSS with your JavaScript, you can import it directly in your TypeScript or JavaScript file:

```typescript
// In your main index.ts or index.js file
import './css/style.css';

// Rest of your extension code
```

### 6. Build Process

When you run `npm run build`, Webpack will:

1. Process all CSS files through the CSS loaders
2. Extract the final CSS to `dist/style.css`
3. Bundle JavaScript to `dist/index.js`
4. Both files will be loaded by SillyTavern when the extension loads

## Best Practices

### 1. CSS Naming Conventions
- Use specific IDs and classes to avoid conflicts with other extensions
- Example: `#outfit-extension-settings` instead of `#settings`

### 2. Importing Library Styles
- You can import styles from libraries like `sillytavern-utils` or other packages:
```css
@import "sillytavern-utils/src/styles/index.css";
@import "@fortawesome/fontawesome-free/css/all.css";
```

### 3. CSS Specificity
- Use high specificity selectors to prevent other extensions from overriding your styles
- Example: `#extension-id .component-class .specific-element`

### 4. Separate Concerns
- Keep component-specific styles in separate files within a `components/` directory
- Import them into your main `style.css` file

## Advanced Techniques

### PostCSS Integration
If you want to use PostCSS features, install and configure it:

```javascript
// In webpack.config.js
{
    test: /\.css$/,
    use: [
        MiniCssExtractPlugin.loader,
        'css-loader',
        {
            loader: 'postcss-loader',
            options: {
                postcssOptions: {
                    plugins: [
                        ['postcss-import', {}],
                        ['postcss-preset-env', {stage: 3}]
                    ]
                }
            }
        }
    ]
}
```

### Conditional CSS Loading
For more complex CSS loading scenarios, you can also dynamically add CSS to the page:

```javascript
// In your extension code
const link = document.createElement('link');
link.rel = 'stylesheet';
link.type = 'text/css';
link.href = '/scripts/extensions/your-extension/dist/style.css';
document.head.appendChild(link);
```

However, using the manifest method is recommended as it's more reliable and efficient.

## Troubleshooting

### CSS Not Loading
- Verify your `manifest.json` includes the `css` property
- Check that the file path in `manifest.json` matches the actual file location
- Ensure your build process generates the CSS file in the correct location

### Build Errors
- Make sure all CSS-related packages are properly installed
- Check that your Webpack configuration includes the CSS rules
- Verify that your CSS syntax is valid

### Style Conflicts
- Use more specific selectors to override potential conflicts
- Consider using CSS custom properties (variables) for consistent theming
- Test your extension with other popular extensions to identify conflicts

## Example: Complete CSS File

Here's an example of a well-structured CSS file for a SillyTavern extension:

```css
@import "sillytavern-utils/src/styles/index.css";

/* Main container */
#my-extension-container {
    padding: 1rem;
    background-color: var(--bg-color);
    border: 1px solid var(--border-color);
    border-radius: 4px;
}

/* Form elements */
#my-extension-container .form-group {
    margin-bottom: 1rem;
}

#my-extension-container label {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: bold;
}

#my-extension-container input,
#my-extension-container textarea,
#my-extension-container select {
    width: 100%;
    padding: 0.5rem;
    border: 1px solid var(--input-border-color);
    border-radius: 4px;
    background-color: var(--input-bg-color);
    color: var(--input-text-color);
}

/* Button styling */
#my-extension-container .btn {
    padding: 0.5rem 1rem;
    border: none;
    border-radius: 4px;
    cursor: pointer;
}

#my-extension-container .btn-primary {
    background-color: var(--accent-color);
    color: white;
}
```

This approach ensures that CSS files are properly loaded and integrated into SillyTavern extensions while following best practices for maintainability and compatibility.