# Multi-Channel Notification System - Bridge Design Pattern

A demonstration of the **Bridge Design Pattern** implemented in Java and Spring Boot, showcasing how to decouple notification types (abstractions) from delivery channels (implementations) so both can evolve independently.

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

This project demonstrates the Bridge Design Pattern through a Spring Boot notification service. Instead of creating a rigid hierarchy of classes for every combination of message type and delivery provider, the system splits them into two separate hierarchies connected via composition.

## Design Pattern Theory

**Pattern Type:** Structural Design Pattern

**Intent:** Decouple an abstraction from its implementation so that the two can vary independently.

### Real-World Analogy
Think of the Bridge pattern like a **universal TV remote and different TV brands**. The remote control (Abstraction) defines high-level actions like `turnOn()` or `volumeUp()`, while the TV hardware (Implementation) executes the actual infrared/Bluetooth signals. You can upgrade your remote (e.g., from a basic remote to a voice-controlled smart remote) without changing the TV, and you can buy a new TV brand (Sony, Samsung, LG) without redesigning the remote's core logic.

### Bridge vs. Adapter
* **Adapter** is used *after* classes are designed to make existing, incompatible interfaces work together.
* **Bridge** is designed *up-front* to let abstractions and implementations vary independently before class explosion happens.

## Problem Statement

Modern backend services need to send different types of notifications (Urgent Alerts, Promotional Offers, OTPs) across multiple delivery channels (Email, SMS, Push Notifications).

### Without the Bridge Pattern (Class Explosion)
Using traditional inheritance forces you to create a subclass for every combination:

```text
EmailUrgentAlert
SmsUrgentAlert
PushUrgentAlert
EmailPromoNotification
SmsPromoNotification
PushPromoNotification
```

### Challenges:
- **Cartesian Product Explosion:** Having $M$ notification types and $N$ delivery channels requires $M \times N$ classes.
- **Rigid Design:** Adding a new channel (e.g., WhatsApp) requires creating new subclasses for every single notification type.
- **Code Duplication:** Formatting logic for alerts or promotions gets duplicated across different channel subclasses.

## Solution

The Bridge Pattern splits the problem into two independent dimensions connected by a "bridge" (object composition):

1. **Implementation Layer (`NotificationSender`)**: Defines the low-level delivery mechanism (Email, SMS, WhatsApp).
2. **Abstraction Layer (`Notification`)**: Defines the high-level business message structure (Urgent Alert, Promotional Offer) and holds a reference to a `NotificationSender`.

## Project Structure

```text
src/main/java/com/example/notification/
├── NotificationSender.java         # Implementor interface
├── EmailSender.java                # Concrete Implementor
├── SmsSender.java                  # Concrete Implementor
├── Notification.java               # Abstraction
├── UrgentNotification.java         # Refined Abstraction
├── PromotionalNotification.java    # Refined Abstraction
└── NotificationApplication.java    # Spring Boot entry point & demo runner
```

## Class Diagram

```text
┌───────────────────────────┐          ┌───────────────────────────┐
│       Notification        │◆────────▷│    NotificationSender     │
├───────────────────────────┤          ├───────────────────────────┤
│ # sender: NotificationSender         │ + sendMessage(to, body)   │
│ + send(to, message)       │          └───────────────────────────┘
└───────────────────────────┘                        △
              △                                      │
              │                               ┌──────┴──────┐
      ┌───────┴────────┐                      │             │
┌─────┴──────┐  ┌──────┴──────┐        ┌──────┴─────┐ ┌─────┴─────┐
│   Urgent   │  │ Promotional │        │EmailSender │ │ SmsSender │
│Notification│  │Notification │        └────────────┘ └───────────┘
└────────────┘  └─────────────┘
```

## Implementation Details

### 1. Implementor Interface (`NotificationSender`)

Defines the low-level interface for sending messages across any delivery medium.

```java
package com.example.notification;

public interface NotificationSender {
    void sendMessage(String recipient, String formattedMessage);
}
```

### 2. Concrete Implementors (`EmailSender`, `SmsSender`)

Spring `@Component` beans that handle the actual third-party delivery logic.

```java
package com.example.notification;

import org.springframework.stereotype.Component;

@Component("emailSender")
public class EmailSender implements NotificationSender {
    @Override
    public void sendMessage(String recipient, String formattedMessage) {
        System.out.println("[EMAIL] To: " + recipient + " | Body: " + formattedMessage);
    }
}
```

```java
package com.example.notification;

import org.springframework.stereotype.Component;

@Component("smsSender")
public class SmsSender implements NotificationSender {
    @Override
    public void sendMessage(String recipient, String formattedMessage) {
        System.out.println("[SMS] To: " + recipient + " | Body: " + formattedMessage);
    }
}
```

### 3. Abstraction (`Notification`)

Holds a reference to `NotificationSender`—this composition reference **is the Bridge**.

