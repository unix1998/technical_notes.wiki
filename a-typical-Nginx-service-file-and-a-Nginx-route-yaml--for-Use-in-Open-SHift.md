###### service YAML ###################
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx  # Matches pods with label "app: nginx"
  ports:
  - protocol: TCP
    port: 80  # Service listens on port 80
    targetPort: 80  # Forwards traffic to pods' port 80 (default for Nginx)
  type: ClusterIP  # Internal cluster access by default
########### end of Service Yaml ##############

############  route YAML file##############################
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: nginx-route
spec:
  wildcardPolicy: None  # No subdomain support
  host: my-nginx-app.example.com  # External hostname
  port: 80  # Route listens on port 80 (optional)
  to:
    kind: Service
    name: nginx-service  # Points to your internal service
############## end of Route yaml#### 