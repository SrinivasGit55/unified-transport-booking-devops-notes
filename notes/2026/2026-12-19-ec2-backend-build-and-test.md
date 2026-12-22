# EC2 Backend Setup and Unit-Test Troubleshooting — 19 December 2026

**Source:** `Unified_Transport_Booking_Applica-11.txt`

This checkpoint records the application checkout, Python editable installation, the missing Maven MySQL dependency version, Surefire test-discovery troubleshooting, and final unit-test results. Infrastructure addresses and hostnames are omitted.

---

# Unified Transport Booking Application
## EC2 Setup, Python Configuration, Java Build and Testing – Operations Notes

**Date:** 19 December 2026<br>
**EC2 Host:** Ubuntu 26.04.1 LTS<br>
**Project:** unified-transport-booking-application<br>
**GitHub Repository:** https://github.com/SrinivasGit55/unified-transport-booking-application.git

---

# 1. Project Location

The project was cloned from GitHub into:

```bash
/home/ubuntu/unified-transport-booking-application
```

The existing older project directory was preserved:

```bash
/home/ubuntu/unified-transport-booking
```

The new project contains:

- Java Bus Booking backend
- Python Train Booking backend
- HTML/CSS/JavaScript frontend
- React frontend
- MySQL database scripts
- PostgreSQL database scripts
- NGINX API Gateway configuration
- Documentation and testing directories

# 2. Checked EC2 Disk Space

Command executed:

```bash
df -h /
```

Disk information before dependency installation:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       6.7G  5.0G  1.7G  75% /
```

After Python dependency installation:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       6.7G  5.0G  1.6G  76% /
```

**Observation:** The EC2 instance has limited available disk space. Check disk usage before installing additional tools.

# 3. Verified Installed Tools

The following tools were checked:

| Tool | Installed Version |
|---|---|
| Git | 2.53.0 |
| Java | OpenJDK 1.8.0_514 |
| Maven | 3.9.12 |
| Python | 3.14.4 |

Python's system installation did not have pip available initially.

Command:

```bash
python3 -m pip --version
```

Output:

```text
/usr/bin/python3: No module named pip
```

Instead of modifying system Python, we used a Python virtual environment.

# 4. Python Backend – Virtual Environment Setup

Python backend location:

```bash
backend/train-booking-python
```

## Step 1: Verified virtual environment support

```bash
python3 -m venv --help
```

The help output confirmed that the venv module was available.

## Step 2: Created the virtual environment

From the project root:

```bash
python3 -m venv backend/train-booking-python/venv
```

This created an isolated Python environment for the Train Booking application.

## Step 3: Activated the virtual environment

```bash
source backend/train-booking-python/venv/bin/activate
```

The terminal prompt displayed:

```text
(venv)
```

This confirmed that the virtual environment was activated.

## Step 4: Checked Python version

```bash
python --version
```

Output:

```text
Python 3.14.4
```

## Step 5: Checked pip version

```bash
python -m pip --version
```

Output:

```text
pip 25.1.1
```

Pip was available inside the virtual environment.

# 5. Python Backend – Dependency Installation

Inspected the project's `pyproject.toml` file.

Important configuration:

```toml
[project]
name = "train-booking"
version = "1.0.0"
requires-python = ">=3.12"

dependencies = [
  "Flask>=3.0,<4.0",
  "Flask-SQLAlchemy>=3.1,<4.0",
  "psycopg[binary]>=3.2,<4.0"
]

[project.optional-dependencies]
dev = ["pytest>=8.0,<10.0"]
```

## Installed project dependencies

Executed:

```bash
python -m pip install -e "./backend/train-booking-python[dev]"
```

The installation completed successfully.

Installed packages included:

- Flask 3.1.3
- Flask-SQLAlchemy 3.1.1
- psycopg 3.3.10
- psycopg-binary 3.3.10
- pytest 9.2.0
- SQLAlchemy 2.1.10
- train-booking 1.0.0

The `-e` option installs the project in editable mode.

The `[dev]` option also installs development dependencies such as pytest.

# 6. Python Backend – Test Execution

Verified pytest:

```bash
python -m pytest --version
```

Output:

```text
pytest 9.2.0
```

Executed Python tests from the project root:

```bash
python -m pytest
```

Result:

```text
collected 9 items

backend/train-booking-python/tests/test_api.py ......... [100%]

9 passed in 0.20s
```

**Python testing result: 9 tests passed, 0 failures.**

# 7. Java Backend – Maven Project Inspection

Java backend location:

```bash
backend/bus-booking-java
```

Inspected:

```bash
cat pom.xml
```

Important project configuration:

- Java 8
- Spring Boot 2.7.18
- Spring Web
- Spring JDBC
- MySQL Connector
- Spring Boot Starter Test
- Maven Compiler Plugin

# 8. Java Backend – MySQL Dependency Issue

