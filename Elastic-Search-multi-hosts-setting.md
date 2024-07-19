To install and set up a multi-node Elasticsearch cluster, follow these general steps:

### Prerequisites:
1. **Java**: Ensure Java is installed on all nodes. Elasticsearch requires Java 8 or later.
   ```bash
   java -version
   ```
2. **System Requirements**: Ensure each node meets the minimum system requirements for Elasticsearch.

### Installation:
1. **Download and Install Elasticsearch**:
   - Download the latest version of Elasticsearch from the [official website](https://www.elastic.co/downloads/elasticsearch).
   - Install it on each node using the appropriate package manager or by extracting the tar.gz file.
     ```bash
     # For Debian-based systems
     sudo apt-get update
     sudo apt-get install elasticsearch

     # For RHEL-based systems
     sudo yum install elasticsearch
     ```

2. **Configure Elasticsearch**:
   - Edit the `elasticsearch.yml` configuration file on each node, typically located at `/etc/elasticsearch/elasticsearch.yml`.
   - Set unique node names and the same cluster name for all nodes:
     ```yaml
     cluster.name: my_cluster
     node.name: node_1 # Change this for each node
     ```
   - Configure the network settings:
     ```yaml
     network.host: 0.0.0.0 # or specific IP address
     http.port: 9200
     ```
   - Configure discovery settings for the multi-node cluster:
     ```yaml
     discovery.seed_hosts: ["node1_ip", "node2_ip", "node3_ip"]
     cluster.initial_master_nodes: ["node1", "node2", "node3"] # Mention the master-eligible nodes
     ```
   - Ensure each node's `path.data` and `path.logs` directories are set appropriately:
     ```yaml
     path.data: /var/lib/elasticsearch
     path.logs: /var/log/elasticsearch
     ```

3. **Start Elasticsearch**:
   - Start the Elasticsearch service on each node:
     ```bash
     sudo systemctl start elasticsearch
     ```
   - Enable it to start on boot:
     ```bash
     sudo systemctl enable elasticsearch
     ```

4. **Verify the Cluster**:
   - Verify that each node has joined the cluster by checking the cluster health and node information:
     ```bash
     curl -X GET "http://node1_ip:9200/_cluster/health?pretty"
     curl -X GET "http://node1_ip:9200/_cat/nodes?v"
     ```

### Post-Installation:
1. **Set Up Index Replicas**:
   - Configure index settings to ensure data is replicated across nodes for high availability:
     ```json
     {
       "settings": {
         "index": {
           "number_of_replicas": 2
         }
       }
     }
     ```

2. **Monitor the Cluster**:
   - Use Kibana or any other monitoring tools to keep track of the cluster's health and performance.
   - Regularly check logs and Elasticsearch APIs for any issues.

3. **Secure the Cluster**:
   - Implement security features such as TLS encryption, user authentication, and role-based access control (RBAC).

### Example Configuration (`elasticsearch.yml`):
```yaml
cluster.name: my_cluster
node.name: node_1
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch
network.host: 0.0.0.0
http.port: 9200
discovery.seed_hosts: ["node1_ip", "node2_ip", "node3_ip"]
cluster.initial_master_nodes: ["node1", "node2", "node3"]
```

By following these steps, you can set up a multi-node Elasticsearch cluster that is scalable and resilient.