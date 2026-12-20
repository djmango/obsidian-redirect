# Obsidian Redirect Service

A Cloudflare Worker that redirects web URLs to Obsidian vault URIs, making it easy to share deep links to your Obsidian notes.

## Usage

Access your Obsidian notes via URL:

```
https://o.skg.gg/vault/path/to/note
```

This redirects to:

```
obsidian://open?vault=vault&file=path/to/note
```

### Examples

- `https://o.skg.gg/myvault/People/Joe%20Schmoe`
- `https://o.skg.gg/myvault/Journal/2024-01-15`
- `https://o.skg.gg/work/Projects/Meeting%20Notes`

## Deployment

This project uses Cloudflare's built-in GitHub integration for automatic deployments.

### Initial Setup

1. **Configure DNS** (if not already set up):
   - In Cloudflare Dashboard → DNS
   - Add an AAAA record:
     - Type: `AAAA`
     - Name: `o`
     - Content: `100::`
     - Proxied: Yes

2. **Link GitHub Repository**:
   - Go to [Cloudflare Dashboard](https://dash.cloudflare.com/)
   - Navigate to Workers & Pages
   - Click "Create Application" → "Pages" → "Connect to Git"
   - Select your GitHub repository
   - Configure build settings:
     - Framework preset: None
     - Build command: (leave empty)
     - Build output directory: (leave empty)
   - Click "Save and Deploy"

### Automatic Deployment

Once configured, any push to your repository will automatically trigger a deployment to Cloudflare Workers.

### Manual Deployment

```bash
bun install
bun run deploy
```

Or with wrangler directly:

```bash
bunx wrangler login
bunx wrangler deploy
```

## Development

Run locally:

```bash
bun install
bun run dev
```

## License

Original project work in this revision is source-available under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE). Grants already made under Apache-2.0 remain in effect.

[Earlier versions](https://github.com/djmango/obsidian-redirect/tree/0c2434c32ea3be593b5d48655a9c755ae4b005b7) retain their original terms. Third-party rights and notices are unchanged.

New original contributions must be offered under MITNC-1.0 unless agreed otherwise in writing. Identify third-party material and its license when submitting.
