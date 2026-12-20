# Upstream images plus current OS packages; both tags trail Alpine/Debian security
# updates. docker-compose.headscale.yml builds each stage with pull: true, so
# a rebuilt upstream tag brings the latest packages.

# The bundled npm and corepack are never used by 9router's server and carry their
# own outdated dependencies.
FROM decolua/9router:0.6.3 AS ninerouter
RUN apk upgrade --no-cache \
 && rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
           /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack

FROM ghcr.io/astral-sh/uv:0.14.0@sha256:63f073253f2826c7776cfd6072c08003422c4ada0ed87c7edc734ad2358f2c7f AS uv

# urllib3 (needed by botocore) and uv get their security releases; pip only
# serves headroom's self-update, which never runs in this container.
FROM ghcr.io/headroomlabs-ai/headroom@sha256:2e38696ef90c5e644f0536c1beb432f9e803080bbb22be38784223a46b9b55cc AS headroom
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get -y upgrade \
 && rm -rf /var/lib/apt/lists/*
RUN --mount=from=uv,source=/uv,target=/bin/uv \
    uv pip install --system --no-cache uv==0.14.0 urllib3==2.8.0 \
 && uv pip uninstall --system pip
