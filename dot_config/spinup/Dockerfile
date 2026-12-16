# Sandbox image for `spinup` (see ~/.local/bin/spinup).
# Rebuild after editing: spinup rebuild
FROM node:22-bookworm

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      git curl ca-certificates build-essential python3 python3-pip python3-venv \
      ripgrep jq less vim \
 && rm -rf /var/lib/apt/lists/*

# Claude Code
RUN npm install -g @anthropic-ai/claude-code

# OpenCode v2: the same prebuilt binary the Homebrew tap ships, checksum-verified.
# `spinup` passes the newest version + checksums from the tap on every build; the defaults below
# only matter if you build by hand. Installed by hand like this, `opencode upgrade` can't detect
# the install method; to get a newer OpenCode, start a new `spinup` session (it rebuilds the image
# when a newer release is out).
ARG TARGETARCH
ARG OPENCODE_VERSION=2.5.1
ARG OPENCODE_SHA256_ARM64=6afc1b953127381518082622e338aec53d4f11f4840d99c3123e3b8845f23372
ARG OPENCODE_SHA256_X64=44fb9fb3de611c98ea42a1f5b5fc016952044f69afafd392b86f867b64291def
RUN set -eu; \
    case "$TARGETARCH" in \
      arm64) asset=linux-arm64;         expected_sha="$OPENCODE_SHA256_ARM64" ;; \
      amd64) asset=linux-x64-baseline;  expected_sha="$OPENCODE_SHA256_X64" ;; \
      *) echo "unsupported arch $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    curl -fsSL -o /tmp/opencode.tar.gz "https://opencode.ai/files/bin/$OPENCODE_VERSION/opencode-$asset.tar.gz"; \
    echo "$expected_sha  /tmp/opencode.tar.gz" | sha256sum -c -; \
    mkdir -p /opt/opencode/bin; \
    tar -xzf /tmp/opencode.tar.gz -C /opt/opencode/bin opencode; \
    chown -R node:node /opt/opencode; \
    ln -s /opt/opencode/bin/opencode /usr/local/bin/opencode; \
    rm /tmp/opencode.tar.gz
LABEL spinup.opencode_version=$OPENCODE_VERSION

# /workspace is where the Docker volume gets mounted; create it owned by the
# non-root `node` user (uid 1000) so a fresh volume inherits that ownership.
RUN mkdir -p /workspace && chown node:node /workspace

USER node
WORKDIR /workspace
CMD ["bash"]
