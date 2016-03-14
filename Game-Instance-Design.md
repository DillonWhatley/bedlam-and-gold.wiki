# Overview
Server manages the state of the game world and clients use the WebSockets technology to receive updates from the game instance on the server.

Clients may be active or inactive by setting a flag as a result of timeout or user input.

Each game instance receives events emitted from active clients in real time. The events are pushed onto a queue of the same length as the number of active clients. Only one event can be emitted per active client. The events are interpreted by business logic when the event queue is at its maximum size. The server responds to all clients with an event in response to each event in the queue. Once the queue is exhausted the server saves its state and waits for the event queue to be filled again.

