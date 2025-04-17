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

    (![image](https://github.com/user-attachments/assets/3219ec88-dcc3-4de8-b3f0-00aa4f4e3a82))

✅ Topics

    (![image](https://github.com/user-attachments/assets/b478547f-ff81-42af-a9c9-0210d0a6fb6b))

✅ Consumer Groups

    (![image](https://github.com/user-attachments/assets/62fd4d63-580d-4f47-925a-62ea7441cbec))

🚀 Deployment Info

    Deployment method: local docker-compose

    Access: protected with basic authentication

    Proxy routing: routed through HTTP proxy

    Stage and Prod versions share the same infrastructure template

    🔒 No private keys, URLs, or IP addresses are stored in this repository.

📂 Wiki Placement Suggestion

    Monitoring > Redpanda Console

    Monitoring > Architecture Overview (TBD)