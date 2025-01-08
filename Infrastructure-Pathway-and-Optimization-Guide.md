

## Overview of the Infrastructure
- **Description**: Brief overview of the infrastructure and its core components.
- **Current Structure**: Visual representation and description of current integrations (e.g., diagrams).

## Request Path
- **Step-by-Step Path**: 
  - Detailed explanation of the request flow from the tablet to Redis and beyond.
  - Logs, metrics, and specifications for each step.

## CloudWatch Log Groups Overview
Below is the initial list of services identified in the infrastructure. Each service will be detailed with its role and purpose in the system as we progress:

- `ecs/fairwayiq-stage-calamp-kinesis-to-kafka`: Transfers data from Calamp to Kafka.
- `ecs/fairwayiq-stage-kinesis-to-kafka`: Handles data movement from Kinesis to Kafka.
- `ecs/fairwayiq-stage-time-travel-snapshot-processor`: Processes time travel snapshots.
- `ecs/fiq-calamp-kinesis-to-kafka`: Another Calamp to Kafka processor.
- `ecs/fiq-dwell-processor`: Processes dwell-related events.
- `ecs/fiq-kafka-connect-server`: Manages Kafka Connect server.
- `ecs/fiq-kinesis-to-kafka`: Transfers data from Kinesis to Kafka.
- `ecs/fiq-live-updates-processor`: Handles live updates.
- `ecs/fiq-pace-processor`: Processes pace-related data.
- `ecs/fiq-restricted-area-tracking-processor`: Tracks restricted area data.
- `ecs/fiq-sms-processor`: Processes SMS-related events.
- `ecs/fiq-sync-config-processor`: Manages sync configurations.
- `ecs/fiq-tag-message-processor`: Processes tag messages.
- `ecs/fiq-tile38`: Manages Tile38 geospatial data.
- `ecs/fiq-tile38-processor`: Processes Tile38 geospatial events.
- `gateway-status-api`: API Gateway for incoming requests.
- `kafka-api`: Manages Kafka API operations.
- `kafka-tasks`: Manages Kafka-related tasks.
- `sns/us-west-2/444474011957/app/APNS/FairwayIQ_iPhone_Production`: Push notifications for iPhone production.
- `sns/us-west-2/444474011957/app/APNS/FairwayIQ_iPhone_Production/Failure`: Handles failures in iPhone production push notifications.
- `socketio-kafka`: Manages communication between Socket.IO and Kafka.
- `ecs/fargate/pgatour-prod-event_listener`: Handles event listening for PGA tour.
- `ecs/fargate/pgatour-prod-heartbeat`: Manages heartbeat signals.
- `ecs/fargate/pgatour-prod-maintenance_ui`: Provides UI for maintenance operations.
- `ecs/fargate/pgatour-prod-msg_proc_bunyan`: Processes messages using Bunyan logger.
- `ecs/fargate/pgatour-prod-msg_proc_stdout`: Processes and logs messages to stdout.
- `ecs/fargate/pgatour-prod-ping`: Handles ping-related requests.
- `ecs/fargate/pgatour-prod-rules`: Manages PGA tour rules.
- `ecs/fargate/pgatour-prod-socketio`: Handles Socket.IO for PGA tour.
- `ecs/fargate/pgatour-prod-tasks`: Manages tasks for PGA tour.
- `ecs/kafka-burrow`: Kafka monitoring tool (Burrow).
- `ecs/kafka-burrow-dashboard`: Dashboard for Kafka Burrow.
- `ecs/kafka-kinesis-to-kafka`: Transfers data from Kinesis to Kafka.
- `ecs/kafka-manager`: Manages Kafka clusters.
- `ecs/ms-tile38-processor`: Processes Tile38 data streams.
- `ecs/tile38`: Manages geospatial data with Tile38.
- `AWSLogs`: General AWS logging service.
- `FiqTaskDefinitionsStack-ATestContainerLogGroup`: Test container log group.
- `RDSOSMetrics`: Monitors RDS metrics.
- `canbus-event-processor`: Processes CAN bus events.
- `/aws/lambda/message-proxy-prod-comcast`: Proxy for Comcast message processing.
- `/aws/lambda/pgatour-prod-lambda-comcast_uplink`: Handles Comcast uplink for PGA tour.
- `/aws/lambda/pgatour-prod-lambda-event_logger`: Logs PGA tour events.
- `/aws/lambda/sendDeployNotification`: Sends deployment notifications.
- `/aws/lambda/stage-full-send-api-lambda8B5974B5`: Handles full API stage sends.
- `/aws/lambda/testDynamoDbStream`: Test for DynamoDB streams.
- `/aws/rds/instance/fiq-kafka/postgresql`: PostgreSQL instance for Kafka.
- `/aws/rds/instance/fiqupgtest-green-dwsywn/postgresql`: PostgreSQL test instance.
- `/aws/rds/instance/fiqupgtest-green-gjj67d/postgresql`: Another test PostgreSQL instance.
- `/aws/rds/instance/fiqupgtest-green-gjj67d/upgrade`: Upgrade logs for PostgreSQL.
- `/aws/rds/instance/fiqupgtest-green-rtmmsz/postgresql`: PostgreSQL test instance (rtmmsz).
- `/aws/rds/instance/fiqupgtest-green-rtmmsz/upgrade`: Upgrade logs for rtmmsz PostgreSQL.
- `/aws/rds/instance/fiqupgtest-old1/postgresql`: Old PostgreSQL test instance.
- `/aws/rds/instance/fiqupgtest/postgresql`: General test PostgreSQL instance.
- `/aws/rds/proxy/fiq-kafka-proxy`: RDS proxy for Kafka.
- `/aws/sagemaker/Endpoints/Mowing-patterns`: Manages mowing patterns.
- `/aws/sagemaker/TrainingJobs`: Manages SageMaker training jobs.
- `/ecs/calamp-tag-msg`: Processes Calamp tag messages.
- `/ecs/fargate/pgatour-prod-admin_ui`: Admin UI for PGA tour.
- `/ecs/fargate/pgatour-prod-api`: API for PGA tour.
- `/ecs/fargate/pgatour-prod-customer_ui`: Customer UI for PGA tour.
- `/aws/codebuild/kafka-manager`: Builds and manages Kafka clusters.
- `/aws/codebuild/tag-msgs-processor-quarkus`: Builds Quarkus-based tag message processor.
- `/aws/ecs/containerinsights/kafka/performance`: Monitors Kafka performance metrics.
- `/aws/fairwayiq-stage-msk-v6`: FairwayIQ Managed Streaming for Kafka version 6.
- `/aws/lambda/beacon-monitor-event-processor-prod`: Processes beacon monitor events in production.