```java
package com.example.notification;

public abstract class Notification {

    protected final NotificationSender sender;

    protected Notification(NotificationSender sender) {
        this.sender = sender;
    }

    public abstract void send(String recipient, String message);
}
```

### 4. Refined Abstractions (`UrgentNotification`, `PromotionalNotification`)

Extend the abstraction to apply specific formatting or business rules before delegating delivery to the bridge.

```java
package com.example.notification;

public class UrgentNotification extends Notification {

    public UrgentNotification(NotificationSender sender) {
        super(sender);
    }

    @Override
    public void send(String recipient, String message) {
        String formatted = "🚨 [URGENT ALERT]: " + message.toUpperCase();
        sender.sendMessage(recipient, formatted);
    }
}
```

```java
package com.example.notification;

public class PromotionalNotification extends Notification {

    public PromotionalNotification(NotificationSender sender) {
        super(sender);
    }

    @Override
    public void send(String recipient, String message) {
        String formatted = "🎉 Special Offer just for you! " + message;
        sender.sendMessage(recipient, formatted);
    }
}
```

### 5. Demo Runner (`NotificationApplication`)

Demonstrates mixing and matching any notification type with any Spring-managed sender bean at runtime.

```java
package com.example.notification;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class NotificationApplication {

    public static void main(String[] args) {
        SpringApplication.run(NotificationApplication.class, args);
    }

    @Bean
    public CommandLineRunner run(
            @Qualifier("emailSender") NotificationSender emailSender,
            @Qualifier("smsSender") NotificationSender smsSender) {
        return args -> {
            // Mix and match combinations freely at runtime
            Notification urgentSms = new UrgentNotification(smsSender);
            urgentSms.send("+91-9876543210", "Server CPU usage exceeded 95%");

            Notification promoEmail = new PromotionalNotification(emailSender);
            promoEmail.send("user@example.com", "Get 30% off on your next order!");

            Notification urgentEmail = new UrgentNotification(emailSender);
            urgentEmail.send("admin@example.com", "Database connection pool exhausted");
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
# Navigate to the project root
cd notification-bridge-demo

# Run the Spring Boot application
./mvnw spring-boot:run
```

## Example Output

```text
[SMS] To: +91-9876543210 | Body: 🚨 [URGENT ALERT]: SERVER CPU USAGE EXCEEDED 95%
[EMAIL] To: user@example.com | Body: 🎉 Special Offer just for you! Get 30% off on your next order!
[EMAIL] To: admin@example.com | Body: 🚨 [URGENT ALERT]: DATABASE CONNECTION POOL EXHAUSTED
```

### Bridge Pattern Components

1. **Abstraction (`Notification`)**
   - Defines the high-level control layer and maintains a reference to an object of type `Implementor`.
2. **Refined Abstraction (`UrgentNotification`, `PromotionalNotification`)**
   - Extends the interface defined by `Abstraction` with specialized business logic.
3. **Implementor (`NotificationSender`)**
   - Defines the interface for implementation classes. It doesn't have to match the Abstraction's interface; typically, it provides primitive operations.
4. **Concrete Implementor (`EmailSender`, `SmsSender`)**
   - Implements the `Implementor` interface with platform- or vendor-specific logic.

### When to Use the Bridge Pattern

- You want to avoid a permanent binding between an abstraction and its implementation (e.g., switching implementations at runtime).
- Both the abstractions and their implementations should be extensible via subclassing independently.
- Changes in the implementation of an abstraction should have zero impact on client code.
- You notice a proliferation of classes caused by two or more orthogonal dimensions of variation.

## Benefits

1. **Prevents Class Explosion:** Reduces $M \times N$ subclasses down to $M + N$ classes.
2. **Single Responsibility Principle:** High-level message formatting logic lives in `Notification`, while low-level transport logic lives in `NotificationSender`.
3. **Open/Closed Principle:** You can introduce new notification types or new delivery channels (e.g., `WhatsAppSender`) independently without touching existing classes.
4. **Runtime Flexibility:** Implementations can be swapped or injected dynamically via Spring dependency injection.

### Real-World Applications in Spring Framework & Java

- **SLF4J (Simple Logging Facade for Java):** Separates the logging API (`Logger` abstraction) from the underlying logging engine (`Logback`, `Log4j2`, `java.util.logging` implementations).
- **Spring `PlatformTransactionManager`:** Decouples Spring's declarative `@Transactional` abstraction from concrete transaction implementations (`JpaTransactionManager`, `DataSourceTransactionManager`, `JmsTransactionManager`).
- **JDBC API:** Separates standard Java database abstractions (`Connection`, `Statement`) from vendor-specific driver implementations.

## Design Principles Applied

- **Composition over Inheritance:** Replaces deep, multi-dimensional inheritance trees with object composition.
- **Dependency Inversion Principle:** High-level abstractions depend on the `NotificationSender` interface rather than concrete email or SMS providers.
- **Open/Closed Principle:** Both hierarchies can be extended independently without modifying existing code.

