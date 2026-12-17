# --- shared base: toolchain + workspace manifests ---
FROM node:24.22.0-alpine AS manifests
WORKDIR /app

# Required to compile native addons (re2) from source on Alpine (musl libc)
RUN apk add --no-cache python3 make g++

COPY package.json package-lock.json ./
COPY packages/shared/package.json ./packages/shared/
COPY packages/relay/package.json ./packages/relay/
COPY packages/telescope/package.json ./packages/telescope/

# --- production dependencies ---
# Installed from the manifests alone, never after a source COPY: a source-only
# change then reuses this stage, and the runtime node_modules layer copied from it
# keeps its digest instead of re-shipping ~400MB on every pull.
FROM manifests AS prod-deps
RUN npm ci --omit=dev
# npm nests a workspace's dependency under packages/<pkg>/node_modules when its
# version conflicts with the hoisted tree (e.g. pino pinned to 10.3.1). Ensure both
# directories exist so the runtime COPY below never fails when nothing is nested.
RUN mkdir -p packages/shared/node_modules packages/relay/node_modules

# --- build stage ---
FROM manifests AS builder
RUN npm ci

COPY tsconfig.base.json ./
COPY packages/shared/src ./packages/shared/src
COPY packages/shared/tsconfig.json ./packages/shared/
COPY packages/relay/src ./packages/relay/src
COPY packages/relay/tsconfig.json ./packages/relay/
COPY packages/relay/prisma ./packages/relay/prisma
COPY packages/relay/prisma.config.ts ./packages/relay/
COPY packages/telescope/src ./packages/telescope/src
COPY packages/telescope/index.html packages/telescope/vite.config.ts packages/telescope/tsconfig.json ./packages/telescope/

RUN npm run build -w packages/shared
RUN npm exec -w packages/relay -- prisma generate
RUN npm run build -w packages/relay
# Produces packages/telescope/dist/app.html — the bundled MCP Apps UI resource
RUN npm run build -w packages/telescope

# --- runtime stage ---
FROM node:24.22.0-alpine
WORKDIR /app

# Remove BusyBox's wget (CVE-2025-60876, CRLF/header injection in the request
# target — no upstream fix yet). It's just a symlink to the busybox multi-call
# binary and nothing in the relay uses it, so dropping it clears the scan finding.
RUN rm -f /usr/bin/wget

COPY package.json package-lock.json ./
COPY packages/shared/package.json ./packages/shared/
COPY packages/relay/package.json ./packages/relay/

# Production node_modules, built with the toolchain in prod-deps so the runtime
# stage needs none — includes compiled native addons (re2)
COPY --from=prod-deps /app/node_modules ./node_modules
COPY --from=prod-deps /app/packages/shared/node_modules ./packages/shared/node_modules
COPY --from=prod-deps /app/packages/relay/node_modules ./packages/relay/node_modules

COPY --from=builder /app/packages/shared/dist ./packages/shared/dist
COPY --from=builder /app/packages/relay/dist ./packages/relay/dist
# Bundled file browser UI — read from disk by mcp.ts via ../ui/app.html relative to dist/
COPY --from=builder /app/packages/telescope/dist/app.html ./packages/relay/ui/app.html
COPY packages/relay/prisma ./packages/relay/prisma
COPY packages/relay/prisma.config.ts ./packages/relay/

COPY --chmod=755 packages/relay/docker-entrypoint.sh ./
# No chown: /app stays root-owned and read-only to the node user (the relay
# writes nothing there), and a chown -R would duplicate node_modules into a
# second ~400MB layer.

USER node

EXPOSE 3000
ENTRYPOINT ["./docker-entrypoint.sh"]
