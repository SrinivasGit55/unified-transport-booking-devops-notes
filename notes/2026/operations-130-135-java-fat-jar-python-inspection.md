# Java Fat JAR and Python Project Inspection — Operations 130–135

**Recorded date:** Not explicitly stated in the exports.<br>
**Sources:** `Unified_Transport_Booking-6.txt` and `Unified_Transport_Booking-7.txt`

Repeated accounts of operations 130–132 are consolidated here. The earlier Java 8 bytecode mismatch and its environment diagnosis are preserved alongside the later verified Java 21 rebuild and Fat JAR results.

---

## Operation 130 — Java Version and Bytecode Verification

### Objective
Verify that Maven compiles the application using the intended Java version.

### Problem identified
Although the Java 21 Maven profile was selected earlier, the compiled application had:

```text
major version: 52
```

This represents Java 8 bytecode, not Java 21.

### Root cause
The terminal was using Java 8 instead of Java 21.

### Solution

Set Java 21 as the active JDK:

```bash
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```

Verify the active Java version:

```bash
java -version
javac -version
mvn -version
```

Verify the Maven profile:

```bash
mvn -Pjava21 help:active-profiles
```

Verify the compiler release:

```bash
mvn -Pjava21 help:evaluate \
-Dexpression=maven.compiler.release \
-q -DforceStdout
```

Expected output:

```text
21
```

Rebuild the project:

```bash
mvn -Pjava21 clean package
```

### Important concept: Java bytecode versions

| Java version | Major version |
|---|---:|
| Java 8 | 52 |
| Java 11 | 55 |
| Java 17 | 61 |
| Java 21 | 65 |

Inspect compiled bytecode:

```bash
javap -verbose -classpath target/classes \
com.transport.bus.BusApplication | grep "major version"
```

Expected:

```text
major version: 65
```

**Learning:** Selecting a Maven Java profile does not automatically switch the JDK used to run Maven. The active JDK and Maven compiler configuration must both be correct.

---

## Operation 131 — Maven Dependencies and Executable JAR vs Fat JAR

### Objective
Understand Maven dependencies and the difference between a normal executable JAR and a Fat JAR.

### 1. Understand Maven dependencies

A dependency is an external library required by an application.

Example: JUnit is used for testing.

```xml
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>${junit.version}</version>
    <scope>test</scope>
</dependency>
```

### 2. Dependency scopes

| Scope | Purpose |
|---|---|
| compile | Required during compilation and runtime |
| provided | Required for compilation but supplied by the runtime environment |
| runtime | Required when running the application |
| test | Required only during testing |
| system | Uses a locally specified JAR; generally avoid it |

If no scope is specified, Maven uses `compile` by default.

### 3. Direct and transitive dependencies

**Direct dependency:** A library explicitly added to your `pom.xml`.

**Transitive dependency:** A library required by another dependency and automatically downloaded by Maven.

Example:

```text
junit:junit:4.13.2:test
    └── org.hamcrest:hamcrest-core:1.3:test
```

Hamcrest is a transitive dependency of JUnit.

### 4. Inspect the dependency tree

Command:

```bash
mvn -Pjava21 dependency:tree
```

Earlier output:

```text
com.transport:bus-booking:jar:1.0.0
+- junit:junit:jar:4.13.2:test
|  \- org.hamcrest:hamcrest-core:jar:1.3:test
\- org.apache.commons:commons-lang3:jar:3.17.0:compile
```

This shows which libraries Maven uses and how they are connected.

### 5. Normal executable JAR

A normal JAR contains your compiled application classes and project resources.

It does not automatically include external dependency classes.

We configured the Maven JAR Plugin to specify the application's entry point:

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

The `Main-Class` entry tells Java which class contains the application's main method.

### 6. Fat JAR

A Fat JAR, also called an Uber JAR, contains:

- Application classes
- Required external dependency classes
- Application resources
- A manifest specifying the main class

This makes it possible to run the application without separately providing its dependency JARs.

### 7. Maven Shade Plugin

We learned that the Maven Shade Plugin can package application dependencies into one JAR.

The Spring Boot Maven Plugin is another approach commonly used for Spring Boot applications.

---

## Operation 132 — Add Dependency and Create a Fat JAR

### Objective

Add an external Java library, use it in the application, test the updated code, and package everything into an executable Fat JAR.

### Step 1: Add Apache Commons Lang

Added this dependency to `pom.xml`:

