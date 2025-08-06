# 🌱 Spring Framework Concepts and Features

This document explains the core concepts of the Spring Framework, including IoC, Dependency Injection, AOP, and other key modules.

---

## 🔷 1. Spring Framework

- **What:** The core foundation and umbrella project of all Spring modules.
- **Includes:** Dependency Injection, AOP, data access, transaction management, web, security, etc.
- **Purpose:** Provides loose coupling via IoC container and modular components to build enterprise Java applications.

---

## 🔷 2. Spring Boot

- **What:** A rapid application development extension on top of Spring Framework.
- **Purpose:** Makes Spring easy to use by:
  - Auto-configuring common components
  - Providing starter dependencies
  - Embedding Tomcat/Jetty server
  - Zero XML config

**Use Spring Boot when:**
- You want to build a Spring-based app quickly
- You prefer convention over configuration

---

## 🔷 3. Spring MVC

- **What:** A web module in the Spring Framework used for building synchronous, servlet-based web apps.
- **Programming model:** Based on the Servlet API and blocking I/O.

**Use Spring MVC when:**
- Your app is traditional request/response based

---

## 🔷 4. Spring WebFlux

- **What:** A reactive web framework for non-blocking, asynchronous apps.
- **Introduced in:** Spring 5
- **Programming model:** Uses Project Reactor (Flux, Mono)

**Use Spring WebFlux when:**
- You need reactive APIs
- You expect high concurrency

---

## 🧠 Comparison Table

| Feature               | Spring Framework | Spring Boot      | Spring MVC        | Spring WebFlux       |
|----------------------|------------------|------------------|-------------------|----------------------|
| Type                 | Core Framework   | Framework Ext.   | Web Module        | Reactive Web Module  |
| Synchronous/Async    | Both             | Both             | Synchronous       | Asynchronous         |
| Blocking/Non-blocking| Both             | Both             | Blocking          | Non-blocking         |
| Servlet-based        | Yes              | Yes              | Yes               | Optional             |
| Uses Project Reactor | No               | No               | No                | Yes                  |

---

## 🌱 Core Concepts in Spring Framework

### 1. Inversion of Control (IoC)
Spring manages object creation and wiring instead of you.

### 2. Dependency Injection (DI)
Dependencies are injected into a class from the outside.

```java
@Service
public class OrderService {
    private final PaymentService paymentService;

    @Autowired
    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

### 3. Aspect-Oriented Programming (AOP)
Separates cross-cutting concerns like logging, security, etc.

```java
@Aspect
@Component
public class LoggingAspect {
    @Before("execution(* com.example.service.*.*(..))")
    public void logBefore(JoinPoint joinPoint) {
        System.out.println("Calling method: " + joinPoint.getSignature().getName());
    }
}
```

---

## 🧰 Key Modules

| Module              | Purpose                                                  |
|---------------------|----------------------------------------------------------|
| Core Container      | Provides IoC and DI                                      |
| Spring AOP          | Aspect-Oriented Programming support                      |
| Spring Context      | Application context and bean lifecycle                   |
| Spring SpEL         | Expression language in configuration                     |
| Spring JDBC         | Simplified JDBC data access                              |
| Spring ORM          | ORM integration (Hibernate, JPA)                         |
| Spring Transaction  | Transaction management                                   |
| Spring Web          | Core web support                                         |
| Spring MVC          | Synchronous web apps                                     |
| Spring WebFlux      | Reactive web apps                                        |
| Spring Security     | Authentication and Authorization                         |
| Spring Test         | Testing Spring apps                                      |

---

## 🔁 Bean Lifecycle

1. Instantiate Beans  
2. Populate Properties  
3. Set bean name/classloader/factory  
4. Call custom init methods / @PostConstruct  
5. Bean is ready to use  
6. On shutdown, call @PreDestroy or destroy methods  

---

## ✅ Summary

| Concept     | Description                                               |
|-------------|-----------------------------------------------------------|
| IoC         | Container manages object creation and wiring              |
| DI          | Injects required dependencies into objects                |
| AOP         | Clean handling of cross-cutting concerns                  |
| SpEL        | Expression language for dynamic config                    |
| Lifecycle   | Full bean lifecycle support                               |

---

## ✅ When to Use Spring Framework

- You need fine-grained control over configuration  
- You're integrating with legacy systems  
- You want to learn the fundamentals of Spring  
- You're building custom frameworks or infrastructure  
