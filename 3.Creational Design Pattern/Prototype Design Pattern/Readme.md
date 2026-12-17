# Prototype Design Pattern - Complete Guide

## What is the Prototype Pattern?

The **Prototype Pattern** is a creational design pattern that lets you create new objects by **cloning an existing, pre-configured object** (the prototype) instead of building a new one from scratch.

**Think of it as:** Using a photocopy machine or duplicating a master Google Doc template—you set up the layout, branding, and rules once, then duplicate it and change only the parts that need to be different.

---

## Core Theory: How It Works in One Go

1. **The Bottleneck:** Sometimes creating an object requires heavy work—like querying a database, reading HTML/CSS templates from disk, or calling an external API. Doing this repeatedly for similar objects slows down your application.
2. **The Shift:** Instead of calling `new MyObject()` every time, you build **one master object** (the Prototype) and keep it ready in memory.
3. **The Clone:** Whenever you need a new instance, you ask the prototype to **copy itself** (`clone()`). Because the heavy setup is already done in memory, cloning takes microseconds.
4. **The Customization:** You take the fresh clone and modify only the specific fields that differ (e.g., recipient email, user name, or dynamic body text) without affecting the original master template.

---

## Real-World Analogy: Company Email Templates

**Without Prototype (Expensive & Repetitive):**

~~~~text
Sending 1,000 Welcome Emails:

1. Query database for company logo & HTML header
2. Load CSS styling and legal footer from file storage
3. Set default SMTP headers
4. Fill in user's email & name
5. Repeat steps 1–4 a thousand times! ❌
~~~~

**With Prototype (Fast & Clean):**

~~~~text
Sending 1,000 Welcome Emails:

1. Load master template ONCE at startup (Steps 1–3)
2. Clone the master template in memory (microseconds)
3. Set user's email & name -> Send! ✅
~~~~

---

## Problem Without Prototype

~~~~java
// Creating every email from scratch repeats expensive DB/File I/O operations
public class NotificationService {
    public void sendBulkWelcomeEmails(List<String> userEmails) {
        for (String email : userEmails) {
            // Expensive: Hits DB/Disk 1,000 times for the exact same branding!
            EmailNotification notification = new EmailNotification("WELCOME_TEMPLATE");
            notification.loadBrandingFromDatabase(); 
            notification.loadFooterFromStorage();    
            
            notification.setRecipient(email);
            notification.send();
        }
    }
}
~~~~

**Problem:** Repeatedly running expensive setup logic for objects that share 90% of the same data.

---

## Solution With Prototype

~~~~java
// Load the master template ONCE, then clone it 1,000 times
EmailNotification welcomePrototype = new EmailNotification("WELCOME_TEMPLATE");
welcomePrototype.loadBrandingFromDatabase();
welcomePrototype.loadFooterFromStorage();

for (String email : userEmails) {
    EmailNotification copy = welcomePrototype.clone(); // Instant in-memory copy!
    copy.setRecipient(email);
    copy.send();
}
~~~~

---

## Java Implementation (Email Template Engine)

> **Best Practice:** In modern Java, use a **Copy Constructor** with a custom `clone()` method instead of Java's legacy `java.lang.Cloneable` interface. Copy constructors safely handle `final` fields, avoid checked exceptions, and make deep copying explicit.

### 1. Prototype Interface

~~~~java
public interface EmailPrototype {
    EmailPrototype clone();
}
~~~~

### 2. Concrete Prototype (`EmailNotification.java`)

~~~~java
import java.util.HashMap;
import java.util.Map;

public class EmailNotification implements EmailPrototype {
    private String subject;
    private String headerHtml;
    private String footerHtml;
    private String recipient;
    private String body;
    private Map<String, String> headers; // Mutable object requiring deep copy

    // Expensive constructor: Simulates loading template & branding from DB/Disk
    public EmailNotification(String subject, String headerHtml, String footerHtml) {
        System.out.println("Loading template '" + subject + "' from Database (Expensive)...");
        this.subject = subject;
        this.headerHtml = headerHtml;
        this.footerHtml = footerHtml;
        this.headers = new HashMap<>();
        this.headers.put("X-Company", "Acme Corp");
        this.headers.put("Content-Type", "text/html");
    }

    // Copy Constructor: Fast, safe deep copy
    private EmailNotification(EmailNotification source) {
        this.subject = source.subject;
        this.headerHtml = source.headerHtml;
        this.footerHtml = source.footerHtml;
        // Deep copy the mutable map so changes on a clone don't leak into the master
        this.headers = new HashMap<>(source.headers);
    }

