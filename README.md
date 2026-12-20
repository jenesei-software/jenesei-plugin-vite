# @jenesei-software/jenesei-plugin-vite

Collection of Vite plugins for automated project maintenance and asset generation.

## Features

This library provides three main Vite plugins:

1. **pluginUpdateIcons** - Automatically generates multiple icon sizes and formats from a source image
2. **pluginUpdateReadmePD** - Automatically updates README.md with peer dependency installation instructions
3. **pluginWriteBuildInfo** - Writes build metadata to a text file after bundle generation

## Plugins

### pluginUpdateIcons

Automatically generates icon files in various sizes and formats from a single source image using Sharp. Perfect for generating PWA icons, favicons, and application icons.

**Parameters:**
- `sizesBackgroundTransparent: number[]` - Array of pixel sizes for transparent background icons
- `sizesBackgroundWhite: number[]` - Array of pixel sizes for white background icons
- `backgroundIcons?: IconBackgroundGroup[]` - Custom opaque background variants:
  - `sizes: number[]` - pixel sizes;
  - `background: string` - opaque CSS color (for example `#FBF5E4` or `#ffffff`);
  - `suffix?: string` - filename suffix before `.png`, `-bg` by default; use `''` for `{prefix}-{size}x{size}.png`;
  - `includeInManifest?: boolean` - include in generated manifest, `true` by default;
  - `purpose?: string` - manifest purpose override.
- `sizesFavicon: number[]` - Pixel sizes combined into one multi-size `.ico` file
- `faviconFileName?: string` - ICO filename, `favicon.ico` by default
- `pathFaviconOutputDirectory?: string` - Directory for the ICO, `pathOutputDirectory` by default
- `faviconDensity?: number` - SVG rasterization density for the ICO, `384` by default
- `iconDensity?: number` - SVG rasterization density for PNG icons, `300` by default
- `manifest?: ManifestConfig` - Optional `manifest.webmanifest` generation:
  - `path: string` - output path for the manifest file;
  - `name: string`, `shortName?: string`, `description?: string`;
  - `startUrl?: string`, `scope?: string`, `display?: string`, `orientation?: string`;
  - `backgroundColor: string`, `themeColor: string`;
  - `iconsPath: string` - public URL path to icons directory (for example `/assets/icons`);
  - `prefix?: string` - manifest icon filename prefix, `props.prefix` by default;
  - `maskableFromSize?: number` - sizes >= threshold get `purpose: 'any maskable'`;
  - `faviconInManifest?: boolean` - include `favicon.ico` in manifest icons, `true` by default;
  - `faviconPath?: string`, `faviconFileName?: string`;
  - `extra?: Record<string, unknown>` - extra manifest fields (`shortcuts`, `categories`, etc.).
- `prefix: string` - Filename prefix for generated icons
- `pathInputFile: string` - Path to the source image file
- `pathOutputDirectory: string` - Directory where generated icons will be saved

Programmatic generation is also available without Vite:

```typescript
import { generateIcons } from '@jenesei-software/jenesei-plugin-vite'

const result = await generateIcons({
  pathInputFile: './public/assets/icons/icon.svg',
  pathOutputDirectory: './public/assets/icons',
  pathFaviconOutputDirectory: './public',
  prefix: 'icon',
  sizesBackgroundTransparent: [57, 64, 72, 76, 114, 120, 144, 152, 192, 256, 384, 512],
  sizesBackgroundWhite: [],
  backgroundIcons: [{ sizes: [180], background: '#FBF5E4', suffix: '', includeInManifest: false }],
  sizesFavicon: [16, 32, 48],
  faviconDensity: 300,
  manifest: {
    path: './public/manifest.webmanifest',
    name: 'StassieWine',
    shortName: 'StassieWine',
    description: 'Личная коллекция вин',
    backgroundColor: '#FBF5E4',
    themeColor: '#6B031D',
    iconsPath: '/assets/icons',
    maskableFromSize: 192,
    faviconInManifest: false,
  },
})
```

**Usage Example:**
```typescript
import { pluginUpdateIcons } from '@jenesei-software/jenesei-plugin-vite'

export default defineConfig({
  plugins: [
    pluginUpdateIcons({
      sizesBackgroundTransparent: [192, 512],
      sizesBackgroundWhite: [192, 512],
      sizesFavicon: [16, 32, 48],
      faviconFileName: 'favicon.ico',
      pathFaviconOutputDirectory: './public',
      prefix: 'app-icon',
      pathInputFile: './src/assets/logo.png',
      pathOutputDirectory: './public/icons'
    })
  ]
})
```

**Generated Files:**
- `{prefix}-{size}x{size}.png` - Transparent background (or custom opaque background when `suffix: ''`)
- `{prefix}-{size}x{size}-white.png` - White background
- `{prefix}-{size}x{size}{suffix}.png` - Custom opaque background from `backgroundIcons`
- `{faviconFileName}` - One ICO containing every size from `sizesFavicon` (PNG frames)
- `{manifest.path}` - Web app manifest when `manifest` config is passed

**Behaviour:**
- Generation runs in the awaited `buildStart` hook, so every icon exists before Vite empties `outDir` and copies `publicDir` into it. Generated files are always present in the build output.
- The build fails if `pathInputFile` does not exist, or if any requested size could not be generated. The thrown error lists every failed file with its reason.
- Duplicate output paths (for example the same size listed twice) are generated once.
- `buildStart` is a build hook, so icons are generated by `vite build` and not by `vite dev`.

### pluginUpdateReadmePD

Automatically updates your README.md file with installation instructions for all peer dependencies listed in package.json. Useful for maintaining up-to-date documentation.

**Parameters:**
- `insertionPoint: string` - Text marker in README where dependencies should be inserted
- `pathPackageJson: string` - Path to package.json file
- `pathReadme: string` - Path to README.md file

**Usage Example:**
```typescript
import { pluginUpdateReadmePD } from '@jenesei-software/jenesei-plugin-vite'

export default defineConfig({
  plugins: [
    pluginUpdateReadmePD({
      insertionPoint: '## Peer Dependencies',
      pathPackageJson: './package.json',
      pathReadme: './README.md'
    })
  ]
})
```

**How it works:**
1. Reads peer dependencies from package.json
2. Generates npm install commands for each dependency
3. Finds the insertion point in README.md
4. Updates the README with formatted installation instructions

### pluginWriteBuildInfo

Writes build metadata to a text file after Vite finishes generating the bundle. Useful for exposing the current app version, build mode, and build timestamp to runtime checks.

**Parameters:**
- `pathBuildInfo: string` - Path where the build info file should be written
- `version: string` - Application version to write
- `mode: string` - Vite mode to write

**Usage Example:**
```typescript
import path from 'node:path'
import process from 'node:process'
import { defineConfig, loadEnv } from 'vite'
import { pluginWriteBuildInfo } from '@jenesei-software/jenesei-plugin-vite'

export default defineConfig(({ mode }) => {
    const env = loadEnv(mode, process.cwd())
    const pkg = require('./package.json') as { version: string }

    return {
      plugins: [
        pluginWriteBuildInfo({
          pathBuildInfo: path.resolve(__dirname, 'build/build-info.txt'),
          version: pkg.version,
          mode
        })
      ]
    }
  })
```

**Generated File:**
```text
version: 2.6.0
mode: production
builtAt: 2026-06-14T00:00:00.000Z
```

## Installation

```bash
npm install @jenesei-software/jenesei-plugin-vite --save-dev
```

`pluginUpdateIcons` does not require consumers to install `sharp` manually. It is installed automatically as a dependency of this package.
