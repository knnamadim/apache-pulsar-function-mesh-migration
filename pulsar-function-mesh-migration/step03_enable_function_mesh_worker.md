# Step 3: Enable Function Mesh Worker

- Enable the Function Mesh worker service in the Pulsar Helm chart (`values.yaml`):
functionMeshWorker:
  enabled: true

- Then apply the chart: helm upgrade <release-name> streamnative/sn-platform -f values.yaml