    @Override
    public EmailNotification clone() {
        return new EmailNotification(this);
    }

    // Setters for request-specific customization
    public void setRecipient(String recipient) { this.recipient = recipient; }
    public void setBody(String body) { this.body = body; }
    public void addHeader(String key, String value) { this.headers.put(key, value); }

    @Override
    public String toString() {
        return "To: " + recipient + " | Subject: '" + subject + "' | Body: '" + body + "' | Headers: " + headers;
    }
}
~~~~

### 3. Prototype Registry (`TemplateRegistry.java`)

A central cache that initializes master templates once and serves fresh clones on demand.

~~~~java
import java.util.HashMap;
import java.util.Map;

public class TemplateRegistry {
    private final Map<String, EmailNotification> templates = new HashMap<>();

    public TemplateRegistry() {
        // Initialize expensive prototypes once
        templates.put("WELCOME", new EmailNotification(
            "Welcome to Acme!", "<h1>Welcome!</h1>", "<footer>Unsubscribe</footer>"
        ));
        templates.put("RECEIPT", new EmailNotification(
            "Your Order Receipt", "<h1>Order Confirmed</h1>", "<footer>Support: help@acme.com</footer>"
        ));
    }

    public EmailNotification getTemplate(String key) {
        EmailNotification prototype = templates.get(key);
        if (prototype == null) {
            throw new IllegalArgumentException("No template found for key: " + key);
        }
        // Always return a clone so the master template remains untouched
        return prototype.clone();
    }
}
~~~~

### 4. Client Code (`Main.java`)

~~~~java
public class Main {
    public static void main(String[] args) {
        System.out.println("=== 1. Initializing Registry ===");
        TemplateRegistry registry = new TemplateRegistry();

        System.out.println("\n=== 2. Cloning & Customizing Emails ===");
        
        // Clone 1: Welcome email for Alice
        EmailNotification email1 = registry.getTemplate("WELCOME");
        email1.setRecipient("alice@example.com");
        email1.setBody("Hi Alice, welcome aboard!");
        email1.addHeader("X-Priority", "High"); // Only affects Alice's email

        // Clone 2: Welcome email for Bob
        EmailNotification email2 = registry.getTemplate("WELCOME");
        email2.setRecipient("bob@example.com");
        email2.setBody("Hi Bob, thanks for signing up!");

        // Clone 3: Receipt email for Alice
        EmailNotification email3 = registry.getTemplate("RECEIPT");
        email3.setRecipient("alice@example.com");
        email3.setBody("Your order #1042 has shipped.");

        System.out.println(email1);
        System.out.println(email2);
        System.out.println(email3);
    }
}
~~~~

**Output:**

~~~~text
=== 1. Initializing Registry ===
Loading template 'Welcome to Acme!' from Database (Expensive)...
Loading template 'Your Order Receipt' from Database (Expensive)...

=== 2. Cloning & Customizing Emails ===
To: alice@example.com | Subject: 'Welcome to Acme!' | Body: 'Hi Alice, welcome aboard!' | Headers: {X-Company=Acme Corp, Content-Type=text/html, X-Priority=High}
To: bob@example.com | Subject: 'Welcome to Acme!' | Body: 'Hi Bob, thanks for signing up!' | Headers: {X-Company=Acme Corp, Content-Type=text/html}
To: alice@example.com | Subject: 'Your Order Receipt' | Body: 'Your order #1042 has shipped.' | Headers: {X-Company=Acme Corp, Content-Type=text/html}
~~~~

**Notice:** The database load ran only **twice** (at startup), while generating customized emails happened instantaneously in memory!

---

## Shallow Copy vs. Deep Copy

Understanding how references are copied is the most critical part of implementing the Prototype pattern:

| Feature | Shallow Copy | Deep Copy |
| :--- | :--- | :--- |
| **What it copies** | Primitives (`int`, `boolean`) and object references (memory addresses). | Primitives **and** creates brand-new copies of nested objects/collections. |
| **Shared state risk** | **High.** Modifying a `List` or `Map` in the clone also corrupts the original prototype. | **None.** Original and clone are 100% independent. |
| **Example** | `this.headers = source.headers;` ❌ | `this.headers = new HashMap<>(source.headers);` ✅ |

---

## When to Use the Prototype Pattern

✅ **Use when:**
* **Object creation is expensive:** Initializing the object involves database queries, file I/O, or network calls.
* **Objects share common defaults:** You need many instances that share a base configuration with only minor per-request tweaks (e.g., emails, PDF reports, default user roles).
