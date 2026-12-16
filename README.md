# Kumo UI Assets

A shared static asset library for Kumo projects. This repository centralizes Kumo brand assets and common UI images, distributes them through the npm registry, and makes them available via public CDNs.

## Resource Structure

```text
kumo-ui-asset/
├── brand/          # Kumo brand assets
│   ├── favicon.ico
│   ├── favicon.png
│   ├── kumo_icon.svg
│   ├── kumo_icon_dark.svg
│   ├── kumo_icon_white.svg
│   └── ...
├── images/         # Common UI images
│   ├── applications.png
│   ├── organizations.png
│   ├── providers.png
│   ├── users.png
│   └── ...
├── LICENSE
├── README.md
└── package.json
```

## CDN Usage

Assets are published to the npm registry and distributed through jsDelivr.

**Brand Logo**

```html
<img src="https://cdn.jsdelivr.net/npm/@kumo-group/kumo-ui-asset@0.1.0/brand/kumo_logo.svg">
```

**Common UI Images**

```html
<img src="https://cdn.jsdelivr.net/npm/@kumo-group/kumo-ui-asset@0.1.0/images/applications.png">
```

**Favicon**

```html
<link
  rel="icon"
  href="https://cdn.jsdelivr.net/npm/@kumo-group/kumo-ui-asset@0.1.0/brand/favicon.ico"
/>
```

Always use a specific package version in production to ensure consistent asset delivery.

## Publishing

Before publishing, verify the package contents:

```bash
pnpm pack --dry-run
```

Publish to the public npm registry:

```bash
npm publish --access public --registry=https://registry.npmjs.org/
```

Update the package version and publish a new release:

```bash
npm version patch
npm publish --access public --registry=https://registry.npmjs.org/
```

## Package & CDN

- **npm Package:** https://www.npmjs.com/package/@kumo-group/kumo-ui-asset
- **npm Registry:** https://registry.npmjs.org/
- **CDN Provider:** https://www.jsdelivr.com/

## Scope

This package contains shared public static assets, including:

- Kumo brand logos and favicons
- Common UI images and illustrations
- Other shared image resources

The following resources are maintained in separate packages and are intentionally excluded:

- CSS themes and design tokens
- Tailwind CSS styles and utilities
- React SVG icon components

## License

Apache License 2.0. See [LICENSE](./LICENSE) for details.
