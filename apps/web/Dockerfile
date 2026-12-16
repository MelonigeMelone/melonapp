# syntax=docker/dockerfile:1
FROM rust:1-bookworm@sha256:e8e9a26557403bec5a37ba8b0c3f57ec0992f984ade7dee820071ab418a86b85 AS wasm
WORKDIR /src
COPY Cargo.toml Cargo.lock ./
COPY crates crates
COPY scripts scripts
ENV CARGO_INSTALL_ROOT=/tools PATH=/tools/bin:$PATH
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    --mount=type=cache,target=/src/target \
    --mount=type=cache,target=/tools \
    rustup target add wasm32-unknown-unknown && bash scripts/build-wasm.sh

FROM node:22-bookworm@sha256:e13726ca604184d7a91fcacab1fc09eefd642dc28e79ac34e85540dd93b78cfb AS web
WORKDIR /src
COPY package.json package-lock.json ./
COPY docs/package.json docs/
COPY packages/melon-wasm/package.json packages/melon-wasm/
COPY apps/web/package.json apps/web/
RUN --mount=type=cache,target=/root/.npm npm ci -w web --no-audit --no-fund
COPY apps/web apps/web
COPY --from=wasm /src/packages/melon-wasm/pkg packages/melon-wasm/pkg
RUN npm run build -w web

FROM caddy:2-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0
COPY --from=web /src/apps/web/dist /srv
