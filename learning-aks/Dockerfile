# Use an official Ubuntu base image
FROM ubuntu:22.04

# Disable interactive prompts during installation
ENV DEBIAN_FRONTEND=noninteractive

# Install prerequisites and Azure CLI
RUN apt-get update && apt-get install -y \
    curl \
    ca-certificates \
    apt-transport-https \
    lsb-release \
    gnupg \
    && curl -sL https://aka.ms/InstallAzureCLIDeb | bash \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Default working directory
WORKDIR /workspace

# Default shell
CMD ["/bin/bash"]