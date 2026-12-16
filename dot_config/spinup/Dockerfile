# Sandbox image for `spinup` (see ~/.local/bin/spinup).
# Rebuild after editing: spinup rebuild
FROM node:22-bookworm

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      git curl ca-certificates build-essential python3 python3-pip python3-venv \
      ripgrep jq less vim \
 && rm -rf /var/lib/apt/lists/*

# Agents
RUN npm install -g opencode-ai @anthropic-ai/claude-code

# /workspace is where the Docker volume gets mounted; create it owned by the
# non-root `node` user (uid 1000) so a fresh volume inherits that ownership.
RUN mkdir -p /workspace && chown node:node /workspace

USER node
WORKDIR /workspace
CMD ["bash"]
