# 👷 AI-Fi :: Auto Workers (The Limbic System)

## 🌌 Overview
The **Auto Workers** are the effectors of the AI-Fi system. They handle the heavy lifting of background tasks, market ingestion, and periodic system maintenance.

## 🧠 Role & Responsibility
- **Task Execution**: Processes jobs queued by the Strategy Engine.
- **Data Ingestion**: Monitors market feeds and normalizes them for the IQ core.
- **Maintenance**: Runs periodic cleanup and health-check scripts.

## 📂 File Manifest
- `snap/`: (System-level) Environment-specific packages for specialized task execution.

## 🚀 Restoration Deep Dive
1. **Provision**: General Purpose Vultr Instance.
2. **Setup**: `git clone` the scripts required for background task processing.
3. **Connectivity**: Ensure the workers have egress access to market APIs and ingress access from the Command Center.
