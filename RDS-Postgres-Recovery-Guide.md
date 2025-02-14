# RDS Postgres Recovery Guide

## Scenario: Database Failure
In the event of an unexpected failure of the Amazon RDS PostgreSQL instance, restoring from an automated snapshot is necessary to minimize downtime and data loss.

### **Common Failure Causes**
- Accidental deletion of database records or schema.
- Instance corruption due to software bugs or failed updates.
- Unexpected service outages or AWS region disruptions.

## **Step-by-Step Recovery from Snapshot**

### **1. Identify the Latest Snapshot**
1. Log in to the **AWS Management Console**.
2. Navigate to **Amazon RDS** from the services menu.
3. Click on **Snapshots** in the left panel.
4. Filter snapshots by selecting **Automated Snapshots**.
5. Identify the latest snapshot by checking the timestamp.
6. Click on the selected snapshot and review its details to confirm it belongs to the target RDS instance.

### **2. Restore the Database from Snapshot**
1. Select the latest snapshot.
2. Click **Restore Snapshot**.
3. On the **Restore DB Instance** page:
   - Enter a new **DB Instance Identifier** (must be unique).
   - Choose an appropriate **Instance Class** for performance.
   - Configure **VPC, Subnet Group, and Security Groups** to match your infrastructure.
   - Ensure **Public Access** is disabled unless explicitly required.
   - Set **Backup Retention** policies based on operational needs.
4. Click **Restore DB Instance** and monitor progress in the **Databases** section.

### **3. Validate the Restored Database**
1. Wait for the instance status to change to **Available**.
2. Retrieve the new **Endpoint** from the RDS console.
3. Update your application configuration with the new database connection details.
4. Use `psql` or any PostgreSQL client to verify the integrity of the restored data:
   ```bash
   psql -h <new-endpoint> -U <username> -d <database-name>
   ```
5. Run queries to check if recent transactions are intact.

### **4. Post-Restoration Steps**
1. **Security & Access Control**
   - Ensure correct IAM policies and security groups are applied.
   - Adjust database parameter groups and option groups if required.
2. **Reconfigure Replicas & Backups**
   - If the previous instance had read replicas, recreate them.
   - Verify that automated backups are still in place.
3. **Application Testing**
   - Perform sanity tests on the application to confirm database functionality.
   - Monitor logs and performance metrics in **Amazon CloudWatch**.
4. **Decommission Old Instance (If Required)**
   - If the failed instance is no longer needed, **delete** it after confirming successful recovery.

## **Lessons Learned & Best Practices**
- Always have an **incident response plan** for database failures.
- Regularly **test backups** and restoration processes.
- Ensure **automated snapshots** are enabled and retention policies align with business needs.

---
