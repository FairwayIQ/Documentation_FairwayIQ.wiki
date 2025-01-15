#Error search

**Analitics logs socket.io service:**

![image](https://github.com/user-attachments/assets/d2e889bf-8808-4f8a-996b-f81b5c8f8206)

![image](https://github.com/user-attachments/assets/5c85d7e2-8226-4857-a36b-b99421af5394)


## Issue: Socket.IO and Redis Latency Investigation

## Problem Statement
High latency observed in the communication between Socket.IO and Redis. The goal is to identify the source of the delay and optimize the overall performance.

## Current Setup
The following steps have been implemented locally on a test environment:

### Environment Setup
- **OS**: Ubuntu Server (hosted on a local server).
- **Redis**: Installed and running in a Docker container.
- **Socket.IO**:
  - Socket.IO server set up.
  - Admin dashboard for Socket.IO added for monitoring and debugging.

code:
```js 

const express = require('express');
const http = require('http');
const { Server } = require('socket.io');
const { createClient } = require('redis');
const { createAdapter } = require('@socket.io/redis-adapter');
const { instrument } = require('@socket.io/admin-ui');

const app = express();
const server = http.createServer(app);
const io = new Server(server, {
  cors: {
    origin: ["http://localhost:3030", "http://192.168.1.159:3030"], // Admin UI allowed origins
    methods: ["GET", "POST"],
    credentials: true,
  },
});

const pubClient = createClient({ url: 'redis://localhost:6379' });
const subClient = pubClient.duplicate();
const REDIS_CHANNEL = 'channel_name';

(async () => {
  await pubClient.connect();
  await subClient.connect();
  console.log('Redis connected');

  await subClient.subscribe(REDIS_CHANNEL, (message) => {
    try {
      const parsedMessage = JSON.parse(message);
      console.log(`Received from Redis:`, parsedMessage);
      io.emit('message', parsedMessage); // Broadcast message
    } catch (error) {
      console.error('Error parsing message from Redis:', error.message);
    }
  });
})();

io.on('connection', (socket) => {
  console.log(`Client connected: ${socket.id}`);

  socket.on('message', (data) => {
    console.log(`Message received from ${socket.id}:`, data);
    const message = { text: data, timestamp: Date.now() };
    pubClient.publish(REDIS_CHANNEL, JSON.stringify(message)); // Publish message as JSON
    io.emit('message', message); // Broadcast the message
  });

  socket.on('disconnect', () => {
    console.log(`Client disconnected: ${socket.id}`);
  });
});

instrument(io, {
  auth: false, // Disable authentication
  mode: 'development', // Development mode for Admin UI
});

app.use(express.static(__dirname + '/public'));
app.get('/', (req, res) => {
  res.sendFile(__dirname + '/index.html');
});

const PORT = 9000;
server.listen(PORT, () => {
  console.log(`Socket.IO server running on http://192.168.1.159:${PORT}`);
});

```
### Socket.io admin-ui
```js
const { createClient } = require('redis');

const redisClient = createClient({ url: 'redis://localhost:6379' });
const REDIS_CHANNEL = 'channel_name';

const sendMessages = async (count) => {
  await redisClient.connect();
  for (let i = 1; i <= count; i++) {
    const message = JSON.stringify({ text: `Test message ${i}`, timestamp: Date.now() }); // Ensure valid JSON
    await redisClient.publish(REDIS_CHANNEL, message);
    console.log(`Sent: ${message}`);
  }
  await redisClient.disconnect();
};

// Send 10,000 messages
sendMessages(10000);

```


### Tools and Scripts
1. **Redis Data Generator Script**:
   - A JavaScript script that generates and writes records to Redis.
   - The number of records is configurable.
code:
  
```js
const { createClient } = require('redis');

const redisClient = createClient({ url: 'redis://localhost:6379' });
const REDIS_CHANNEL = 'channel_name';

const sendMessages = async (count) => {
  await redisClient.connect();
  for (let i = 1; i <= count; i++) {
    const message = JSON.stringify({ text: `Test message ${i}`, timestamp: Date.now() }); // Ensure valid JSON
    await redisClient.publish(REDIS_CHANNEL, message);
    console.log(`Sent: ${message}`);
  }
  await redisClient.disconnect();
};

// Send 10,000 messages
sendMessages(10000);

```

2. **Timestamp Functionality (In Progress)**:
   - Modify the generator script to include timestamps for each Redis record.
   - These timestamps will be used to calculate the delay between writing to Redis and reading from Socket.IO.

3. **Latency Calculation on Socket.IO** (Planned):
   - Retrieve timestamps from Redis through Socket.IO.
   - Calculate and log the delay between the write and read operations.

4. **Prometheus Integration** (Planned):
   - Connect Prometheus to the setup for collecting latency metrics.
   - Visualize the data using a dashboard for better analysis.

## Steps Completed
1. **Environment Setup**:
   - Redis container running on Docker.
   - Socket.IO server and admin dashboard configured.

2. **Data Generator Script**:
   - Script created to write configurable amounts of data to Redis.

## Next Steps
1. Update the Redis generator script to include timestamps.
2. Implement latency calculation on the Socket.IO server.
3. Integrate Prometheus for monitoring metrics.
4. Analyze collected data to identify potential bottlenecks.

## Notes
- Ensure all logs are structured for easy debugging.
- Validate results across multiple test cases.

---

> This template can be updated with additional information and scripts as progress is made.

