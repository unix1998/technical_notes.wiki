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
