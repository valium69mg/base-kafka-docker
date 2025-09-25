# 🛠 Kafka Docker Setup

This project uses Docker Compose to run a single-node Kafka instance using Bitnami's Kafka image. Kafka stores its data in a local directory mounted from your host machine.

## 📁 Volume Mount: `server-1`

Kafka writes data to the following directory on your host:


To ensure Kafka can read and write to this folder, you **must grant proper permissions**.

### ✅ Set Permissions

Run one of the following commands:

**Option 1: Change ownership to Kafka's internal user (UID 1001)**

```bash
sudo chown -R 1001:1001 /home/carlostr/Documents/kafka/server-1
