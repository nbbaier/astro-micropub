# astro-micropub

A production-ready Micropub resource server integration for Astro.

## Status

🚧 **Work in Progress** - Currently in MVP development

## Features (Planned)

- ✅ Full W3C Micropub specification compliance
- ✅ Create, update, and delete posts via Micropub
- ✅ Media endpoint with streaming uploads
- ✅ Token verification with external IndieAuth providers
- ✅ Pluggable storage adapters (Git, Database, Filesystem)
- ✅ CORS support for browser-based clients
- ✅ RFC 6750 compliant authentication

## Installation

```bash
bun add astro-micropub
```

## Quick Start

```typescript
// astro.config.mjs
import { defineConfig } from 'astro/config';
import micropub from 'astro-micropub';
import { DevFSAdapter } from 'astro-micropub/storage';

export default defineConfig({
  site: 'https://example.com',
  integrations: [
    micropub({
      indieauth: {
        authorizationEndpoint: 'https://indieauth.com/auth',
        tokenEndpoint: 'https://tokens.indieauth.com/token',
      },
      storage: {
        adapter: new DevFSAdapter({
          contentDir: 'src/content/posts',
        }),
      },
      site: {
        me: 'https://example.com/',
      },
    }),
  ],
});
```

## Documentation

See the `/docs` folder for detailed documentation (coming soon).

## Security

This repo is kept free of known `bun audit` findings and that is enforced in CI. One transitive chain (`astro › svgo › css-select`) has no patched release inside svgo's declared dependency ranges, so this repo pins the fixed family via a scoped `overrides` entry. Overrides do **not** propagate from dependencies — bun and npm both only apply them from your project root — so if you install this package and want your own audit clean, add the same override to your root `package.json`:

```json
{
  "overrides": {
    "svgo": {
      "css-select": "^7.0.0",
      "css-what": "^8.1.0"
    }
  }
}
```

Notes for integrators:

- `css-select` 7 is ESM-only, and svgo consumes it via `require(esm)`. Running svgo under Node therefore needs Node ≥ 22.12 (Astro 7 already requires ≥ 22.23.4, so this only matters if you bypass Astro's supported runtimes).
- The override can be dropped once svgo adopts `css-select` 7 upstream; check with `bun pm why css-select` whether the override is still needed.

## Development

```bash
# Install dependencies
bun install

# Run tests
bun run test

# Build
bun run build

# Lint/format
bun x ultracite fix
```

## License

MIT
