To manage Ingress resources in OpenShift using the `oc` command line, we  can create and apply an Ingress resource using `oc create -f` or `oc apply -f` with a YAML definition. Unlike Routes, which can be easily created using `oc expose svc/service-name`, Ingress resources need to be explicitly defined in a YAML file and then applied to the cluster.

Here is a step-by-step guide to create an Ingress resource using the `oc` command line:

### 1. Create an Ingress YAML file

First, create a YAML file for the Ingress resource. For example, create a file named `my-ingress.yaml` with the following content:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
spec:
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-service
            port:
              number: 8080
  tls:
  - hosts:
    - myapp.example.com
    secretName: my-tls-secret  # Assuming you have a TLS secret created
```

### 2. Apply the Ingress YAML file

Use the `oc apply` command to apply the Ingress YAML file to your OpenShift cluster:

```sh
oc apply -f my-ingress.yaml
```

### 3. Verify the Ingress

After applying the Ingress resource, you can verify its status using the following command:

```sh
oc get ingress my-ingress
```

This will show the details of the Ingress resource you just created, including its status and the associated endpoints.

### Example Steps

Here is a full example workflow:

1. **Create the Ingress YAML file:**
   Save the following content to a file named `my-ingress.yaml`.

   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: my-ingress
   spec:
     rules:
     - host: myapp.example.com
       http:
         paths:
         - path: /
           pathType: Prefix
           backend:
             service:
               name: my-service
               port:
                 number: 8080
     tls:
     - hosts:
       - myapp.example.com
       secretName: my-tls-secret
   ```

2. **Apply the Ingress resource:**

   ```sh
   oc apply -f my-ingress.yaml
   ```

3. **Verify the Ingress resource:**

   ```sh
   oc get ingress my-ingress
   ```

By following these steps, you can create and manage Ingress resources in OpenShift using the `oc` command line tool.