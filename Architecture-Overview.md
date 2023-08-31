
# NatterNet Architecture Overview

In this Wiki page, we're diving into the architecture of NatterNet, explaining how the application handles requests from end to end. Specifically, we're focusing on how WebSockets and other components interact in the system.

## How Different Domains Send Data to WebSocket Clients

In NatterNet, the WebSocket entrypoint acts as a centralized gateway for real-time communication, located under the `user domain`. All clients connect to the WebSocket server via the URL `api/v1/ws/[ACCESS TOKEN]`. Once the client is authenticated and connected, it starts receiving real-time updates based on the user's subscription or actions. This WebSocket server is also a subscriber to the NATS streaming service, which listens for specific events published by different domains in the application.

For instance, when a new message is created in the `chat domain`, the chat service publishes an event to NATS. The WebSocket server, listening to this event, will then forward the new message to all relevant WebSocket clients. This architecture allows us to maintain a single WebSocket connection per user, while still being able to disseminate information from multiple domains. It provides a cohesive and scalable way to manage real-time updates and significantly reduces the complexity of client-side implementations.


 +--------------+           +--------------+             +------------+                   +-----------+
 | HTTP Clients | --------> | HTTP API     | ----------> | Domain     | ----------------> | NATS       |
 | (Web, Mobile)|           | (Interfaces) |             | (Services) |                   | (Streaming)|
 +--------------+           +--------------+             +------------+                   +-----------+
                                              |                                           /       
                                              |                                          /
                                              |                                         /
                                              |                                        /
                                              |                                       /
                                              |                                      /
 +--------------+                              |                                     /      +--------------+
 | WebSocket    | <-----------------------------------------------------------------------| WebSocket    |
 | Clients      |  Listens to NATS Events and sends data to WebSocket clients            | Server       |
 +--------------+                                                                         +--------------+



### Key Components and Flow

1. **HTTP Clients**: These are the clients that send HTTP requests. This can be a web browser, a mobile app, or any other service capable of sending HTTP requests.
   
2. **HTTP API (Interfaces)**: This layer serves as the entry point for all client requests. It forwards requests to the corresponding domain services.

3. **Domain Services**: This is where the business logic resides. After processing a request, a message is published to the NATS streaming server.

4. **NATS Streaming**: A message broker that WebSocket server listens to.

5. **WebSocket Server**: This listens to NATS events and forwards the data to connected WebSocket clients.

> Note: The arrows in the diagram represent the direction of the data flow.

This architecture ensures a clean separation of concerns, enhances maintainability, and allows for greater scalability.
