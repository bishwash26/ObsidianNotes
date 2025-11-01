
#### API Gateway Pattern
An API Gateway acts as a single entry point for all clients, routing requests to the appropriate microservices. It can handle cross-cutting concerns such as authentication, logging, rate limiting, and load balancing.

Advantages:
1. Application level services are never exposed
2. Client side is simplified.

Disadvantage:
1. Can add extra lag if gateway process are not optimized.

#### Database Per Service Pattern
Each microservice has its own database, ensuring loose coupling and independent data management. This pattern avoids a single point of failure and allows services to use different types of databases suited to their needs.

Loose couping advantages:
1. Minimized dependencies
2. Independent deployments

Disadvantages: 
1. Potential data duplications
2. Complex transactions are hard to handle

Communication. through services through:
API Gateway, Message Brokers, GRPC

### Circuit Breaker Pattern
 -> Prevents an application from repeatedly trying to execute an operation that is likely to fail.

-> Provides fallback when a relevant service is down.

![[Pasted image 20250912184437.png]]


Circuit breaker library in java: ressilence4j.


#### Service Discovery Pattern
Service Discovery allows microservices to find and communicate with each other dynamically. It involves a service registry where services register themselves and look up other services.

All the registered service with their private internal IP will be registered in common place called service registry.

![[Pasted image 20250913130416.png]]


-> Client Side Service Discovery
-> Server Side service Discovery

#### Event Sourcing Pattern
-> Storing sequence of events (state changes) as logs, allowing the system to re-construct past states and audit trails

Event Sourcing process:
-> Capture events instead of states 
-> Store events in sequence
-> Reconstruct state by replaying events
-> Replay events for debugging
![[Pasted image 20250913131651.png]]


### CQRS 
CQRS separates the read and write operations of a data store. Commands (write operations) update the state, while queries (read operations) fetch data from a different model optimized for reads.

![[Pasted image 20250913131807.png]]


### SAGA Pattern
-> Mananges distributed transactions across multiple services by co-ordinating a sequence of events

### Approaches within Saga

Choreography Based 
-> No-central co-ordinator, each service knows what to do.
-> Service communicates through events via message queue and event streams.
-> Services operate independently
-> If the services fail it publishes a failure event and other event can listen to it.
-> Framework that uses saga is Axon Saga 

Orchestrator Based
-> Single central orchestrator which tells each service when to start and when to proceed.
-> Orchestrator has detailed knowledge around each service and responsibilites.
-> Apache Camel provides an implementation fo Saga Enterprise Integration Pattern.

Prefer choreography if the transactional steps are simple with no-complex branchings or business flows.


### Stranger Fig Pattern
Incrementally replace  legacy system with microservices architecture.

### BulkHead pattern
Isolates system components to reduce the impact a failure. Can be implemented by assigning seperate thread pools to different task. For example if there is catalogue, stream and payement. Even if catalogue service fails or eats up too much resources, user can still stream without any interruptions. Also assign different db connection to each services. 

### Sidecar Design Pattern
The Sidecar pattern deploys helper components (sidecars) alongside the main microservices. These sidecars handle cross-cutting concerns like logging, monitoring, and configuration management, allowing the main services to focus on business logic.

Sidecar are language independent and the main service calls with HTTP.





## What is 2PC for Distributed Transaction Management?
Ensures all the participants in a distributed transaction either commit or abort ensureing consistency.
Used by maintaining co-ordinator which at first phase asks if all services to agree to commit and in second phase all the service a vote to commit or abort a transaction.

