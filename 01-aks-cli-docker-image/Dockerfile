# ========== Stage 1: Builder (Azure CLI only) ========== #
FROM alpine:3.20 AS builder

# Install full toolchain for building Python packages (for azure-cli)
RUN apk add --no-cache \
    bash \
    curl \
    unzip \
    jq \
    ca-certificates \
    python3 \
    py3-pip \
    build-base \
    python3-dev \
    musl-dev \
    linux-headers \
    libffi-dev \
    openssl-dev \
    rust \
    cargo

# Create and activate virtual environment
RUN python3 -m venv /opt/azenv
ENV PATH="/opt/azenv/bin:$PATH"

# Install Azure CLI
ENV PIP_NO_CACHE_DIR=1
RUN pip install --upgrade pip && pip install azure-cli

# Clean up Python caches
RUN find /opt/azenv -name '__pycache__' -type d -exec rm -rf {} + || true


# ========== Stage 2: Final Runtime ========== #
FROM alpine:3.20

# Install minimal runtime dependencies only
RUN apk add --no-cache \
    bash \
    curl \
    unzip \
    jq \
    ca-certificates \
    python3 \
    bind-tools \
    libffi-dev \
    openssl-dev \
    tar \
    gzip

# Copy only the Azure CLI environment from builder
COPY --from=builder /opt/azenv /opt/azenv
ENV PATH="/opt/azenv/bin:$PATH"

# Install kubectl using Azure CLI helper
RUN az aks install-cli

# Install kubelogin (for AKS authentication)
RUN curl -fsSL https://github.com/Azure/kubelogin/releases/latest/download/kubelogin-linux-amd64.zip -o kubelogin.zip \
    && unzip kubelogin.zip -d /usr/local/bin \
    && chmod +x /usr/local/bin/kubelogin \
    && rm kubelogin.zip

# Install Helm (lightweight, no dependencies)
RUN curl -fsSL https://get.helm.sh/helm-v3.16.2-linux-amd64.tar.gz -o helm.tar.gz \
    && tar -xzf helm.tar.gz --strip-components=1 linux-amd64/helm \
    && mv helm /usr/local/bin/helm \
    && chmod +x /usr/local/bin/helm \
    && rm helm.tar.gz

WORKDIR /workspace
CMD ["/bin/bash"]
