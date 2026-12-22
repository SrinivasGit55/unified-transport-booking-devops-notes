# Unified Transport Booking -1
## Command History – Operations 12 to 69

**Date:** 18 December 2026<br>
**Operating System:** Ubuntu 26.04.1 LTS<br>
**Cloud Platform:** AWS EC2

---

## 1. Project Directory Creation

### Commands

```bash
mkdir unified-transport-booking
cd unified-transport-booking
cat /etc/os-release
```

### What we learned

- `mkdir` creates a directory.
- `cd` changes the current working directory.
- `/etc/os-release` displays Linux distribution information.

**Result:** Created the main project directory and verified the Ubuntu operating system.

---

## 2. Java 8 Installation

### Commands

```bash
apt-cache policy openjdk-8-jdk
sudo apt update && sudo apt install openjdk-8-jdk -y
java -version
javac -version
```

### What we learned

- `apt-cache policy` checks package availability and repository versions.
- `apt update` refreshes package information.
- `apt install` installs software.
- `java -version` verifies the Java runtime.
- `javac -version` verifies the Java compiler.

**Result:** Java 8 installed and verified.

Installed version: `1.8.0_514`

---

## 3. Java 11 Installation

### Commands

```bash
apt-cache policy openjdk-11-jdk
sudo apt install openjdk-11-jdk -y
java -version
javac -version
```

Additional attempts included:

```bash
sudo apt install openjdk-11-jdk -y /
sudo apt install openjdk-11-jdk -y java -version javac -version
sudo apt install openjdk-11-jdk -y | java -version && javac -version
```

### What we learned

- The `openjdk-11-jdk` package installs Java 11 development tools.
- Multiple Java versions can coexist on the same Linux machine.
- Shell operators such as `&&` and `|` have different purposes.

**Important troubleshooting lesson:**

- `&&` runs the next command when the previous command succeeds.
- `|` sends the previous command's output to another command.
- Commands should not be combined incorrectly.

**Result:** Java 11 installed.

Installed version: `11.0.33.1`

---

## 4. Java 17 Installation

### Commands

```bash
sudo apt install openjdk-17-jdk -y
javac -version
java -version
```

**Result:** Java 17 installed and verified.

Installed version: `17.0.21.1`

---

## 5. Java 21 Installation

### Commands

```bash
sudo apt install openjdk-21-jdk -y
java -version
javac -version
```

**Result:** Java 21 installed and verified.

Installed version: `21.0.13.1`

---

## 6. Managing Multiple Java Versions

### Commands

```bash
sudo update-alternatives --list java
sudo update-alternatives --config java
java -version
javac -version
sudo update-alternatives --config javac
```

### What we learned

Ubuntu supports multiple installed Java versions through the `update-alternatives` system.

We learned how to:

1. List installed Java runtime alternatives.
2. Select the active Java runtime.
3. Select the active Java compiler.
4. Verify the selected versions.

**Important:** Java and Javac alternatives can be configured independently. We must verify both.

Our selected versions at the end of this exercise:

```text
java  -> Java 8
javac -> Java 8
```

---

## 7. Understanding JAVA_HOME

### Commands

```bash
echo $JAVA_HOME
readlink -f $(which java)
ls -ld /usr/lib/jvm/java-8-openjdk-amd64
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
echo $JAVA_HOME
$JAVA_HOME/bin/java -version
$JAVA_HOME/bin/javac -version
```

### What we learned

`JAVA_HOME` is an environment variable that points to the Java installation directory.

We verified:

- Which Java executable the system uses.
- Where Java 8 is installed.
- How to configure JAVA_HOME.
- How to execute Java tools using JAVA_HOME.

**Current configuration:**

```bash
JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```

**Important:** We used `export`, which configures JAVA_HOME for the current shell session. It is not yet a permanent configuration.

---

## 8. Maven Installation and Verification

### Commands

```bash
mvn -version
sudo apt install maven
maven -v
mvn -version
```

### What we learned

Maven is a Java build automation and dependency management tool.

It helps us:

- Compile Java source code.
- Download dependencies.
- Execute unit tests.
- Package application artifacts.
- Manage project builds.

**Verified environment:**

| Component | Version |
|---|---|
| Maven | 3.9.12 |
| Java | 1.8.0_514 |
| Maven home | /usr/share/maven |

Maven is successfully running with Java 8.

---

## 9. Creating the Project Structure

### Commands

```bash
pwd
ls -la
```

