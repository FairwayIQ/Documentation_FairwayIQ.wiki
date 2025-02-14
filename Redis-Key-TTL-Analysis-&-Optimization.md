# Redis Key TTL Analysis & Optimization

## Issue: Persistent Memory Growth & Lack of Expirations

### Findings:
1. **Long TTL Values**: Most Redis keys have extremely high TTL values (~31389193 seconds), leading to persistent memory usage without natural expiration.
2. **High Key Count**: `db0:keys=161881,expires=161880,avg_ttl=31252079704`
3. **Cache Eviction Policies Already Configured**: 
   - `allkeys-lru` is enabled.
   - `lazyfree-lazy-eviction` is active.

### Key Samples Checked:
- `spring:session:sessions:97950fb6-0534-42a9-8a1b-d15d64cebc77`
- `spring:session:sessions:expires:bc0deea4-58ea-4202-b90f-6af87e45dc1c`
- `spring:session:sessions:expires:00d48c33-7075-4f80-bd2e-7e9dfa4681f3`

## Temporary Solution Implemented
Since the backend does not currently set TTLs for session keys, a **manual approach** has been taken:

### Manual Redis Command to Set TTL:
```shell
EVAL "for _,k in ipairs(redis.call('keys', 'spring:session:sessions:*')) do redis.call('expire', k, 86400) end" 0
```
- This sets TTL to **24 hours (86400s)** for all session keys.
- It was manually executed, and results will be monitored over the next day.

### Next Steps:
✅ **Monitor Key Expiry**:
   - Check `INFO keyspace` tomorrow to confirm key expiration.
   - If successful, TTL should decrease, and expired keys should be removed.

✅ **Automate via AWS Lambda (if needed)**:
   - If backend cannot be updated, create an AWS Lambda function to periodically run the TTL script.
   - Schedule it to execute once per day.

✅ **Backend Fix (Preferred Solution)**:
   - Dev team should implement TTL handling at session creation.
   - Ensure Redis session stores enforce automatic expiration.

## Expected Outcome
- **Memory usage reduction** as old session keys expire.
- **Smoother Redis performance** with automated key cleanup.
- **Avoidance of persistent cache growth** leading to forced evictions.

This documentation will be updated after further analysis and implementation of a final solution.

