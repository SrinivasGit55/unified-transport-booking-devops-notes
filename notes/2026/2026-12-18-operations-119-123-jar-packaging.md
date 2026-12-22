**Source export:** `Unified_Transport_Booking-4.txt`<br>
**Recorded date:** 18 December 2026, based on the terminal timestamps in the source export.

---

# Unified Transport Booking-4
## Java Bus Booking Microservice — Operations 119–123

**Project directory:** `~/unified-transport-booking/bus-booking-java`

**Environment:**
- Cloud: AWS EC2
- OS: Ubuntu 26.04.1 LTS
- Build tool: Apache Maven 3.9.12
- Application: Java Bus Booking Microservice
- Artifact: `bus-booking-1.0.0.jar`

---

# Operation 119 — Test Java 11 Maven Profile

### Objective
Verify that the Java application can be compiled and tested using the Java 11 Maven profile.

### Step 1: Configure Java 11 environment

Commands:

```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```

Explanation:

- `JAVA_HOME` specifies the JDK installation Maven should use.
- `PATH` ensures the Java 11 executables are found before other Java installations.

### Step 2: Verify Java and Maven

```bash
echo $JAVA_HOME
java -version
javac -version
mvn -version
```

Actual results:

- JAVA_HOME: `/usr/lib/jvm/java-11-openjdk-amd64`
- Java: `11.0.33.1`
- Javac: `11.0.33.1`
- Maven: `3.9.12`, running on Java 11.

### Step 3: Execute Java 11 Maven profile

```bash
mvn -Pjava11 clean test
```

Explanation:

- `mvn`: Executes Maven.
- `-Pjava11`: Activates the Java 11 Maven profile.
- `clean`: Removes previous build output from `target`.
- `test`: Compiles the application and executes unit tests.

Actual compilation output:

```text
Compiling 1 source file with javac [debug release 11]
```

Actual test result:

```text
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0

BUILD SUCCESS
```

### Step 4: Verify compiled bytecode

```bash
javap -verbose target/classes/com/transport/bus/BusService.class | grep "major version"
```

Actual output:

```text
major version: 55
```

### Learning

Java 11 corresponds to class-file major version 55.

The `javap` command allows us to inspect compiled Java class files and verify their bytecode version.

**Result: SUCCESS**

---

# Additional Validation — Java 17 and Java 21

After Java 11 testing, we also tested the remaining Maven profiles.

### Java 17

Configure Java 17:

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```

Execute:

```bash
mvn -Pjava17 clean test
```

Actual compilation output:

```text
Compiling 1 source file with javac [debug release 17]
```

Test result:

```text
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0

BUILD SUCCESS
```

Verify bytecode:

```bash
javap -verbose target/classes/com/transport/bus/BusService.class | grep "major version"
```

Actual output:

```text
major version: 61
```

**Result: SUCCESS**

### Java 21

Configure Java 21:

```bash
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```

Execute:

```bash
mvn -Pjava21 clean test
```

Actual compilation output:

```text
Compiling 1 source file with javac [debug release 21]
```

Test result:

```text
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0

BUILD SUCCESS
```

Verify bytecode:

```bash
javap -verbose target/classes/com/transport/bus/BusService.class | grep "major version"
```

Actual output:

```text
major version: 65
```

**Result: SUCCESS**

### Java compatibility testing summary

| Java target | Maven profile | Tests passed | Bytecode version |
|---|---|---:|---:|
| Java 8 | java8 | 4/4 | 52 |
| Java 11 | java11 | 4/4 | 55 |
| Java 17 | java17 | 4/4 | 61 |
| Java 21 | java21 | 4/4 | 65 |

**Important learning:**

There are two separate concepts:

1. Maven runtime Java version — the JDK used to execute Maven.
2. Application compilation target — the Java version targeted by the Maven compiler profile.

For example, Maven can run using JDK 21 while compiling the application for Java 11 by activating the `java11` profile, provided the build configuration supports it.

---

# Operation 120 — Verify Java 21 Environment

### Objective
Confirm that the terminal, Java compiler, and Maven are using Java 21.

Commands:

```bash
echo "$JAVA_HOME"
java -version
javac -version
mvn -version
```

Actual output:

```text
/usr/lib/jvm/java-21-openjdk-amd64

openjdk version "21.0.13.1"

javac 21.0.13.1

Apache Maven 3.9.12

