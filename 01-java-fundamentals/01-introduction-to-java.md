# Introduction to Java

## What is Java?

- Java is a high-level, general purpose programming language and also a platform.
- Java is known for being:
  - strongly object-oriented
  - concurrent/ multi-threaded
  - secure
  - robust
  - portable
  - architecture-neutral

- Java is often described as strongly object-oriented, but it is not purely object-oriented, because Java has primitive data types such as `int`, `char`, `boolean`, etc., and not everything in Java is an object.

## What is platform?

- Any hardware or software environment in which a program runs is called as a platform.
- Eg:
  - OS like Windows, Mac, Linux.
  - Runtime environments like JRE.

- Java is called both a programming language and a platform because Java provides:
  - a language to write programs.
  - a runtime env to run them.
  - standard libraries/ APIs to build the application.

## History of Java

- Developed by Sun Microsystems which is now a subsidiary of Oracle.
- Was developed in the year 1995.
- James Gosling is known as Father of Java.

## Applications of Java

- Java is used to develop many kinds of applications, such as:
  - desktop applications
  - web applications
  - enterprise applications
  - mobile applications
  - embedded systems
  - smart cards
  - distributed systems
  - tools and utilities
  - games

## Types of Java applications

- There are mainly 4 types of applications that are created using Java:

### 1. Standalone applications

- Also called desktop application, window-based application.
- Traditional software that needs to be installed on the system and run on a local machine.
- Common technologies:
  - AWT
  - Swing
  - JavaFX
- Examples:
  - calculator
  - music player
  - text editor

### 2. Web applications

- A web application is an application that runs on a web server and is accessed through a browser.
- Java is commonly used on the server side to build the application.
- Common Java web technologies:
  - Servlet
  - JSP
  - Spring
  - JSF
  - Struts
- Examples:
  - E-Commerce sites
  - student portals
  - admin dashboards
  - banking platforms

### 3. Enterprise applications

- Enterprise applications are large-scale applications used by organizations.
- These applications are usually:
  - distributed
  - secure
  - scalable
  - transaction-heavy
  - capable of handling many users

- Examples:
  - banking systems
  - ERP systems
  - hospital management systems
  - airline reservation systems

### 4. Mobile applications

- Java has historically been used for mobile development, especially in older mobile platforms and Android development.
- Examples:
  - Android applications (especially older android development)
  - mobile utility applications
- **Note:** Modern android development often uses Kotlin,but Java is still important and widely supported.

## Java Editions

- Java has different editions for different kinds of development.

### 1. Java SE (Java Standard Edition)

- Also called Core Java.
- It includes the fundamental topics of Java such as:
  - variables and data types,
  - operators
  - control statements
  - OOP
  - exception handling
  - multi-threading
  - collection framework
  - file handling
  - JDBC
- It is used as the foundation for most Java development.

### 2. Java EE / Jakarta EE

- Previously called Java EE (Java Enterprise Edition).
- Used for building:
  - web applications
  - enterprise applications
  - distributed systems

- It is built on-top of Java SE.
- Common enterprise / web technologies include:
  - servlet
  - JSP
  - web services
  - enterprise APIs

- **Note:** Java EE is now known as Jakarta EE.

### 3. Java ME (Java Micro Edition)

- Used for small devices and embedded systems with limited resources.
- Examples:
  - embedded devices
  - older mobile devices
  - small electronic systems

### 4. Java FX

- JavaFX is used to build rich desktop GUI applications.
- It is mainly used for:
  - desktop user interfaces
  - graphical applications
  - visual components and media-rich apps

## Features of Java

### 1. Simple

- Java is considered simple because:
  - its syntax is easier than many older system languages
  - it removes several complex / error-prone features from C/C++
  - it provides automatic memory management

- Java removed or restricted features like:
  - explicit pointer manipulation
  - multiple inheritance of classes
  - manual memory deallocation
  - operator overloading for user-defined classes

**Note:** Java is not “simple” in every advanced area, but it is simpler to learn and use than languages like C++ for many developers.

### 2. Strongly object-oriented

- Java is built heavily around classes and objects.
- OOP helps in:
  - organizing code
  - reusability
  - maintainability
  - modular design
  - scalability

- Java supports key OOP concepts such as:
  - classes and objects
  - encapsulation
  - inheritance
  - polymorphism
  - abstraction

- Java is strongly object-oriented, but not purely object-oriented, because primitive types exist.

### 3. Platform Independent

- Java code can run on multiple operating systems because the compiler generates bytecode, and bytecode runs on the JVM.

### 4. Secured

- Java is known for strong security features.
- Reasons include:
  - no direct pointer manipulation like C/C++
  - bytecode verification
  - execution inside JVM
  - class loading and runtime checks
  - strong type checking

- Java security is one reason it became popular for networked and enterprise application.

### 5. Robust

- Robust means strong, reliable, and less prone to crashes caused by common programming mistakes.
- Java is robust because of:
  - strong type checking
  - exception handling
  - automatic garbage collection
  - no explicit pointer arithmetic
  - compile time and runtime checks
  - memory management through JVM

### 6. Architecture-neutral

- Java is architecture-neutral because Java bytecode is not tied to a specific processor architecture.
- Also, Java defines fixed sizes for primitive data types, such as:
  - `int` = 4 bytes
  - `char` = 2 bytes
  - `long` = 8 bytes

- This avoids many machine-dependent implementation issues seen in some lower-level languages.

### 7. Portable

- Java is portable because Java programs can be moved across systems with minimal changes.
- This portability comes from:
  - bytecode
  - JVM support across platforms
  - fixed primitive sizes
  - standard libraries

### 8. High Performance

- Java is generally faster than purely interpreted languages because of:
  - bytecode execution through JVM
  - JIT compilation
  - runtime optimizations

- However, Java can still be slower than C/C++ in some scenarios because C/C++ compiles directly to native machine code and can provide lower-level control.

### 9. Distributed

- Java supports distributed applications through networking libraries, remote communication mechanisms, and enterprise technologies.
- This makes Java suitable for:
  - client-server applications
  - distributed systems
  - web and enterprise backends

### 10. Multi-threaded

- Java supports multithreading, which allows multiple threads to run concurrently within a program.
- Benefits:
  - better CPU utilization
  - handling multiple tasks together
  - responsive applications

- Threads share the same process memory, which is why thread coordination becomes important.

### 11. Dynamic

- Java supports dynamic class loading, which means classes can be loaded at runtime when needed.
- Java also supports native methods to interact with code written in other languages such as C/C++ when necessary.

## Interview questions

- Why is Java platform independent?
- If Java is platform independent, why do we need a separate JVM for each OS?
- Is Java compiled or interpreted?
- Why is Java slower than C++ in some scenarios?
- What makes Java robust?
- Why is Java not considered a pure object-oriented language?
