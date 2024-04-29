## Request Handler Microservice

## Request Object
This contains fields a help request object can represent.

-	requesterId: Identifies the user making the request.
-	requestId: represents request unique ID to help uniquely identify the request and avoid duplication.
-	requestDescription: Describes the help request.
-	requestTime: Indicates when the request was made.
-	requestStatus: Represents the current status of the request.
-	requestPriority: Represents urgency or importance level of the help request. It is represented with 'RequestPriority' enum.
-	requestLocation: Specifies location where help is needed. This can be address or coordinates.
-	requestCategory: Represents type of help needed. It is represented with 'RequestCategory' enum.
-	requestType: Specifies whether request requires "in-person" assistance or can be addressed digitally. It is represented with 'RequestType' enum.
-	requestFor: Specifies whether request is for self or someone else.

## RequestStatus Enum
Represents various states a help request can transition through.
-	Pending
-	In_progress
-	Completed
-	Cancelled

## RequestPriority Enum
Represents values a help request's urgency/importance level can have.
-	Low
-	Medium
-	High

## RequestCategory Enum
Represents values for type of help request can have.
-	Technical Support
-	Financial Support
-	Legal Support

## RequestType Enum
Represents values type of help request. This is helpful for service providers in understanding the nature of the request and how best to assist the user.
-	In-Person
-	Digitial

## Request Microservice Design
This contains required endpoints for creating, updating, and retrieving help requests. 

-	Controller: Defines REST endpoints to handle incoming help request.
-	Service: Implements business logic for managing help request.
-	Repository: Defines interface with the database for CRUD operations.
-	Documentation: Documents API endpoints using tools like Swagger for better understanding and consumption by other developers (?).

## ToDos
-	Update with AWS step functions.

## Flow Diagram (.PNG)
This contains flow diagram of processing of the help request.
Please refer to Embed-diagrams (https://github.com/jgraph/drawio/wiki/Embed-Diagrams) documentation from GitHub to read/write this image.

![Saayam-Request-Service-Flow-User Request Handler Service drawio](https://github.com/saayam-for-all/request/assets/43979219/23350ff2-384d-450a-af02-319c403da9fe)

![Saayam-Request-Service-Flow-Use Case - New User Request drawio](https://github.com/saayam-for-all/request/assets/43979219/52cdcdd5-ed61-40b5-9837-5af0b3907200)



 