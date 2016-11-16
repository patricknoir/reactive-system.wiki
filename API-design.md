# API

The purpose of the system is to have a straightforward way to replace synchronous REST API with asynchronous routing. Asynchronous communication comes with certain challenges which have to be addressed in design of such a system. One of those is delivery semantics, which can be done in 3 ways:
- exactly once
- at least once
- at most once
The first one is nearly impossible to achieve and the other two are dependant on the business logic, which means that both of them have to be supported by the system.

The definition of a route should include the following:
1. Path - unique identifier of a route (similar to HTTP address)
1. Input type 
1. Output type 

Besides those each route should also have the following configuration properties:
1. Delivery semantics - at-least-once and at-most-once would be the possible options
1. Request topic - in case of Kafka, other messaging systems may differ
1. Response topic(s) - there are issues to be resolved in here, because the response can come in different topics (think event sourcing and request-response, events should be emitted on one topic and responses on a different one, what to listen on?, similarly what if a command causes emission of many events?)
1. Serializers for input and output types