Initially, the MySQL dependency was configured as:

```xml
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <scope>runtime</scope>
</dependency>
```

Executed:

```bash
mvn clean test
```

Maven reported:

```text
'dependencies.dependency.version' for
mysql:mysql-connector-java:jar is missing.
```

## Resolution

Added an explicit version:

```xml
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.33</version>
    <scope>runtime</scope>
</dependency>
```

This resolved the missing dependency version configuration.

# 9. Java Backend – Initial Maven Build

Executed:

```bash
mvn clean test
```

The build succeeded, but the output showed:

```text
Tests run: 0
BUILD SUCCESS
```

**Important:** A successful Maven build does not necessarily mean that tests were executed.

We needed to investigate why Maven was not detecting the existing test cases.

# 10. Java Backend – Investigated Test Files

Executed:

```bash
find src/test -type f
```

Found:

```text
src/test/java/com/transport/bus/BusBookingServiceTest.java
```

Inspected the test class.

It contained four JUnit 5 test methods:

1. `createsBookingForValidJourney()`
2. `rejectsBlankSource()`
3. `rejectsSameSourceAndDestination()`
4. `rejectsInvalidSeatCount()`

The tests use:

- JUnit 5
- Mockito
- JdbcTemplate mocking
- JUnit assertions

# 11. Java Backend – Maven Surefire Configuration

We investigated the Maven Surefire Plugin configuration.

Command:

```bash
grep -n -A 8 -B 3 "maven-surefire-plugin" pom.xml
```

There was no existing Surefire plugin configuration.

## Resolution

Added the following plugin inside the `<build><plugins>` section of `pom.xml`:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>2.22.2</version>
</plugin>
```

This configured Maven Surefire to execute the Java unit tests.

# 12. Java Backend – Final Test Execution

After updating the Maven configuration, executed:

```bash
mvn clean test
```

Final output:

```text
-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running com.transport.bus.BusBookingServiceTest

Tests run: 4, Failures: 0, Errors: 0, Skipped: 0

Results:

Tests run: 4, Failures: 0, Errors: 0, Skipped: 0

BUILD SUCCESS
```

**Java testing result: 4 tests passed, 0 failures.**

The Maven build and test execution completed successfully.

# 13. Final Testing Summary

| Application | Testing Tool | Tests Executed | Passed | Failed | Result |
|---|---|---:|---:|---:|---|
| Train Booking – Python | pytest 9.2.0 | 9 | 9 | 0 | SUCCESS |
| Bus Booking – Java | Maven Surefire / JUnit 5 | 4 | 4 | 0 | SUCCESS |
| **Total** | | **13** | **13** | **0** | **SUCCESS** |

Both backend unit test suites have now executed successfully.

# 14. Important Concepts Practised

During this session, we practised the following DevOps and development concepts:

1. Checking installed software versions on Ubuntu.
2. Checking EC2 disk space.
3. Understanding why system Python may not include pip.
4. Creating Python virtual environments.
5. Activating and using virtual environments.
6. Installing Python dependencies using pip.
7. Understanding `pyproject.toml`.
8. Installing Python projects in editable mode.
9. Installing development dependencies.
10. Executing pytest test cases.
11. Understanding Maven `pom.xml`.
12. Troubleshooting missing Maven dependency versions.
13. Understanding Maven Surefire.
14. Identifying why Maven can report BUILD SUCCESS with zero tests.
15. Configuring JUnit 5 test execution.
16. Running Java unit tests through Maven.
17. Validating test results using the Maven output.

# 15. Current Project Status

| Activity | Status |
|---|---|
| GitHub repository created and source pushed | Completed |
| EC2 connection | Completed |
| Git clone on EC2 | Completed |
| Git verification | Completed |
| Java version check | Completed |
| Maven version check | Completed |
| Python version check | Completed |
| Python virtual environment | Completed |
| Python dependencies | Installed |
| Python unit tests | 9/9 passed |
| Java MySQL dependency correction | Completed |
| Maven Surefire configuration | Completed |
| Java unit tests | 4/4 passed |

## Overall Status

**Both Java and Python backend unit test suites are passing on the EC2 Ubuntu instance.**

Note: These results validate the current unit tests. Database connectivity, full application startup, API integration, and frontend integration have not yet been verified in this session.

# 16. Next Suggested Learning Stage

The next logical step is to validate the Java and Python applications beyond unit testing.

Suggested sequence:

1. Review the Java application configuration.
2. Review the Python application configuration.
3. Check the database initialization scripts.
4. Prepare MySQL and PostgreSQL.
5. Configure database connection settings.
6. Start the Python application and verify its API.
7. Start the Java application and verify its API.
8. Test the APIs using curl.
9. Later, proceed to Docker and Docker Compose.

**Learning rule:** Continue one command at a time. Execute a command, inspect the actual output, understand the result, and then proceed to the next command.
