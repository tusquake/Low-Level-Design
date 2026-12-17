# Payment Gateway Integration - Adapter Design Pattern

A demonstration of the **Adapter Design Pattern** implemented in Java and Spring Boot, showcasing how to integrate an incompatible third-party payment SDK (Razorpay) into a unified checkout system.

## Table of Contents

- [Overview](#overview)
- [Design Pattern Theory](#design-pattern-theory)
- [Problem Statement](#problem-statement)
- [Solution](#solution)
- [Project Structure](#project-structure)
- [Class Diagram](#class-diagram)
- [Implementation Details](#implementation-details)
- [How to Run](#how-to-run)
- [Example Output](#example-output)
- [Key Concepts](#key-concepts)
- [Benefits](#benefits)
- [Design Principles Applied](#design-principles-applied)

## Overview

This project demonstrates the Adapter Design Pattern through a Spring Boot e-commerce checkout application. The system uses an adapter to make an external, third-party payment client work seamlessly with the application's internal payment interface without altering existing business logic or third-party SDK code.

## Design Pattern Theory

**Pattern Type:** Structural Design Pattern

**Intent:** Convert the interface of a class into another interface that clients expect. The Adapter pattern allows classes to work together that couldn't otherwise because of incompatible interfaces.

### Real-World Analogy
Think of the Adapter pattern like a **travel power plug adapter**. If you travel from the US to Europe, your US laptop charger (the Client) cannot plug directly into a European wall socket (the Adaptee) because the shapes and voltages differ. A travel adapter sits in between—it accepts your US plug on one side and fits into the European socket on the other, translating the connection without modifying either the charger or the wall outlet.

### Types of Adapters
1. **Object Adapter (Used in this project):** Relies on **composition**. The adapter implements the target interface and holds an instance of the adaptee class, delegating calls to it. This is the preferred approach in Java and Spring Boot.
2. **Class Adapter:** Relies on **multiple inheritance** (subclassing both the target and the adaptee). Since Java does not support multiple class inheritance, this is rarely used unless the target is strictly an interface.

## Problem Statement

Modern e-commerce platforms need to process payments through external providers like Razorpay or Stripe. However, third-party SDKs come with their own method names, data formats, and conventions that rarely match your internal application architecture.

### Challenges:
- Internal checkout services expect a clean, standard payment interface (`processPayment(String orderId, double amount)`).
- Third-party SDKs (like `RazorpayClient`) use incompatible signatures (e.g., requiring amounts in paise instead of rupees, or different parameter orders).
- You cannot modify the third-party library's source code.
- Tightly coupling core checkout logic to a specific vendor makes switching or adding payment gateways difficult later.

## Solution

The Adapter Pattern solves this by introducing a dedicated wrapper component:

1. **Target Interface (`PaymentProcessor`)**: Defines the standard payment contract expected by your Spring Boot services.
2. **Adaptee (`RazorpayClient`)**: The external third-party SDK class with an incompatible interface.
3. **Adapter (`RazorpayAdapter`)**: A Spring `@Component` that implements `PaymentProcessor`, translates the incoming data (rupees to paise), and delegates the call to `RazorpayClient`.
4. **Client (`CheckoutService`)**: A Spring `@Service` that interacts solely with `PaymentProcessor`, completely unaware of Razorpay's underlying implementation.

## Project Structure

```text
src/main/java/com/example/payment/
├── PaymentProcessor.java    # Target interface
├── RazorpayClient.java      # Adaptee (Simulated 3rd-party SDK)
├── RazorpayAdapter.java     # Adapter Spring Bean
├── CheckoutService.java     # Client service
└── PaymentApplication.java  # Spring Boot entry point & demo runner
```

## Class Diagram

```text
┌─────────────────────────────────────────┐
│            PaymentProcessor             │ (Target Interface)
├─────────────────────────────────────────┤
│ + processPayment(orderId, amount)       │
└─────────────────────────────────────────┘
                    ▲
                    │ implements
                    │
┌───────────────────┴─────────────────────┐
│             RazorpayAdapter             │ (Adapter)
├─────────────────────────────────────────┤
│ - razorpayClient: RazorpayClient        │
├─────────────────────────────────────────┤
│ + processPayment(orderId, amount)       │
└───────────────────┬─────────────────────┘
                    │
                    │ uses (Composition)
                    ▼
┌─────────────────────────────────────────┐
│             RazorpayClient              │ (Adaptee / 3rd-Party SDK)
├─────────────────────────────────────────┤
│ + makeTransaction(amountInPaise, ref)   │
└─────────────────────────────────────────┘
```

## Implementation Details

### 1. Target Interface (`PaymentProcessor`)

Defines the standard interface that our application expects to use.

```java
package com.example.payment;

public interface PaymentProcessor {
    void processPayment(String orderId, double amount);
}
```

### 2. Adaptee (`RazorpayClient`)

Represents the external third-party SDK whose source code we cannot modify. Notice it expects the amount in paise (`int`) rather than rupees (`double`), and the parameter order is reversed.

```java
package com.example.payment;

// Simulated third-party Razorpay SDK class
public class RazorpayClient {
    public void makeTransaction(int amountInPaise, String receiptRef) {
        System.out.println("Paid " + amountInPaise + " paise via Razorpay for receipt: " + receiptRef);
    }
}
```

### 3. Adapter Class (`RazorpayAdapter`)

Registered as a Spring `@Component`, this class bridges the gap between `PaymentProcessor` and `RazorpayClient`.

```java
package com.example.payment;

import org.springframework.stereotype.Component;

@Component
public class RazorpayAdapter implements PaymentProcessor {

    private final RazorpayClient razorpayClient;

    public RazorpayAdapter() {
        this.razorpayClient = new RazorpayClient();
    }

    @Override
    public void processPayment(String orderId, double amount) {
        // Convert rupees to paise and match the SDK's method signature
        int amountInPaise = (int) (amount * 100);
        razorpayClient.makeTransaction(amountInPaise, orderId);
    }
}
```

### 4. Client Class (`CheckoutService`)

Uses constructor injection to receive a `PaymentProcessor`. It remains completely decoupled from Razorpay.

```java
package com.example.payment;

import org.springframework.stereotype.Service;

@Service
public class CheckoutService {

    private final PaymentProcessor paymentProcessor;

    public CheckoutService(PaymentProcessor paymentProcessor) {
        this.paymentProcessor = paymentProcessor;
    }

    public void checkout(String orderId, double totalAmount) {
        System.out.println("Initiating checkout for Order: " + orderId);
        paymentProcessor.processPayment(orderId, totalAmount);
    }
}
```

### 5. Demo Runner (`PaymentApplication`)

```java
package com.example.payment;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class PaymentApplication {

    public static void main(String[] args) {
        SpringApplication.run(PaymentApplication.class, args);
    }

    @Bean
    public CommandLineRunner run(CheckoutService checkoutService) {
        return args -> {
            checkoutService.checkout("ORD-1001", 499.50);
        };
    }
}
```

## How to Run

### Prerequisites
- Java Development Kit (JDK) 17 or higher
- Maven or Gradle
- Any Java IDE (IntelliJ IDEA, Eclipse, VS Code) or command line

### Running via Command Line (Maven)

```bash
# Clone the repository and navigate to the project root
cd payment-adapter-demo

# Run the Spring Boot application
./mvnw spring-boot:run
```

## Example Output

```text
Initiating checkout for Order: ORD-1001
Paid 49950 paise via Razorpay for receipt: ORD-1001
```

## Key Concepts

### Adapter Pattern Components

1. **Target (`PaymentProcessor`)**
   - The domain-specific interface that the client application expects and interacts with.
2. **Adaptee (`RazorpayClient`)**
   - The existing or third-party class containing the useful functionality, but with an incompatible interface.
3. **Adapter (`RazorpayAdapter`)**
   - Implements the Target interface, wraps an instance of the Adaptee, and translates requests and data formats between the two.
4. **Client (`CheckoutService`)**
   - Collaborates with objects conforming to the Target interface without knowing the concrete implementation details.

### When to Use the Adapter Pattern

- You want to integrate a third-party library or external API whose interface doesn't match your application's architecture.
- You need to work with legacy code without refactoring the existing codebase.
- You want to isolate data transformation logic (e.g., currency conversions, DTO mapping) away from core business logic.

## Benefits

1. **Single Responsibility Principle:** Separates interface translation and data conversion logic from core business logic.
2. **Open/Closed Principle:** You can introduce new payment adapters (e.g., `StripeAdapter`, `PayPalAdapter`) without modifying `CheckoutService`.
3. **Loose Coupling:** Business services depend only on internal interfaces rather than external vendor SDKs.
4. **Testability:** `CheckoutService` can be easily unit-tested by mocking `PaymentProcessor` without needing live SDK connections.

### Real-World Applications in Spring Framework

- **`HandlerAdapter` in Spring MVC:** Allows `DispatcherServlet` to invoke different controller types (`@Controller`, `HttpRequestHandler`, `Servlet`) through a single uniform interface.
- **Database Drivers (JDBC):** Acts as a bridge between standard Java database calls and vendor-specific database protocols (PostgreSQL, MySQL, Oracle).
- **Messaging & Cloud SDKs:** Wrapping AWS S3, Twilio, or SendGrid clients behind internal `StorageService` or `NotificationService` interfaces.

## Design Principles Applied

- **Dependency Inversion Principle:** High-level modules (`CheckoutService`) do not depend on low-level modules (`RazorpayClient`); both depend on abstractions (`PaymentProcessor`).
- **Composition over Inheritance:** `RazorpayAdapter` wraps `RazorpayClient` via composition rather than extending it.
- **Interface Segregation Principle:** Clients interact with a concise, purpose-built interface containing only the methods they need.
