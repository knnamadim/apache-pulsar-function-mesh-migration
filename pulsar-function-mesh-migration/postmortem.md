# Postmortem: Pulsar Functions Worker Crash and Migration to Function Mesh

## Summary

The Pulsar Functions Worker pods were failing to start due to missing authentication configuration. The environment variables for Vault OIDC authentication were not being applied because the `apply-config-from-env.py` script was missing from the startup sequence.

## Root Cause

1. **Missing `apply-config-from-env.py`**:
   - Unlike the broker pods, the functions worker pods did not execute `apply-config-from-env.py`, so `PULSAR_PREFIX_*` environment variables (including Vault OIDC config) were never applied.

2. **Vault Authentication**:
   - Functions Worker requires proper environment variable configuration to access Vault OIDC tokens. Without the `apply-config-from-env.py` script, the worker could not read the OIDC public key path, resulting in:
     ```
     java.io.IOException: No OIDC public key path provided for vault authentication
     ```

3. **CrashLoopBackOff**:
   - The pods repeatedly failed to start, preventing inspection via `kubectl exec`.

## Resolution

1. **Use Function Mesh Operator**:
   - Deploy Function Mesh operator and enable Function Mesh Worker service, which provisions function jobs in separate stateful sets.

2. **Optional Certificate Management**:
   - Either install cert-manager for admission control webhook or disable the webhook (`admissionWebhook.enabled=false`) to avoid the dependency.

3. **Debug and Verify**:
   - Verify worker pods start correctly.
   - Use the HTTP API to manage functions instead of the legacy functions worker.

## Lessons Learned

- Functions Worker configuration differs from broker pods; always check startup scripts (`apply-config-from-env.py`) for environment variable application.
- Function Mesh provides a more Kubernetes-native, scalable, and manageable solution for running Pulsar functions.
- Optional dependencies (like cert-manager) can be bypassed with proper configuration (`admissionWebhook.enabled=false`).

## Next Steps

- Complete migration of existing Pulsar Functions to Function Mesh.
- Monitor worker pods to ensure stable startup and authentication.
- Document environment variable requirements for future deployments.

