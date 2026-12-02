#Azure #StorageAccounts #ServiceBus

Storage Blob Data Contributor

Can be assigned at multiple scopes
- Container 
- Storage Account 
- Resource Group
- Subscription


### ServiceBus

| Role                            | Permissions                                       |
| ------------------------------- | ------------------------------------------------- |
| Azure Service Bus Data Sender   | Send messages to queues/topics                    |
| Azure Service Bus Data Receiver | Receive messages from queues/subscriptions        |
| Azure Service Bus Data Owner    | Full data access (send, receive, manage entities) |
RBAC assignments can be applied at multiple levels:
1. Specific Queue
2. Specific Topic
3. Specific Subscription
4. Service Bus Namespace