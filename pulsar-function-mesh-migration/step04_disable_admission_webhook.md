# Step 4: Disable Admission Webhook (Optional)

- If you do not want to use cert-manager, disable the admission webhook: helm upgrade <release-name> function-mesh/function-mesh-operator \
  --set admissionWebhook.enabled=false -n operators
