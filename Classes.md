TaskManagerPRO uses MVC model in its software design.
Classes are separated in different packages depending on its type. We introduce three types: 
* Entity Class
* Boundary Class
* Controller Class
This model helps for better manipulation with the code. As well as it allows to implement the Bridge pattern for database connection. Basically, we separated all the database connection code to an absolutely different class. So controller do not know about how to work with the database. They just receive the required data from the outside classes.


Current Entity Classes:
* Login
* User
* Task
* Project
* Manager
