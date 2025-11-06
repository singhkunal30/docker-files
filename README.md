# Docker Images

# 1. AKS CLI Docker Image (Alpine-Based)

This Docker image provides a **lightweight, portable CLI environment** for managing **Azure Kubernetes Service (AKS)** clusters using:

- **Azure CLI (`az`)**
- **kubectl**
- **kubelogin**

It’s built on **Alpine Linux** and optimized using a **multi-stage build** to remove unnecessary build dependencies — reducing the image size from ~3 GB to ~900 MB.

---

## ⚙️ What’s Included

| Tool | Purpose |
|------|----------|
| **Azure CLI (`az`)** | Manage Azure resources (AKS, storage, VMs, etc.) |
| **kubectl** | Interact with Kubernetes clusters |
| **kubelogin** | Handle Azure AD authentication for AKS |
| **jq / curl / bash** | Common utilities for scripting and debugging |

---

## 🧱 Build Overview

This Dockerfile uses a **two-stage build**:

1. **Builder Stage**
    - Installs compilers and headers (Rust, GCC, Python-dev)
    - Builds Azure CLI inside a **Python virtual environment** (`/opt/azenv`)
    - Cleans up caches and build artifacts

2. **Final Runtime Stage**
    - Starts from a clean Alpine base
    - Installs only minimal runtime dependencies
    - Copies the pre-built venv from the builder stage
    - Adds `kubectl` and `kubelogin`

This keeps the final image small, fast, and production-ready.

---

## 🚀 How to Build

Clone the repo and build the image:

```bash
docker build -t aks-cli-alpine .