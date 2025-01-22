# Redis Upgrade: From 7.0.7 to 7.1.0

## Reason for Upgrade
- The current version (7.0.7) had performance limitations under high loads.
- Bug fixes and performance improvements were introduced in version 7.1.0.

## Changes Implemented
1. **Version Upgrade**:
   - Redis version was upgraded from **7.0.7** to **7.1.0**.
   - The upgrade process was executed without downtime by using [insert method here, e.g., snapshot backup and restore].
2. **Instance Type Update**:
   - The instance type was changed from **t3.medium** to **cache.m4.large**.
   - This provided additional memory and CPU resources to handle increased workload.

## Upgrade Steps
1. Took a snapshot of the existing Redis instance for backup purposes.
2. Stopped the existing Redis instance.
3. Updated the instance type to **cache.m4.large**.
4. Upgraded Redis version from **7.0.7** to **7.1.0**.
5. Restarted the service and verified the upgrade.

## Results
- Increased memory capacity and improved CPU performance.
- Latency reduced under high-load scenarios.
- Stability improved due to fixes in version 7.1.0.

## Lessons Learned
- The upgrade process was seamless using AWS tools.
- Monitoring post-upgrade is critical to ensure no unexpected issues arise.

---

### **3. Оновлення Sidebar**
1. У Sidebar додай посилання на нову сторінку "Оновлення":
   ```markdown
   ## Updates
   - [Redis Upgrade: From 7.0.7 to 7.1.0](Redis-Upgrade-7.0.7-to-7.1.0)
