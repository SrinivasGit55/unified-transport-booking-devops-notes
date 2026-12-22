# Java Application Packaging — Operations 124–129

**Recorded period:** 18 December 2026, based on the terminal timestamps in the export.<br>
**Source:** `Unified_Transport_Booking-5.txt`

This note keeps the completed account of operations 124–129. The export also contains an earlier checkpoint where operation 129 was still pending; the later account records its successful completion.

---

# Unified Transport Booking Platform – DevOps Practice Notes
## Continuation Notes: Operations 124–130

### Project Environment

- **Cloud:** AWS
- **Server:** Ubuntu 26.04.1 LTS on EC2
- **Project:** Unified Transport Booking Platform
- **Microservice:** Bus Booking – Java
- **Build Tool:** Apache Maven 3.9.12
- **Java versions installed:** 8, 11, 17, 21
- **Maven Compiler Plugin:** 3.13.0
- **Maven JAR Plugin:** 3.4.2
- **JUnit:** 4.13.2

**Project directory:**
```bash
~/unified-transport-booking/bus-booking-java
```

---

## Operation 124 – Understand Java Application Entry Points

### Objective
Understand how a Java application starts execution.

A Java application generally needs an entry-point method:

```java
public static void main(String[] args)
```

The JVM looks for this method when running a standalone Java application.

We have two separate responsibilities in our project:

- `BusService.java` contains the business logic.
- `BusApplication.java` contains the application entry point.

Keeping these responsibilities separate makes the application easier to maintain.

---

## Operation 125 – Create the Java Application Entry Point

### Objective
Create a main class that executes the bus-booking business logic.

**File created:**
```text
src/main/java/com/transport/bus/BusApplication.java
```

**Code:**
```java
package com.transport.bus;

public class BusApplication {

    public static void main(String[] args) {

        BusService busService = new BusService();

        String result = busService.bookTicket("Vijayawada", "Hyderabad");

        System.out.println(result);
    }
}
```

### Explanation

1. `BusApplication` is the main application class.
2. `main()` is the starting point of the application.
3. We create an object of `BusService`.
4. We call the `bookTicket()` method.
5. We print the returned result.

The business logic remains inside `BusService`, rather than being written directly inside the main method.

---

## Operation 126 – Build and Test the Application

### Objective
Compile the Java application and execute its unit tests using Java 21.

### Verify Java Environment

```bash
java -version
javac -version
mvn -version
```

All three tools were verified to use Java 21.

### Build and Test

```bash
mvn -Pjava21 clean test
```

### Result

```text
Compiling 2 source files with javac [debug release 21]
Compiling 1 source file with javac [debug release 21]

Tests run: 4, Failures: 0, Errors: 0, Skipped: 0

BUILD SUCCESS
```

### What We Learned

- `clean` removes previous build output.
- `test` compiles the source and test code, then runs unit tests.
- Maven successfully compiled both application classes.
- All four JUnit tests passed.

---

## Operation 127 – Package the Application

### Objective
Package the compiled Java application into a JAR file.

### Command

```bash
mvn -Pjava21 package
```

### Result

```text
Building jar: .../target/bus-booking-1.0.0.jar

BUILD SUCCESS
```

The generated JAR was verified:

```text
target/bus-booking-1.0.0.jar
```

Its approximate size was 3.1 KB.

### What We Learned

Maven's `package` phase creates a distributable artifact from the compiled application.

The JAR file can be transferred to another compatible environment and executed there.

---

## Operation 128 – Run the Application Using Compiled Classes

### Objective
Run the application without using the JAR file.

### Command

```bash
java -cp target/classes com.transport.bus.BusApplication
```

### Output

```text
Bus ticket booked successfully
```

### Explanation

- `java` starts the JVM.
- `-cp` specifies the classpath.
- `target/classes` contains the compiled Java classes.
- `com.transport.bus.BusApplication` identifies the main class.

This confirms that our compiled application can execute successfully.

---

## Operation 129 – Configure an Executable JAR

### Objective
Configure Maven to generate a JAR file that can be started using:

```bash
java -jar target/bus-booking-1.0.0.jar
```

### Step 1: Update pom.xml

We added the Maven JAR Plugin inside the `<build><plugins>` section.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-jar-plugin</artifactId>
    <version>3.4.2</version>
    <configuration>
        <archive>
            <manifest>
                <mainClass>com.transport.bus.BusApplication</mainClass>
            </manifest>
        </archive>
    </configuration>
</plugin>
```

### Step 2: Validate the Maven Configuration

Run this command from the Java project directory:

```bash
mvn -Pjava21 validate
```

Result:

```text
BUILD SUCCESS
```

**Important:** Maven commands that require a project POM must be executed from the directory containing `pom.xml`.

### Step 3: Package the Application

```bash
mvn -Pjava21 clean package
```

Result:

```text
Building jar: .../target/bus-booking-1.0.0.jar

BUILD SUCCESS
```

### Step 4: Inspect the JAR Manifest

```bash
jar xf target/bus-booking-1.0.0.jar META-INF/MANIFEST.MF
cat META-INF/MANIFEST.MF
```

Output:

```text
Manifest-Version: 1.0
Build-Jdk-Spec: 1.8
Created-By: Maven JAR Plugin 3.4.2
Main-Class: com.transport.bus.BusApplication
```

We confirmed that the JAR manifest contains:

```text
Main-Class: com.transport.bus.BusApplication
```

This tells Java which class contains the application entry point.

Clean up the extracted manifest directory:

```bash
rm -rf META-INF
```

### Step 5: Execute the Executable JAR

```bash
java -jar target/bus-booking-1.0.0.jar
```

Output:

```text
Bus ticket booked successfully
```

**Operation 129 completed successfully.**

### What We Learned

A JAR with a `Main-Class` entry in its manifest can be started using `java -jar`.

However, an executable JAR is not necessarily a fat JAR.

- **Normal JAR:** Contains application classes and resources.
- **Executable JAR:** Contains a manifest identifying the main class.
- **Fat JAR / Uber JAR:** Also packages the application's runtime dependencies.

Our current JAR is executable, but it does not yet package external runtime dependencies.

---
