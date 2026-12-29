# DevUI Studio — Personal Local-First UI Component Library

A local-first component discovery studio and reusable UI library. It combines a Next.js application for browsing, previewing, and exporting components with a workspace package of reusable React components.

Built with Next.js, React, TypeScript, Tailwind CSS, Motion, and pnpm workspaces.

## Core workflow

Discover a component, preview it, customize its props, copy or export its source, and reuse it in another project.

## Key features

- Component catalog with live previews and responsive viewport controls
- Theme sandbox and interactive prop playground
- Search, favorites, collections, and browser-local preferences
- Source and CLI snippets, plus component package export
- Generated registry from `packages/ui/src/`

## Development

```bash
pnpm install
pnpm dev
```

Use `pnpm build` for a production build and `pnpm generate-registry` to rebuild the component registry. Run `pnpm test` for the configured test command. Check the root `package.json` for the complete workspace scripts.

## Structure

- `apps/web/` — Next.js catalog and playground
- `packages/ui/` — reusable component source
- `scripts/` — registry generation tooling

The MIT license applies to original code and documentation. Third-party component inspirations, dependencies, and assets remain subject to their own terms.
