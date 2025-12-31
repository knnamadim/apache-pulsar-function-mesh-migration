# Pulsar Functions Migration to Function Mesh

This project documents the migration of Pulsar Functions from the legacy Functions Worker to Function Mesh using Kubernetes and Helm. 

It includes step-by-step instructions, troubleshooting, and a postmortem analysis of issues encountered during migration.

## Steps

1. Install cert-manager (optional)
2. Install Function Mesh operator
3. Enable Function Mesh Worker service
4. Disable admission webhook (optional, if cert-manager is not used)
5. Debug and verify the Functions Worker pods
6. Postmortem & Root Cause Analysis