```xml
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>3.17.0</version>
</dependency>
```

Because no scope was specified, Maven uses the default `compile` scope.

### Step 2: Use the external library

Updated `BusService.java`:

```java
package com.transport.bus;

import org.apache.commons.lang3.StringUtils;

public class BusService {

    public String bookTicket(String source, String destination) {

        if (StringUtils.isBlank(source) ||
            StringUtils.isBlank(destination)) {

            return "Invalid journey details";
        }

        return "Bus ticket booked successfully";
    }
}
```

**Important:** `StringUtils.isBlank()` checks whether a string is null, empty, or contains only whitespace.

Examples:

| Input | isBlank() |
|---|---|
| `null` | true |
| `""` | true |
| `"   "` | true |
| `"Vijayawada"` | false |

### Step 3: Add a unit test

Added a test for whitespace-only input:

```java
@Test
public void testWhitespaceSource() {
    String result = service.bookTicket("   ", "Hyderabad");
    assertEquals("Invalid journey details", result);
}
```

Executed:

```bash
mvn -Pjava21 clean test
```

Result:

```text
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

All five unit tests passed.

### Step 4: Configure Maven Shade Plugin

Added the following plugin under `build/plugins`:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.6.0</version>

    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>

            <configuration>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>com.transport.bus.BusApplication</mainClass>
                    </transformer>
                </transformers>
            </configuration>

        </execution>
    </executions>
</plugin>
```

**How it works:**

- `phase`: Runs the Shade Plugin during Maven's `package` phase.
- `goal`: Executes the Shade Plugin's packaging operation.
- `ManifestResourceTransformer`: Configures the manifest in the shaded JAR.
- `mainClass`: Identifies the application's entry point.

### Step 5: Validate and package

Validate the Maven configuration:

```bash
mvn -Pjava21 validate
```

Build the application:

```bash
mvn -Pjava21 clean package
```

Result:

```text
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0

Including org.apache.commons:commons-lang3:jar:3.17.0 in the shaded jar.

Replacing original artifact with shaded artifact.

BUILD SUCCESS
```

Maven successfully created the Fat JAR and replaced the main artifact with the shaded version.

### Step 6: Verify Fat JAR contents

Command:

```bash
jar tf target/bus-booking-1.0.0.jar | grep -E 'com/transport/bus|org/apache/commons/lang3/StringUtils.class'
```

Output:

```text
com/transport/bus/
com/transport/bus/BusApplication.class
com/transport/bus/BusService.class
org/apache/commons/lang3/StringUtils.class
```

This confirms that the Fat JAR contains:

1. Our application classes.
2. The external Apache Commons Lang library.

### Step 7: Run the Fat JAR

Command:

```bash
java -jar target/bus-booking-1.0.0.jar
```

Output:

```text
Bus ticket booked successfully
```

The application successfully ran using the Fat JAR.

### Step 8: Final Java 21 bytecode verification

First, the earlier bytecode inspection showed Java 8 major version 52.

We identified that the terminal was using Java 8, switched to Java 21, and rebuilt the application.

After rebuilding, executed:

**Verify compiled application classes:**

```bash
javap -verbose -classpath target/classes \
com.transport.bus.BusApplication | grep "major version"
```

Output:

```text
major version: 65
```

**Verify classes inside the Fat JAR:**

```bash
javap -verbose -classpath target/bus-booking-1.0.0.jar \
com.transport.bus.BusApplication | grep "major version"
```

Output:

```text
major version: 65
```

Both results confirm Java 21 bytecode.

---

## Final Project Status After Operation 132

| Item | Status |
|---|---|
| Java 21 environment | Verified |
| Maven Java 21 profile | Configured |
| Maven dependency management | Practiced |
| Apache Commons Lang dependency | Added |
| StringUtils integration | Completed |
| Unit tests | 5 passed |
| Maven JAR Plugin | Configured |
| Maven Shade Plugin | Configured |
| Fat JAR packaging | Successful |
| External dependency inside Fat JAR | Verified |
| Executable Fat JAR | Successfully executed |
| Java 21 bytecode | Verified (major version 65) |

### Important commands learned

```bash
# Check Java versions
java -version
javac -version
mvn -version

# Inspect Maven dependencies
mvn -Pjava21 dependency:tree

# Run unit tests
mvn -Pjava21 clean test

# Build the application
mvn -Pjava21 clean package

# Inspect JAR contents
jar tf target/bus-booking-1.0.0.jar

# Run executable Fat JAR
java -jar target/bus-booking-1.0.0.jar

# Verify Java bytecode version
javap -verbose -classpath target/bus-booking-1.0.0.jar \
com.transport.bus.BusApplication | grep "major version"
```

