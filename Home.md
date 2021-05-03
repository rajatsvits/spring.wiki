Welcome to the spring wiki!

1. Spring Framework started as just an inversion control container. This technique is often referred to as dependency injection. It was conceived to reduce or replace some of the java enterprise edition's complex configurations. Later on, it was built around without EJB's. The original concept was to work better with EJB's, but they realized they don't need EJB's for many situations.

2. Dependency Injection: It's simply removing hard-coded wiring in our app and using the framework to inject dependency resources where they are needed.

3. Tomcat is not an application server it's a web server. It's very easy to use it's lightweight. 

4. Spring is completely POJO-based[Plain old JAVA object] means any code we write in spring can be written without using spring at all.

5. Problem: The spring is trying to solve: testability, maintainability, scalability, complexity, business focus.

6. Business logic: say a business needs just the statement "select * from employee" but to that, we have to write a lot of JDBC code like connection, statements, try-catch-block, driver manager, finally-block, and a lot of if statements

7. The main idea is to remove configuration code and lookup code and let the developer focus on business needs. 

8. Spring encourages development with interfaces easy to test, less configuration, reduces, complexity.

9. Spring is a glorified HashMap. It's actually called an application context. The application context is the configured spring container with all of the dependencies wired up in it. 

10. Spring can also be used as a registry.