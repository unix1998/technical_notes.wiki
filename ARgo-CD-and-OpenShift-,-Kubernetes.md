 Argo CD can be deployed on both OpenShift and Kubernetes, and it can be configured to automatically update or redeploy an application whenever there are changes in the source repository (such as a Java Spring Boot application). Here’s how this process typically works:

1. **Deployment of Argo CD:**
   - Argo CD can be installed on Kubernetes clusters including OpenShift. The deployment process involves creating namespaces, roles, service accounts, and deploying the Argo CD components (API server, controller, repo server, and UI server).

2. **Connecting Argo CD to GitHub:**
   - After Argo CD is deployed, it needs to be connected to your GitHub repository. This is done by creating an application in Argo CD and specifying the GitHub repository URL and the path within the repository where the Kubernetes manifests or Helm charts for your application are located.
   
3. **Configuration of Auto-Sync:**
   - To ensure that Argo CD automatically synchronizes the state of the cluster with the desired state defined in the GitHub repository, enable the auto-sync feature. This ensures that any changes pushed to the GitHub repository trigger an update or redeployment of the application.

4. **Workflow:**
   - **Code Changes:** When you make changes to your Java code or configuration files and push these changes to your GitHub repository, Argo CD detects these changes.
   - **Sync Operation:** Argo CD synchronizes the cluster with the desired state by pulling the latest code and applying the updated manifests or Helm charts. This can include updating Kubernetes Deployments, Services, ConfigMaps, Secrets, etc.
   - **Deployment:** The application in your cluster is updated or redeployed based on the changes in the repository.

### Step-by-Step Process:

1. **Install Argo CD on OpenShift/Kubernetes:**
   - Follow the [official installation guide](https://argo-cd.readthedocs.io/en/stable/getting_started/#1-install-argo-cd) to install Argo CD on your cluster.

2. **Create an Argo CD Application:**
   - Use the Argo CD UI or CLI to create an application. Specify the GitHub repository URL and the path where your Kubernetes manifests are stored.

    ```yaml
    apiVersion: argoproj.io/v1alpha1
    kind: Application
    metadata:
      name: my-java-app
      namespace: argocd
    spec:
      project: default
      source:
        repoURL: 'https://github.com/my-org/my-java-app-repo'
        targetRevision: HEAD
        path: 'k8s-manifests'
      destination:
        server: 'https://kubernetes.default.svc'
        namespace: my-app-namespace
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
    ```

3. **Enable Auto-Sync:**
   - Ensure that auto-sync is enabled in the `syncPolicy` section of the Argo CD Application manifest. This allows Argo CD to automatically synchronize whenever it detects changes in the repository.

4. **Push Changes to GitHub:**
   - Make changes to your Java code or configuration files, commit them, and push them to the specified branch in the GitHub repository.

5. **Argo CD Syncs and Redeploys:**
   - Argo CD will automatically detect the changes, pull the latest code, and apply the updated manifests to your Kubernetes cluster, resulting in an updated deployment of your application.

### Example of an Update Workflow:

- You update a configuration file in your Spring Boot application (e.g., `application.properties`).
- Commit and push the changes to your GitHub repository.
- Argo CD detects the commit and triggers a synchronization.
- Argo CD updates the relevant Kubernetes resources in the cluster.
- Your application is redeployed with the new configuration.

This setup ensures a continuous delivery pipeline where your application is always up-to-date with the latest changes in your GitHub repository.