### Key DevOps learning

We have now practiced a basic Java application build process:

1. Manage external dependencies using Maven.
2. Write and execute unit tests.
3. Configure Maven build plugins.
4. Package application code and dependencies into a Fat JAR.
5. Verify the generated artifact.
6. Execute the application from the packaged artifact.
7. Confirm the Java bytecode version.

This is an important foundation for the next stages: building Docker images, integrating Maven into Jenkins CI/CD, and deploying the application to AWS.

---

### Operation 133 — Understanding the Maven build lifecycle

**Objective:** Practise Maven's `package` and `verify` lifecycle phases.

**Commands executed:**

```bash
mvn -Pjava21 clean package
```

```bash
mvn -Pjava21 clean verify
```

**Actual results:**
- Both Maven builds completed successfully.
- Five tests passed.
- No test failures or errors.
- Maven created the shaded Fat JAR.
- Java bytecode verification returned major version `65`.

**Learning:**

Maven lifecycle phases:

| Phase | Purpose |
|---|---|
| `clean` | Removes previous build output, normally the `target` directory. |
| `compile` | Compiles application source code. |
| `test` | Runs unit tests. |
| `package` | Packages the compiled application into an artifact such as a JAR. |
| `verify` | Runs checks to verify that the package meets the project's requirements. |
| `install` | Places the built artifact in the local Maven repository. |

**Important:** Later lifecycle phases automatically execute the earlier required phases.

**Status:** Completed.

---

### Operation 134 — Understanding Maven's local repository and `install`

**Objective:** Install the Java application artifact into the local Maven repository.

**Command executed:**

```bash
mvn -Pjava21 clean install
```

**Actual result:**

Maven successfully installed the artifact under:

```text
/home/ubuntu/.m2/repository/com/transport/bus-booking/1.0.0/
```

The directory contained:

```text
_remote.repositories
bus-booking-1.0.0.jar
bus-booking-1.0.0.pom
```

The JAR size was approximately 661 KB.

**Verification command:**

```bash
jar tf ~/.m2/repository/com/transport/bus-booking/1.0.0/bus-booking-1.0.0.jar | grep -E 'BusApplication.class|StringUtils.class'
```

**Actual result:**

```text
com/transport/bus/BusApplication.class
org/apache/commons/lang3/RandomStringUtils.class
org/apache/commons/lang3/StringUtils.class
```

**Learning:**
- Maven's local repository is normally located at `~/.m2/repository`.
- `mvn install` installs the built artifact and its POM into that local repository.
- Other local Maven projects can use an installed artifact as a dependency.
- A Fat JAR can include application classes and required dependency classes.

**Status:** Completed.

---

### Operation 135 — Inspecting the Python Train Booking project

**Objective:** Inspect the existing Python project before creating application code.

**Project location:**

```text
~/unified-transport-booking/train-booking-python
```

**Project structure:**

```text
train-booking-python/
├── src/
│   └── train_booking/
└── tests/
```

**Commands executed:**

```bash
find . -print | sort
```

```bash
find . -type f -name '.*' -o -type f
```

```bash
ls -la src/
ls -la tests/
```

**Actual findings:**
- `src/train_booking/` exists but contains no files.
- `tests/` exists but contains no files.
- No hidden files or other source files were found.

**Learning:**
- `src/` will hold the Python application source code.
- `src/train_booking/` is intended to hold the Train Booking application package.
- `tests/` will hold automated tests.
- We should inspect the existing environment and then build the application in this structure.

**Status:** Inspection completed. Application implementation is pending.

---

## Current project status

| Project component | Status |
|---|---|
| Java Bus Booking application | Code completed |
| Java Maven build and Fat JAR | Verified |
| Java unit tests | Five passing |
| Python Train Booking application | Not yet implemented |
| Frontend | Exists; inspection pending |
| GitHub | Pending |
| DevOps tools practice | Pending |

## Agreed learning sequence

1. Complete the Python Train Booking application.
2. Inspect and prepare the frontend project.
3. Push the project folders to GitHub.
4. Continue practical DevOps tools and deployment exercises.

**Current stopping point:** Python project inspection is complete. Next, check the Python environment before creating the application.



# Unified Transport Booking Platform