```bash
mkdir -p frontend bus-booking-java/src/main/java/com/transport/bus bus-booking-java/src/test/java/com/transport/bus train-booking-python/src/train_booking train-booking-python/tests
```

```bash
tree
find . -type d
sudo apt install tree -y
tree
```

### What we learned

- `pwd` displays the current directory.
- `ls -la` displays files, including hidden files.
- `mkdir -p` creates nested directories.
- `find . -type d` lists directories.
- `tree` displays the directory structure visually.

**Created structure:**

```text
unified-transport-booking/
│
├── frontend/
│
├── bus-booking-java/
│   └── src/
│       ├── main/java/com/transport/bus/
│       └── test/java/com/transport/bus/
│
└── train-booking-python/
    ├── src/train_booking/
    └── tests/
```

---

## 10. Creating the Common Frontend

### Commands

```bash
nano frontend/index.html
cat frontend/index.html
vi frontend/index.html
cat frontend/index.html
```

### What we learned

- `nano` is a terminal-based text editor.
- `vi` is another terminal-based text editor.
- `cat` displays file contents.

Created:

`frontend/index.html`

The page contains:

- Unified Transport Booking Platform heading.
- Bus Booking section.
- Train Booking section.
- Buttons for both services.

**Architecture lesson:**

We can use one common HTML frontend with different backend technologies.

Java and Python versions do not require separate HTML files.

---

## 11. Creating the Java Maven Project

### Commands

```bash
cd bus-booking-java
ll
vi pom.xml
cat pom.xml
```

### What we learned

The `pom.xml` file is Maven's project configuration file.

It defines:

- Group ID.
- Artifact ID.
- Version.
- Java source and target versions.
- Dependencies.
- Build plugins.

**Project details:**

| Property | Value |
|---|---|
| Group ID | com.transport |
| Artifact ID | bus-booking |
| Version | 1.0.0 |
| Java source | 1.8 |
| Java target | 1.8 |
| JUnit | 4.13.2 |
| Compiler plugin | 3.13.0 |

---

## 12. Creating the Java Application

### Commands

```bash
vi src/main/java/com/transport/bus/BusService.java
cat src/main/java/com/transport/bus/BusService.java
ll
```

### What we learned

Created the first Java business logic class:

`BusService.java`

The class contains the `bookTicket()` method.

It checks whether the source and destination are valid.

Possible results:

- `Bus ticket booked successfully`
- `Invalid journey details`

This is our first application logic for the bus booking service.

---

## 13. Creating Java Unit Tests

### Commands

```bash
vi src/test/java/com/transport/bus/BusServiceTest.java
cat src/test/java/com/transport/bus/BusServiceTest.java
```

### What we learned

Created the JUnit test class:

`BusServiceTest.java`

Four test cases were implemented:

1. Successful booking.
2. Empty source.
3. Empty destination.
4. Null source.

We learned the purpose of unit testing and how JUnit checks application logic.

---

## 14. Executing the Maven Build and Tests

### Command

```bash
mvn clean test
```

### What happened?

Maven performed the following operations:

1. Cleaned previous build output.
2. Compiled the Java application.
3. Downloaded required Maven dependencies.
4. Compiled the test classes.
5. Executed JUnit tests.
6. Generated test reports.

### Final result

```text
Tests run: 4
Failures: 0
Errors: 0
Skipped: 0

BUILD SUCCESS
```

**Achievement:** Our first Java Maven project compiled successfully, and all four unit tests passed.

---

# Important Commands Learned

| Command | Purpose |
|---|---|
| `mkdir` | Create directory |
| `cd` | Change directory |
| `pwd` | Show current directory |
| `ls -la` | List files |
| `tree` | Display directory structure |
| `find` | Search files and directories |
| `cat` | Display file content |
| `nano` | Edit files |
| `vi` | Edit files |
| `apt-cache policy` | Check package information |
| `apt update` | Refresh package indexes |
| `apt install` | Install packages |
| `java -version` | Check Java runtime |
| `javac -version` | Check Java compiler |
| `update-alternatives` | Manage software alternatives |
| `readlink -f` | Resolve executable path |
| `export` | Set shell environment variables |
| `mvn -version` | Check Maven installation |
| `mvn clean test` | Clean, compile and test Maven project |

---

# Final Progress

**Completed:** Operations 12–69.

Our Java environment is ready, our project structure is created, and our first Maven test execution is successful.

**Next operation:**

```bash
ls -R target/
```

We will inspect the generated build files and then learn Maven packaging and JAR artifact generation.
