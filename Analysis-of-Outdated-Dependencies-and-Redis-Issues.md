Issues

Outdated Dependencies – The container contains outdated versions of libraries that may impact service performance and security.

Redis KEYS Queries – The use of the KEYS command has been detected in Redis slow logs, which can cause system load and performance issues.

Possible Memory Leaks – The use of libraries that are not optimized for asynchronous Redis operations may cause memory leaks.

Security Issues – Critical vulnerabilities (CVEs) have been identified in dependency versions.

Completed Analysis

Reviewed build.gradle, found the dependency redis.clients:jedis:3.1.0, which does not support asynchronous Redis operations and may affect performance.

Searched for KEYS in the repository – no results. It is suspected that the command might be executed via third-party libraries or an external service.

Conducted a container security audit, identifying 25 critical vulnerabilities, particularly in curl.

Verified the usage of javamelody-core, but the version is not explicitly mentioned in build.gradle, suggesting it may be outdated.

Action Plan

Updating Dependencies

Upgrade redis.clients:jedis to the latest stable version.

Check if jedis can be replaced with Lettuce for better asynchronous support.

Upgrade net.bull.javamelody:javamelody-core to the latest stable version.

Update curl within the container.

Investigating KEYS Usage

Enable detailed query logging in Redis to identify the source of KEYS queries.

Examine other services in the infrastructure that may have Redis connections.

Review third-party libraries that might be executing KEYS queries.

Redis Optimization

Set appropriate TTL values for keys to prevent accumulation of old data.

Check the maxmemory-policy parameter and adjust if necessary.

Performance Verification After Changes

Monitor CloudWatch metrics for Redis after updating dependencies and configuration changes.

Perform load testing to assess service stability.

Expected Outcomes

Reduced or eliminated usage of KEYS queries in Redis.

Improved performance and reduced memory usage.

Resolution of critical security vulnerabilities.

Optimization of the service’s interaction with Redis.

Next Steps

✅ Update libraries and verify compatibility.✅ Reanalyze Redis logs after the changes.✅ Conduct performance testing and optimize Redis configuration.✅ Perform a post-update security audit.

This documentation will be updated based on the findings from further analysis and implemented changes.

