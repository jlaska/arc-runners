FROM ghcr.io/jdx/mise:2026.12.20-debian AS mise

FROM ghcr.io/actions/actions-runner:2.339.1

USER root

RUN apt-get update \
    && apt-get install -y --no-install-recommends python3-pip libatomic1 \
    && rm -rf /var/lib/apt/lists/* \
    && rm -f /usr/lib/python*/EXTERNALLY-MANAGED

ENV PATH="/home/runner/.local/bin:$PATH"

USER runner

RUN mkdir -p /home/runner/.local/share/mise/bin

COPY --from=mise --chown=runner:runner /usr/local/bin/mise /home/runner/.local/share/mise/bin/mise

RUN --mount=type=bind,source=mise.toml,target=/tmp/mise.toml \
    export MISE_GLOBAL_CONFIG_FILE=/tmp/mise.toml \
    && cd /home/runner/.local/share/mise/bin \
    && ./mise --version | cut -d' ' -f1 > mise-version \
    && ./mise install --yes \
    && ./mise exec -- bash -euc 'python --version; uv --version; node --version; kustomize version; helm version --short; crane version; pre-commit --version; kube-linter version; kubeconform -v' \
    && rm -rf /home/runner/.cache/mise
