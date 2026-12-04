<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="Callsy: My fork of a calling app, set up as a Turborepo monorepo." src=".github/readme/hero-light.svg">
</picture>

My fork of [HouseOfTheDevs/Callsy](https://github.com/HouseOfTheDevs/Callsy), an early-stage calling app set up as a Turborepo monorepo.

## Layout

- `apps/web`: Next.js front end with Tailwind CSS and NextUI.
- `apps/backend`: a WebSocket server on port 8080 that relays each message to every other connected client, for use as a signalling channel.
- `packages/ui`: shared React components, hooks and providers.
- `packages/tailwind-config`, `packages/tsconfig`, `packages/eslint-config-custom`: shared configuration.

## Run

```bash
yarn install
yarn dev        # runs all apps in parallel through Turborepo
yarn build
```
