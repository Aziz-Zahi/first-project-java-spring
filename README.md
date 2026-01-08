First Project Java Spring
This is my first Spring Boot project at Vistula University.

The project was generated using Spring Initializr with the following configuration:

Project: Maven. Language: Java. Dependencies: Spring Web, Lombok, and Thymeleaf.

The HelloController uses @Controller and @GetMapping to map URLs to Java methods. 
It uses the Model object to pass data from the backend to the Thymeleaf frontend The View (Thymeleaf)
A greeting.html file was created in the src/main/resources/templates folder.
It displays the name passed from the controller and includes an image  
![img.png](img.png)
How to Run
Ensure Maven is installed and the project is imported into your IDE.
Run FirstProjectJavaSpringApplication.java.
The server starts on port 8080 by default. 
Visit http://localhost:8080 or http://localhost:8080/greeting in your browser.
