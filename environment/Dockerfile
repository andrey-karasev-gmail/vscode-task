FROM node:24
WORKDIR /app

# node-gyp toolchain for building the @vscode/sqlite3 native addon.
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 make g++ pkg-config ca-certificates && rm -rf /var/lib/apt/lists/*

COPY repo/ .

# Install JS dependencies at build time (network is available here; the verifier
# runs airgapped). We skip vscode's heavy per-extension postinstall — the node
# unit test runner only needs the root toolchain plus the build tooling — then
# add back the pieces the tests actually use:
#   - build/ dependencies, including esbuild (its install script fetches the
#     platform binary), which the `transpile` step uses to produce out/,
#   - @vscode/sqlite3, which the repo's .npmrc builds against Electron; the node
#     test runner loads it under Node, so rebuild it against the Node ABI.
RUN npm ci --ignore-scripts
RUN cd build && npm ci
RUN npm_config_runtime=node \
    npm_config_target="$(node -p 'process.versions.node')" \
    npm_config_disturl=https://nodejs.org/download/release \
    npm_config_build_from_source=true \
    npm rebuild @vscode/sqlite3

CMD ["sh", "-c", "npm test"]
RUN mkdir -p /installed-agent
RUN command -v patch >/dev/null 2>&1 || ( (apt-get update && apt-get install -y --no-install-recommends patch && rm -rf /var/lib/apt/lists/*) 2>/dev/null || apk add --no-cache patch 2>/dev/null || yum install -y patch 2>/dev/null || true )
RUN command -v git >/dev/null 2>&1 || ( (apt-get update && apt-get install -y --no-install-recommends git && rm -rf /var/lib/apt/lists/*) 2>/dev/null || apk add --no-cache git 2>/dev/null || dnf install -y git 2>/dev/null || yum install -y git 2>/dev/null || true )
RUN (command -v tmux >/dev/null 2>&1 && command -v asciinema >/dev/null 2>&1) || ( (apt-get update && apt-get install -y --no-install-recommends tmux asciinema && rm -rf /var/lib/apt/lists/*) 2>/dev/null || apk add --no-cache tmux asciinema 2>/dev/null || dnf install -y tmux asciinema 2>/dev/null || yum install -y tmux asciinema 2>/dev/null || true )
