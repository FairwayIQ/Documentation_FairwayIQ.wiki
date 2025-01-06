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

// Required modules
const express = require('express');
const http = require('http');
const { Server } = require('socket.io');
const { createClient } = require('redis');
const { createAdapter } = require('@socket.io/redis-adapter');
const { instrument } = require('@socket.io/admin-ui');

// Create Express application for the Socket.IO server
const app = express();
const server = http.createServer(app);
const io = new Server(server, {
  cors: {
    origin: ["http://localhost:3030"], // Allow Admin UI origin
    methods: ["GET", "POST"],
    credentials: true,
  },
  transports: ["websocket"] // Enforce WebSocket transport
});

// Redis setup
const pubClient = createClient({ url: 'redis://localhost:6379' });
const subClient = pubClient.duplicate();

(async () => {
  await pubClient.connect();
  await subClient.connect();
  io.adapter(createAdapter(pubClient, subClient));
  console.log('Redis Adapter connected');

  // Subscribe to Redis channel
  const REDIS_CHANNEL = 'channel_name';
  await subClient.subscribe(REDIS_CHANNEL, (message) => {
    const receivedTime = Date.now(); // Timestamp for received message
    console.log(`Received from Redis: ${message}`);

    // Emit the message to all clients with delay information
    try {
      const parsedMessage = JSON.parse(message);
      const delay = receivedTime - parsedMessage.timestamp;
      console.log(`Delay: ${delay}ms`);
      io.emit('message', { id: 'Redis', text: parsedMessage.text, delay });
    } catch (err) {
      console.error('Error parsing message from Redis:', err);
    }
  });
})();

// Handle Socket.IO connections
io.on('connection', (socket) => {
  console.log(`User connected: ${socket.id}`);

  // Handle messages from clients
  socket.on('message', (data) => {
    console.log(`Message from ${socket.id}: ${data}`);
    const timestamp = Date.now();
    pubClient.publish('channel_name', JSON.stringify({ text: data, timestamp })); // Publish message to Redis
  });

  socket.on('disconnect', () => {
    console.log(`User disconnected: ${socket.id}`);
  });
});

// Integrate Admin UI
instrument(io, {
  auth: false, // Disable authentication for simplicity
  mode: 'development', // Enable development mode
});

// Start the Socket.IO server
const SOCKET_PORT = 9000;
server.listen(SOCKET_PORT, () => {
  console.log(`Socket.IO server is running on http://localhost:${SOCKET_PORT}`);
});

// Create a separate Express application for Admin UI
const adminApp = express();

// Serve the static Admin UI content
adminApp.use(express.static('./node_modules/@socket.io/admin-ui/ui/dist'));

// Start the Admin UI server
const ADMIN_PORT = 3030;
adminApp.listen(ADMIN_PORT, () => {
  console.log(`Admin UI is running on http://localhost:${ADMIN_PORT}`);
});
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
    const message = `Test message ${i}`;
    await redisClient.publish(REDIS_CHANNEL, message);
    console.log(`Sent: ${message}`);
  }
  await redisClient.disconnect();
};


sendMessages(10);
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

