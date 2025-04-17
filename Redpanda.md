Redpanda Monitoring Console
🔍 Overview

Redpanda Console is a modern web interface for monitoring a Kafka-compatible cluster (Redpanda).
It allows DevOps engineers and backend developers to monitor broker status, manage topics, view consumer groups, and perform basic diagnostics.
🎯 Key Features:

    🔄 Cluster Overview: broker health, replica status, total storage

    📑 Topics Management: create, view, and configure topics

    👥 Consumer Groups: view consumer activity and lag

    🔐 Security: basic ACL visibility

    📊 Metrics: data volume, consumption, and partition metrics

    🛠️ Schema Registry (optional): view and manage schemas

🧩 Interface
✅ Cluster Overview

![redpanda1](https://github.com/user-attachments/assets/e3c36a28-2c72-4814-b300-cb9f9588d247)

✅ Topics

    
![redpandatopic](https://github.com/user-attachments/assets/ac1deef6-3bff-4391-81ac-c5e09ba5d5b5)


✅ Consumer Groups

 
![redpandagroups](https://github.com/user-attachments/assets/d3d15508-815e-4d80-b97c-2055c7c22365)


🚀 Deployment Info

    Deployment method: local docker-compose

    Access: protected with basic authentication

    Proxy routing: routed through HTTP proxy

    Stage and Prod versions share the same infrastructure template

    🔒 No private keys, URLs, or IP addresses are stored in this repository.

📂 Wiki Placement Suggestion

    Monitoring > Redpanda Console

    Monitoring > Architecture Overview (TBD)