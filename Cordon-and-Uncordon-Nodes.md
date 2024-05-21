Cordon and Uncordon Nodes
 "cordon" and "uncordon" are Kubernetes commands used to manage node availability:

Cordon: Mark a node as unschedulable, preventing new pods from being scheduled on it.

sh
Copy code
kubectl cordon <node-name>
Uncordon: Mark a node as schedulable, allowing pods to be scheduled on it.

sh
Copy code
kubectl uncordon <node-name>
These commands are useful for node maintenance but are unrelated to Helm operations