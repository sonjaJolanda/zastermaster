# Multi-stage ship image for Zaster Master (Wasp 0.27).
# Targets: server-production | client-production
#
# Builds Wasp inside Docker so end users only need Docker Desktop.
# Wasp 0.27 `wasp build` output lives in `.wasp/out/`.

ARG NODE_IMAGE=node:26.15.1-bookworm
ARG NODE_ALPINE=node:26.15.1-alpine3.24
ARG WASP_VERSION=0.27.0

# ─── 1) wasp build ───────────────────────────────────────────────
FROM ${NODE_IMAGE} AS wasp-builder
ARG WASP_VERSION
ENV WASP_TELEMETRY_DISABLED=1
RUN npm install -g "@wasp/cli@${WASP_VERSION}"
WORKDIR /app
COPY . .
RUN wasp version \
  && wasp install \
  && wasp build \
  && if [ ! -d .wasp/out/src ] && [ -d .wasp/out/user/src ]; then \
       cp -a .wasp/out/user/src .wasp/out/src; \
     fi \
  && test -d .wasp/out/server \
  && test -f .wasp/out/package.json \
  && test -d .wasp/out/src \
  && ls -la .wasp/out

# ─── 2) server npm bundle (mirrors Wasp-generated Dockerfile) ───
FROM ${NODE_ALPINE} AS node
RUN apk --no-cache -U upgrade

FROM node AS server-builder
# Native deps (and Apple Silicon builds) need python3 + a compiler toolchain.
RUN apk add --no-cache python3 build-base libtool autoconf automake
WORKDIR /app
COPY --from=wasp-builder /app/.wasp/out/package.json .
COPY --from=wasp-builder /app/.wasp/out/package-lock.json .
COPY --from=wasp-builder /app/.wasp/out/server/package.json .wasp/out/server/
COPY --from=wasp-builder /app/.wasp/out/sdk/wasp/package.json .wasp/out/sdk/wasp/
COPY --from=wasp-builder /app/.wasp/out/libs .wasp/out/libs
# First install fills npm's cache; the full install runs after the code is copied.
RUN npm ci --ignore-scripts
COPY --from=wasp-builder /app/.wasp/out/db/schema.prisma .wasp/out/db/
COPY --from=wasp-builder /app/.wasp/out/tsconfig*.json ./
COPY --from=wasp-builder /app/.wasp/out/types .wasp/out/types
COPY --from=wasp-builder /app/.wasp/out/sdk .wasp/out/sdk
COPY --from=wasp-builder /app/.wasp/out/server .wasp/out/server
COPY --from=wasp-builder /app/.wasp/out/src ./src
RUN npm ci
WORKDIR /app/.wasp/out/server
RUN npx prisma generate --schema='../db/schema.prisma'
RUN npm run bundle && node prepareProduction.ts

# ─── 3) server runtime ──────────────────────────────────────────
FROM node AS server-production
ENV NODE_ENV=production
WORKDIR /app/.wasp/out/server
COPY --from=server-builder /app/.wasp/out/server/production/node_modules ./node_modules
COPY --from=server-builder /app/.wasp/out/server/package.json ./
COPY --from=server-builder /app/.wasp/out/server/loadDotEnv.cjs ./
COPY --from=wasp-builder /app/.wasp/out/db/ /app/.wasp/out/db/
COPY --from=server-builder /app/.wasp/out/server/production/bundle ./bundle
COPY --from=wasp-builder /app/categories_seed.json /app/categories_seed.json
# Background picker reads rasters from public/design (cwd is /app at runtime)
COPY --from=wasp-builder /app/public /app/public
EXPOSE 3001
ENTRYPOINT ["npm", "run", "start-production"]

# ─── 4) client static build (vite from project root) ────────────
FROM wasp-builder AS client-builder
ARG REACT_APP_API_URL=http://zastermaster:3002
ENV REACT_APP_API_URL=${REACT_APP_API_URL}
WORKDIR /app
# node_modules already present from wasp install/build in wasp-builder
RUN REACT_APP_API_URL=${REACT_APP_API_URL} npx vite build \
  && test -f .wasp/out/web-app/build/200.html \
  && cp .wasp/out/web-app/build/200.html .wasp/out/web-app/build/index.html

# ─── 5) client runtime (SPA) ────────────────────────────────────
FROM pierrezemb/gostatic AS client-production
COPY --from=client-builder /app/.wasp/out/web-app/build /srv/http
CMD ["-fallback", "index.html", "-enable-logging", "-port", "80"]
