# Step 5: Debug Functions Worker Pods

If the functions worker pods fail to start:

1. Check pod logs: kubectl logs <functions-worker-pod> -n <namespace>

2. Describe the pod for detailed events: kubectl describe pod <functions-worker-pod> -n <namespace>

3. Verify environment variables in the container (if the pod starts temporarily): kubectl exec -it <functions-worker-pod> -- env | grep PULSAR_PREFIX
