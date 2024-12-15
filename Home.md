Detailed documentation for our project
Phones Repair - is a project designed to simplify the work of technicians in a phone repair workshop. The project is based on Spring Boot and provides an API for adding orders, tracking order statuses, and managing orders. Order data is stored in a PostgreSQL database, managed via pgAdmin4. The project uses Spring Boot version 3.2.5

Project structure
The project is divided into several main directories and files, each of which performs a specific function:
●	src/: The main directory for the project's source code, containing all Java classes and resources.
●	main/: The directory for the application's main source code.
●	java/: This directory contains the packages and Java classes that form the core of the application.
●	com.example.phones_repair/:The package containing the application's classes.
●	controller/:  The package where the controllers are located.
●	dto/: A package containing objects used for transferring data between application subsystems via getters/setters.
●	entities/: A package containing entities—objects with names and attributes.
●	exceptions/: A package containing exceptions.
●	mapper/: A package containing mappers that help link database tables to application objects.
●	repositories/: A package containing JPA repositories.
●	service/: A package containing Spring Boot services.
●	resources/:A directory for application resources such as configuration files and static assets.
●	application.properties:The Spring Boot configuration file containing application settings.
●	test/: A directory for test source code and resources.
●	pom.xml: The Maven project file defining dependencies and project configuration.
●	target/: A directory where Maven stores compiled classes, artifacts, and test results.

Main Goal:
Develop a phone repair management system for workshops with a database and graphical interface.
Features:
• Registration of clients, masters, and suppliers
• Management of orders and parts
• Reports on orders

ER Model Representation:
• Client ↔ Order (1:M)
• Supplier ↔ Available Details (1:M)
• Available Details ↔ Ordered Details (1:M)

Tools:
• JavaFX for the interface
• Spring Boot for the backend
Features:
• CRUD operations for orders, clients, and parts
• Validation and error handling

Results of the Project:
• A database for managing phone repairs has been implemented.
• The interface is convenient and functional.

Summary:
• The system is ready for further expansion and the addition of new features.

