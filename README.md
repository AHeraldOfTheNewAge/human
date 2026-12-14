# human

Next.js (TypeScript + Tailwind CSS, App Router) project where `node_modules/` and `.next/` stay inside the container while your pages, layouts, styles, and components live in `app/` and are bind-mounted into the dev container.

## Repository Layout

- `app/` — Next.js App Router pages, layouts, CSS, and components (bind-mounted to `/app/app`)
- `public/` — Static assets (bind-mounted to `/app/public`)
- `package.json`, `package-lock.json`, `next.config.ts`, `tsconfig.json`, `eslint.config.mjs` — Dependency manifests and Next.js/TypeScript/ESLint config
- `Containerfile`, `.containerignore`, `compose.yaml` — Container definition and dev bind-mount configuration

## Setup Commands Used

1. Scaffolded the Next.js TypeScript + Tailwind CSS (App Router) starter template into a temporary folder without installing `node_modules` on the host, then copied `app/`, `public/`, and the config files into the repository:

   ```bash
   npx --yes create-next-app@latest /tmp/next-scaffold --ts --tailwind --eslint --app --no-src-dir --import-alias "@/*" --use-npm --skip-install --yes
   ```

2. Generated `package-lock.json` without creating `node_modules/` on the host:

   ```bash
   npm install --package-lock-only
   ```

3. Built the `dev` container image from `Containerfile`:

   ```bash
   podman build --target dev -t human-dev -f Containerfile .
   ```

4. Verified Next.js route type generation, TypeScript typechecking, and ESLint inside the dev container with `app/` and `public/` bind-mounted:

   ```bash
   podman run --rm -v ./app:/app/app -v ./public:/app/public human-dev sh -c "npx next typegen && npx tsc --noEmit && npm run lint"
   ```

## Multi-Stage Dev Build Sequence

Running `podman build --target dev -t human-dev -f Containerfile .` executes these stages in `Containerfile`:

1. **`base`** (`FROM docker.io/library/node:22-alpine AS base`)
   Pulls the official Node.js 22 Alpine image as the shared base.
2. **`deps`** (`FROM base AS deps`)
   Installs `libc6-compat`, sets `WORKDIR /app`, copies `package.json`, `package-lock.json*`, and `.npmrc*`, and runs `npm ci` to install dependencies into `/app/node_modules`.
3. **`dev`** (`FROM base AS dev`)
   Installs `libc6-compat`, sets `WORKDIR /app`, configures `NODE_ENV=development`, `NEXT_TELEMETRY_DISABLED=1`, `HOSTNAME="0.0.0.0"`, and `PORT=3000`, copies `node_modules` from `deps` along with the project files, exposes port `3000`, and sets `CMD ["npm", "run", "dev"]`.

Because `--target dev` is specified, Podman stops at the `dev` stage and tags the resulting image as `localhost/human-dev:latest`. The `deps` stage remains cached as an intermediate image so subsequent builds reuse `/app/node_modules` unless `package-lock.json` changes.

## Running in Development

Start the dev server with live bind mounts for `app/` and `public/` (no `node_modules/` or `.next/` created on the host):

```bash
podman run --rm -p 3000:3000 -v ./app:/app/app -v ./public:/app/public -e WATCHPACK_POLLING=true human-dev
```

Or using `compose.yaml`:

```bash
podman compose up
# or: docker compose up
```

Then open `http://localhost:3000`.

## Useful Dev Commands

Run TypeScript typechecking and ESLint inside the container:

```bash
podman run --rm -v ./app:/app/app -v ./public:/app/public human-dev sh -c "npx next typegen && npx tsc --noEmit && npm run lint"
```

Add an npm package while keeping `node_modules/` out of the host directory:

```bash
npm install <package-name> --package-lock-only
podman build --target dev -t human-dev -f Containerfile .
```
