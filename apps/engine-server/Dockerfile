# Build context: monorepo root (j:\New folder\AUREXARA AI Engine)
FROM node:22-alpine AS base
WORKDIR /app

RUN corepack enable && corepack prepare pnpm@9.15.0 --activate

# 1. Install workspace dependencies (only manifests for optimal Docker cache)
FROM base AS deps
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY apps/engine-server/package.json ./apps/engine-server/package.json
COPY packages/agent-runtime/package.json ./packages/agent-runtime/package.json
COPY packages/ai-core/package.json ./packages/ai-core/package.json
COPY packages/config/package.json ./packages/config/package.json
COPY packages/engine/package.json ./packages/engine/package.json
COPY packages/events/package.json ./packages/events/package.json
COPY packages/knowledge-core/package.json ./packages/knowledge-core/package.json
COPY packages/observability/package.json ./packages/observability/package.json
COPY packages/security/package.json ./packages/security/package.json

RUN pnpm install --frozen-lockfile --filter engine-server...

# 2. Typecheck & build engine-server
FROM deps AS builder
COPY tsconfig.base.json turbo.json ./
COPY packages ./packages
COPY apps/engine-server ./apps/engine-server
RUN pnpm --filter engine-server build

# 3. Lean runtime image (runs as non-root node user)
FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV PORT=8080

COPY --from=builder /app/package.json ./package.json
COPY --from=builder /app/pnpm-workspace.yaml ./pnpm-workspace.yaml
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/packages ./packages
COPY --from=builder /app/apps/engine-server ./apps/engine-server

RUN chown -R node:node /app
USER node

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:' + (process.env.PORT || 8080) + '/healthz').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

WORKDIR /app/apps/engine-server
CMD ["node_modules/.bin/tsx", "src/index.ts"]