This list will be expanded and enriched as more services are identified and their roles clarified.

## Audit of Services and Functions
Below is an audit log of specific services and functions analyzed for their status and relevance:

### `/aws/lambda/fiq-prod-lambda-event_logger`
- **Current Status**: Function is not actively invoked, as there are no incoming events from its EventBridge trigger.
- **Trigger Details**: EventBridge rule `fiq-prod-evrule-ecs_events` is enabled but does not receive relevant `ECS Task State Change` events.
- **Recommendations**:
  1. Verify if the ECS cluster `arn:aws:ecs:us-west-2:...:cluster/prod` still generates task state change events.
  2. Confirm with the team whether this function is required or if it can be deprecated.
  3. If not needed, consider deleting it to maintain a clean and efficient infrastructure.

### `/aws/lambda/message-proxy-prod-comcast`
- **Current Status**: Function is actively invoked and processing requests.
- **Logs**:
  - Successfully processes events and publishes records to appropriate streams.
  - Example of processed events includes tag messages and heartbeat signals.
  - No significant errors observed in the provided logs.
- **API Gateway Integration**:
  - Linked to API Gateway endpoint `/comcast` for handling POST requests.
  - Handles data from client devices and validates it using included modules (e.g., `messageParser`, `validator`, `awsIot`).
- **Metrics**:
  - High invocation rate with stable performance.
  - Minimal errors and optimized execution duration.
- **Recommendations**:
  1. Verify if this function directly receives requests from tablets.
  2. Confirm if processed data is sent to Redis, as assumed.
  3. Continue monitoring logs and metrics for optimization opportunities.
  4. Collaborate with the development team to clarify the role of this function and its dependencies.
Below is an audit log of specific services and functions analyzed for their status and relevance:

### `/aws/lambda/fiq-prod-lambda-event_logger`
- **Current Status**: Function is not actively invoked, as there are no incoming events from its EventBridge trigger.
- **Trigger Details**: EventBridge rule `fiq-prod-evrule-ecs_events` is enabled but does not receive relevant `ECS Task State Change` events.
- **Recommendations**:
  1. Verify if the ECS cluster `arn:aws:ecs:us-west-2:...:cluster/prod` still generates task state change events.
  2. Confirm with the team whether this function is required or if it can be deprecated.
  3. If not needed, consider deleting it to maintain a clean and efficient infrastructure.

### `/aws/lambda/message-proxy-prod-comcast`
- **Current Status**: Function is actively invoked and processing requests.
- **Logs**:
  - Successfully processes events and publishes records to appropriate streams.
  - Example of processed events includes tag messages and heartbeat signals.
  - No significant errors observed in the provided logs.
- **Recommendations**:
  1. Continue monitoring for any anomalies or bottlenecks.
  2. Document detailed behavior and ensure sufficient error handling mechanisms are in place.
  3. Review memory and duration usage to optimize performance if necessary.
Below is an audit log of specific services and functions analyzed for their status and relevance:

### `/aws/lambda/fiq-prod-lambda-event_logger`
- **Current Status**: Function is not actively invoked, as there are no incoming events from its EventBridge trigger.
- **Trigger Details**: EventBridge rule `fiq-prod-evrule-ecs_events` is enabled but does not receive relevant `ECS Task State Change` events.
- **Recommendations**:
  1. Verify if the ECS cluster `arn:aws:ecs:us-west-2:...:cluster/prod` still generates task state change events.
  2. Confirm with the team whether this function is required or if it can be deprecated.
  3. If not needed, consider deleting it to maintain a clean and efficient infrastructure.

## Discovered Issues and Optimizations
- **Issues**:
  - Problems or bottlenecks identified during the investigation.
  - Detailed explanation and logs (if available).
- **Optimizations**:
  - Recommendations for improvements and optimizations.

## Logs and Monitoring
- **Analysis Tools**:
  - Description of tools and methods used for log analysis (e.g., CloudWatch Logs, Insights).
  - Storage and access details.

## Conclusions and Recommendations
- **Findings**:
  - Summary of key findings from the investigation.
- **Next Steps**:
  - Actionable recommendations for future improvements or follow-ups.

---

### Notes
- This document will be continuously updated based on findings.
- All sections should be expanded as new data becomes available.
