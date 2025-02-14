# Analysis of Redis Key Expiration and Cleanup

## Issues
1. **Keys without TTL** – Many Redis keys lack expiration times, causing uncontrolled memory growth.
2. **Manual Cleanup Required** – Developers have not implemented TTL management, requiring an external solution.
3. **Monitoring Impact** – Redis metrics indicate constant memory increase with no automatic cleanup.

## Completed Analysis
- Queried Redis using `redis-cli` to check TTL values for random session keys.
- Found keys with extremely high TTL values (e.g., 31,520,797 seconds).
- Checked total keys and expiration status using `INFO keyspace`:
  - **db0: 161,881 keys, 161,880 with expiration**
  - **db1: 16 keys, none with expiration**
- Confirmed `allkeys-lru` and `lazyfree-lazy-eviction` are enabled, but not resolving the issue.

## Implemented Temporary Solution
A Lambda function has been created to manually enforce TTL on session keys. The function runs daily and ensures that all session keys expire after **24 hours**.

### Lambda Function Code
```python
import redis
import os

def lambda_handler(event, context):
    # Redis connection details
    redis_host = os.getenv("REDIS_HOST")
    redis_port = int(os.getenv("REDIS_PORT", 6379))
    client = redis.StrictRedis(host=redis_host, port=redis_port, decode_responses=True)
    
    # Fetch all session keys
    keys = client.keys("spring:session:sessions:*")
    
    # Set TTL for each key to 24 hours (86400 seconds)
    for key in keys:
        client.expire(key, 86400)
        
    return {"message": "TTL applied to {} keys".format(len(keys))}
```

## Deployment Steps
1. **Set Up AWS Lambda**
   - Create a Lambda function with Python runtime.
   - Add environment variables:
     - `REDIS_HOST` → Redis endpoint.
     - `REDIS_PORT` → Redis port (default: 6379).
2. **Attach VPC and Security Groups**
   - Ensure Lambda has access to the Redis cluster.
3. **Schedule Execution**
   - Use AWS EventBridge (CloudWatch Events) to trigger the function once a day.

## Next Steps
1. **Verify Effectiveness**
   - Monitor Redis metrics (`INFO keyspace`) to check if keys are expiring as expected.
   - Ensure memory usage trends downward after 24 hours.
2. **Backend Fix Proposal**
   - Developers should implement TTL when storing session keys to eliminate manual intervention.
   - If backend changes are made, Lambda can be removed.

## Expected Outcomes
- **Short-term**: Redis memory usage stabilizes with daily cleanup.
- **Long-term**: Developers implement proper TTL management, making Lambda unnecessary.

---
This documentation will be updated based on further monitoring and analysis.