Java version: 21.0.13.1
runtime: /usr/lib/jvm/java-21-openjdk-amd64
```

### Learning

All Java-related commands and Maven are now using Java 21.

This verifies the active JDK environment before packaging the application.

**Result: SUCCESS**

---

# Operation 121 — Package the Java Application

### Objective
Create a distributable JAR artifact for the Bus Booking Java microservice.

Command provided:

```bash
mvn -Pjava21 clean package
```

### Command explanation

- `mvn`: Executes Maven.
- `-Pjava21`: Activates the Java 21 profile.
- `clean`: Removes previous build output.
- `package`: Executes the preceding Maven build phases and packages the compiled application into a JAR.

### Expected artifact

```text
target/bus-booking-1.0.0.jar
```

### Step 2: Verify the JAR file

Command:

```bash
ls -lh target/bus-booking-1.0.0.jar
```

Actual output:

```text
-rw-rw-r-- 1 ubuntu ubuntu 2.5K Dec 18 12:10 target/bus-booking-1.0.0.jar
```

### Output explanation

- `-rw-rw-r--`: File permissions.
- `ubuntu`: File owner.
- `ubuntu`: File group.
- `2.5K`: File size.
- `bus-booking-1.0.0.jar`: Generated artifact.

The JAR file exists at the expected location.

**Result: JAR existence VERIFIED.**

Note: The complete Maven package command output was not captured in the shared terminal output. The artifact's existence was verified separately.

---

# Operation 122 — Inspect JAR Contents

### Objective
Inspect the generated JAR file and verify that it contains the compiled Java application class and Maven metadata.

Command:

```bash
jar tf target/bus-booking-1.0.0.jar
```

### Command explanation

- `jar`: Java archive utility.
- `t`: Lists the archive contents.
- `f`: Specifies the archive filename.

### Actual output

```text
META-INF/MANIFEST.MF
META-INF/
com/
com/transport/
com/transport/bus/
META-INF/maven/
META-INF/maven/com.transport/
META-INF/maven/com.transport/bus-booking/
com/transport/bus/BusService.class
META-INF/maven/com.transport/bus-booking/pom.properties
META-INF/maven/com.transport/bus-booking/pom.xml
```

### Understanding the JAR structure

| File/directory | Purpose |
|---|---|
| META-INF/ | Stores archive metadata. |
| MANIFEST.MF | Contains JAR manifest information. |
| com/transport/bus/ | Java package directory structure. |
| BusService.class | Compiled Java application class. |
| pom.properties | Maven project and artifact metadata. |
| pom.xml | Maven project configuration included in the JAR. |

### Learning

The Java application follows this process:

```text
BusService.java
       |
       v
Java Compiler (javac)
       |
       v
BusService.class
       |
       v
Maven Packaging
       |
       v
bus-booking-1.0.0.jar
```

A JAR is a ZIP-based archive that stores compiled Java classes and other resources.

**Important:** A regular JAR is not necessarily executable using `java -jar`. It needs a suitable application entry point and a `Main-Class` manifest attribute, or an appropriate framework launcher.

**Result: SUCCESS**

---

# Operation 123 — Inspect the JAR Manifest

### Objective
Inspect the JAR manifest to understand its metadata and check whether the JAR declares a `Main-Class` entry.

### Initial command

```bash
unzip -p target/bus-booking-1.0.0.jar META-INF/MANIFEST.MF
```

### Actual result

```text
Command 'unzip' not found, but can be installed with:
sudo apt install unzip
```

### Root cause

The Ubuntu EC2 instance does not currently have the `unzip` utility installed.

This is a missing utility issue, not evidence of a problem with the JAR file.

### Alternative approach using Java

Instead of installing another Linux utility, we can use Java's built-in JAR utility.

First, extract the manifest:

```bash
jar xf target/bus-booking-1.0.0.jar META-INF/MANIFEST.MF
```

Then display its contents:

```bash
cat META-INF/MANIFEST.MF
```

### Command explanation

- `jar`: Java archive utility.
- `x`: Extracts files from an archive.
- `f`: Specifies the archive filename.
- `META-INF/MANIFEST.MF`: The specific file to extract.
- `cat`: Displays the file contents.

### What we want to inspect

Example manifest:

```text
Manifest-Version: 1.0
Created-By: ...
```

We will also check whether the following attribute exists:

```text
Main-Class: com.transport.bus.SomeMainClass
```

The actual value, if present, must match the application's real entry-point class.

### Cleanup

After inspecting the manifest, remove the extracted metadata directory:

```bash
rm -rf META-INF
```

Run this cleanup only after inspecting the manifest.

**Result: PENDING — Alternative extraction and manifest inspection have not yet been verified.**

---

# Key Learning Summary — Operations 119–123

By completing these operations, we have learned:

1. How to switch between different installed JDK versions using `JAVA_HOME` and `PATH`.
2. How to execute Maven builds using different Java profiles.
3. How to verify Java bytecode compatibility using `javap`.
4. How Maven's `package` phase generates a JAR artifact.
5. How to inspect JAR contents using `jar tf`.
6. How a JAR stores compiled Java classes and Maven metadata.
7. How to inspect a JAR manifest.
8. How to troubleshoot a missing Linux utility and use an alternative Java command.

### Connection to a real-world DevOps pipeline

```text
Developer writes Java code
          |
          v
       Git Push
          |
          v
    Jenkins Pipeline
          |
          v
     Maven Build
          |
          v
      Unit Tests
          |
          v
    Maven Package
          |
          v
     JAR Artifact
          |
          v
  Artifact Storage
          |
          v
 Application Deployment
```

The JAR generated in this exercise is the kind of build artifact that a CI/CD pipeline can store and pass to a deployment stage.

---

**Current stopping point:** Operation 123 — Manifest inspection. The alternative extraction commands still need to be executed and their output verified.
