# System Design

The first question asked in a system design interview concerns non-functional requirements.

Does this system require strong consistency — is it important that the data be the same for every user at all times?

Most of the time the answer is no. Eventual consistency is usually acceptable.

# CAP Theorem

Every distributed system must balance these 3 properties. Partition tolerance is a given — the real decision is between consistency and availability.

## Consistency
All clients and nodes see the same data at the same time.

## Availability
Every request receives a response.

## Partition Tolerance
The system continues to function even when a node experiences a network outage.