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

![image](https://github.com/saayam-for-all/request/assets/43979219/0a79b4c2-8065-4249-a360-81dae1ae9fdf)


![image](https://github.com/saayam-for-all/request/assets/43979219/d392d759-18b0-42f3-bfca-b04665fe8439)


![image](https://github.com/saayam-for-all/request/assets/43979219/2fc2bdd1-5085-4908-840a-a701e7f270b7)


![image](https://github.com/saayam-for-all/request/assets/43979219/05c46be7-754a-4972-9834-cefa8b988022)


![image](https://github.com/saayam-for-all/request/assets/43979219/69ebd181-df82-47b4-b6ff-32e5ef1e4ae3)


![Saayam-Request-Service-Flow-Use Case - New User Request drawio](https://github.com/saayam-for-all/request/assets/43979219/52cdcdd5-ed61-40b5-9837-5af0b3907200)



 