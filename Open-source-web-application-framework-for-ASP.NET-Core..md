AUA FrameWork is a Open source web application framework for ASP.NET Core.


Services

All businesses are implemented in the form of services and created in the service layer. The service layer uses the Service Infrastructure layer and automatically connects to each service in its own Repository. The advantage of this approach is that the developer is not involved in the two concepts of repository and service and focuses only on the service itself. The service has its own built-in Repository, which is one of the most important features of the AUA framework architecture. For example, if we want to write a service for Student Entity, we need to first create an interface for Student Entity which inherits from the IGenericEntityService class. At the third step we need to create a Service in Services directory. The service must inherit from the GenericEntityService class and implement the IStudentService interface built in the previous step. By default, the service created contains all the functions required to work with Repository. List of Repository functions that are automatically added to each service. Implement the business into the services. One service can use other services. You can easily inject services into another and use it. 

Service 	Description
Entities Service 	These types of services are for working with entities and have a repository inside, Moreover, the business related to each entity is written in each service.
Business Service 	This type of service is intended for the implementation of businesses.
General Service 	General services that are used throughout the application, such as the login service - JWT Token service.
List Service 	Quick Report Service - To write quick operational reports.
Report Service 	A service used for getting Enterprise reports.
SQL Function Service 	A service used for access to SQL Function and Stored procedure.
Validation Service 	Services to validate the view models sent by clients.
Log Service 	Logging service.
InMemory Service 	Services used for working with in-memory data.
Views Service 	Services used for working with SQL Service views.
External Service 	Services used for working with the external service.
External Service Provider 	Services to cover and match external services with the Core Domain.