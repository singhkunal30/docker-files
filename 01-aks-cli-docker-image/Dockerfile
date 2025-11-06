# ========== Stage 1: Builder ========== #
FROM alpine:3.20 AS builder

# Install full toolchain for building Python packages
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

# Create virtual environment
RUN python3 -m venv /opt/azenv
ENV PATH="/opt/azenv/bin:$PATH"

# Upgrade pip and install Azure CLI inside the venv
ENV PIP_NO_CACHE_DIR=1
RUN pip install --upgrade pip && pip install azure-cli

# Optional: prune caches and pycache for smaller venv
RUN find /opt/azenv -name '__pycache__' -type d -exec rm -rf {} + || true


# ========== Stage 2: Final Runtime ========== #
FROM alpine:3.20

# Install only minimal runtime dependencies
RUN apk add --no-cache \
    bash \
    curl \
    unzip \
    jq \
    ca-certificates \
    python3 \
    bind-tools \
    libffi-dev \
    openssl-dev

# Copy virtual environment from builder
COPY --from=builder /opt/azenv /opt/azenv
ENV PATH="/opt/azenv/bin:$PATH"

# Install kubectl via Azure CLI helper
RUN az aks install-cli

# Install kubelogin for AKS auth
RUN curl -L https://github.com/Azure/kubelogin/releases/latest/download/kubelogin-linux-amd64.zip -o kubelogin.zip \
    && unzip kubelogin.zip -d /usr/local/bin \
    && chmod +x /usr/local/bin/kubelogin \
    && rm kubelogin.zip

WORKDIR /workspace
CMD ["/bin/bash"]