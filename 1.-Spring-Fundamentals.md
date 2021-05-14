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

11. Spring is all about removing configuration code. 

12. Configuration code is considered brutal means it's hard to move these codes between different environments. Like we have to recompile our code moving to a different environment, also we have difficulties testing all of it.

13. Spring force you to use Maven or Gradle to manage dependencies. Maven repository has sources, java-docs, binaries all available for download.

14. The main reason spring wants to use maven because of their transitive dependencies[like adding all others stuff needed like bundled all together] that are required to run the project.

15. Latest Java configuration:  no XML, no applicationContext.xml file [Old version: too much XML, latter version includes namespaces to aid in development -> still developers wanted no XML => enter java configuration [everything available ] ]

16. Spring boot can be used as well but it is much more complex and gaint black box.

**17. Very important: you can simply copy the project from the finder but you need to change the .iml file and the artifactId manually as well.

18. At the creation time of the project add the build/plugin section so that you won't get errors like complied in java11 but ran on java5 or other maven-related error.

19. To begin config we need a file where we can bootstrap everything at say AppConfig

20. applicationContext.xml is replaced by @Configuration. @Configiration annotation is a class-level annotation. 

21. Method used with @Bean annotation is used to get instances of spring beans.

22. We can use another bean to create an instance of our bean. Say service requires bean of repository we can set it in our bean using the bean of repository class. 
Ex: 
@Bean(name = "customerRepository")
public CustomerRepository getCustomerRepository(){
    return new HibernateCustomerRepositoryImpl();
}

@Bean(name = "customerService")
public CustomerService getCustomerService(){
<--this is an interface-->
    CustomerService customerService = new CustomerServiceImpl()<--this is actual code class-->;
    customerService.setCustomerRepository(getCustomerRepository());
    return customerService;
}

**23. These beans are by default, a singleton and will only execute the method the first time it's called. [means I[applciation] don't have to create a new bean every time we called this] 

24. By using setter injection we removed the hardcoded injection.

25. Question now not use new HibernateCustomerRepositoryImpl() directly instead of customerService.setCustomerRepository(getCustomerRepository()); 
Answer: Because we can call getCustomerService() but only HibernateCustomerRepositoryImpl will be created. This being implemented as a singleton is a good thing

26. Constructor Injection: 
Ex: 
@Bean(name = "customerRepository")
public CustomerRepository getCustomerRepository(){
    return new HibernateCustomerRepositoryImpl();
}

@Bean(name = "customerService")
public CustomerService getCustomerService(){
    CustomerServiceImpl customerService = new CustomerServiceImpl(getCustomerRepository());
    return customerService;
}

27. Scope and auto wiring: 
Scope != Patterns, Spring implements a lot of patterns for you.

28. There are 5 scopes available inside of our spring to configure bean inside our application.
a. Valid in any configuration is singleton
b. Prototype: New bean per request.
Valid in web-aware spring projects:
c. Request
d. Session
e. Global

29. Singleton: 
- Restrict to the creation of one object of a class.
- It's default bean scope
- It means one instance per spring container or application context. People also say one instance per JVM but we can spin up more than one spring container per JVM so one instance per Spring container is the correct term. 

30. We use @Scope to define the scope of configuration. We use the AOP jar to use this annotation before using maven. But since we are using maven it's just a transitive dependency that is already available in our project.

31. Prototype: opposite of singleton means instance per request.

32. Request scope: bean per HTTP request. A lot like the prototype except it's for the life cycle of bean request, which is fairly short but longer than the prototype when I asked the container for a bean.

33. Session scope: A single bean per HTTP session that lives as long as that user session is alive like how long they are alive on that website. 

34. Global session: A single bean per application. So once I access it, it's alive for the duration of that application, not just my visit to that application. It's will live till the application gets redeployed or it's get rebooted on that server.

35. Autowire: It is a great way to reduce wiring up and configuration of code. It's convention our configuration.

36. To Autowire our application using a java configuration we simply need to add a component scan to our configuration file using @ComponentScan annotation

37: Stereotype annotations: To fully autowire our application. 

38. @Component and @Bean are basically the same things the difference is @bean is at method level whereas @component is at the class level.

39. @Repository: to denote repository class

40. @Service: It means where we are putting our business logic. It doesn't mean web service or microservice. 

41. @Controller: This is where are creating a web microservice for our app.

42. 