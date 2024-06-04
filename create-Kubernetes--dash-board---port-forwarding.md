Yes, in addition to using `kubectl proxy`,  we  can also use port-forwarding to access the Kubernetes Dashboard. This method is often preferred for more direct and controlled access to the Dashboard. Here’s how to set it up:

### Port-Forwarding to Access Kubernetes Dashboard

1. **Deploy the Kubernetes Dashboard** (if not already deployed):
   ```bash
   kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
   ```

2. **Create a Service Account** (if not already created):
   ```bash
   kubectl create serviceaccount dashboard-admin-sa
   kubectl create clusterrolebinding dashboard-admin-sa --clusterrole=cluster-admin --serviceaccount=default:dashboard-admin-sa
   ```

3. **Obtain the Bearer Token** (if not already obtained):
   ```bash
   kubectl get secret $(kubectl get serviceaccount dashboard-admin-sa -o jsonpath="{.secrets[0].name}") -o go-template="{{.data.token | base64decode}}" > dashboard-token.txt
   cat dashboard-token.txt
   ```

4. **Port-Forward the Kubernetes Dashboard Service**:
   Find the name of the Kubernetes Dashboard pod:
   ```bash
   kubectl get pods -n kubernetes-dashboard
   ```

   Use the pod name from the previous command to set up port forwarding. Replace `kubernetes-dashboard-<pod-name>` with the actual pod name:
   ```bash
   kubectl port-forward -n kubernetes-dashboard service/kubernetes-dashboard 8443:443
   ```

   This command forwards your local port 8443 to the Dashboard service on port 443.

5. **Access the Dashboard**:
   Open your web browser and go to:
   ```
   https://localhost:8443/
   ```

6. **Login to the Dashboard**:
   Use the token you obtained in step 3 to log in.

### Steps Breakdown

1. **Deploy the Dashboard**:
   Ensure the Kubernetes Dashboard is deployed in your cluster.

2. **Service Account and Role Binding**:
   Create a service account with the necessary permissions.

3. **Get the Bearer Token**:
   Obtain the token for authentication.

4. **Port-Forwarding**:
   Forward a local port to the Dashboard service port. This allows you to access the Dashboard from your local machine via `https://localhost:8443`.

5. **Access the Dashboard**:
   Open the forwarded URL in your web browser.

6. **Login**:
   Use the token to authenticate and access the Dashboard.

### Important Notes

- **Security**: As with using `kubectl proxy`, ensure you handle the token securely and limit access to the Dashboard.
- **HTTPS**: The Dashboard uses HTTPS by default. When accessing it via `https://localhost:8443`, your browser may warn you about the self-signed certificate. You can usually proceed by accepting the risk.

By following these steps, you can set up port forwarding to access the Kubernetes Dashboard, providing a more straightforward and secure method for accessing the UI.