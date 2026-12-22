# EC2 API Validation, Storage, and MySQL Setup — 19 December 2026

**Source:** `Unified_Transport_Booking_Applica-12.txt`

The export contains an earlier API-validation summary followed by a later, more comprehensive checkpoint. Both are retained in sequence. EC2 addresses/hostnames and test customer names are anonymized. A cleartext practice database password in the source was replaced with a redaction marker; do not reuse it, and rotate it if it was a real or still-active credential.

---

# Unified Transport Booking Application
## EC2 Development and Testing – Progress Notes

**Date:** 19 December 2026<br>
**Environment:** AWS EC2 – Ubuntu 26.04.1 LTS<br>
**Project:** unified-transport-booking-application

---

## 1. Project Overview

We are developing and testing a Unified Transport Booking Application with two backend services:

| Component | Technology | Port |
|---|---|---:|
| Bus Booking | Java, Spring Boot | 8081 |
| Train Booking | Python, Flask | 8082 |
| Bus Database | MySQL | Not configured |
| Train Database | PostgreSQL | Not configured |
| API Gateway | NGINX | Planned |
| Frontend | HTML, CSS, JavaScript | Planned |
| Frontend | React | Planned |

Docker and containerization will be covered in a later learning phase.

## 2. GitHub Operations Completed

GitHub repository:

https://github.com/SrinivasGit55/unified-transport-booking-application.git

Completed operations:

1. Created the local project directory.
2. Initialized the Git repository.
3. Configured Git username and email.
4. Created the initial local commit.
5. Connected the local repository to GitHub.
6. Fetched the remote repository.
7. Merged unrelated Git histories.
8. Resolved the README.md merge conflict.
9. Renamed the branch to `main`.
10. Pushed the project successfully to GitHub.
11. Cloned the repository onto the AWS EC2 instance.

## 3. EC2 Environment

EC2 details:

- Operating System: Ubuntu 26.04.1 LTS
- Private IP: [EC2 private IP redacted]
- Public IP: [EC2 public IP redacted]
- Git: 2.53.0
- Java: OpenJDK 1.8.0_514
- Maven: 3.9.12
- Python: 3.14.4

Project directory:

`/home/ubuntu/unified-transport-booking-application`

Disk space was checked using:

`df -h /`

Available space was approximately 1.6 GB after Python dependency installation.

## 4. Java Bus Booking Backend

Project directory:

`backend/bus-booking-java`

### Operations performed

1. Inspected the Maven `pom.xml`.
2. Checked Java and Maven versions.
3. Corrected the MySQL Connector dependency version.
4. Added Maven Surefire plugin 2.22.2 for JUnit 5 test execution.
5. Executed Java unit tests.
6. Packaged the application.
7. Generated the executable Spring Boot JAR.
8. Inspected the JAR manifest.
9. Started the Spring Boot application.
10. Tested REST endpoints using curl.

### Unit test result

Command:

`mvn clean test`

Result:

- Tests run: 4
- Failures: 0
- Errors: 0
- Skipped: 0
- Build: SUCCESS

### Application packaging

Command:

`mvn package`

Result: BUILD SUCCESS

Generated JAR:

`target/bus-booking-1.0.0.jar`

### Runtime

Started using:

`java -jar target/bus-booking-1.0.0.jar`

Application port: 8081

### REST API testing

| Test | Endpoint / Scenario | Expected Result | Actual Result |
|---|---|---|---|
| 1 | GET /health | 200 | Passed |
| 2 | GET /api/buses | 200 | Passed |
| 3 | Valid booking | 201 | Passed |
| 4 | Same source and destination | 400 | Passed |
| 5 | Zero seats | 400 | Passed |
| 6 | Invalid date format | 400 | Passed |
| 7 | Seven seats | 400 | Passed |
| 8 | Blank customer name | 400 | Passed |
| 9 | Blank source | 400 | Passed |
| 10 | Blank destination | 400 | Passed |
| 11 | Blank journey date | 400 | Passed |
| 12 | Minimum seats (1) | 201 | Passed |
| 13 | Maximum seats (6) | 201 | Passed |
| 14 | Final health check | 200 | Passed |

**Java backend: 4/4 unit tests and 14/14 API scenarios passed.**

Note: MySQL is not configured. The application currently uses demo/in-memory booking mode.

## 5. Python Train Booking Backend

Project directory:

`backend/train-booking-python`

### Virtual environment setup

Created the Python virtual environment:

`python3 -m venv backend/train-booking-python/venv`

Activated it:

`source backend/train-booking-python/venv/bin/activate`

Verified:

- Python: 3.14.4
- pip: 25.1.1
- pytest: 9.2.0

### Dependency installation

Inspected `pyproject.toml` and installed the application with development dependencies:

`python -m pip install -e "./backend/train-booking-python[dev]"`

Successfully installed:

- Flask 3.1.3
- Flask-SQLAlchemy 3.1.1
- psycopg 3.3.10
- psycopg-binary 3.3.10
- pytest 9.2.0
- SQLAlchemy 2.1.10
- train-booking 1.0.0

### Python unit testing

Command:

`python -m pytest`

Result:

- Tests collected: 9
- Passed: 9
- Failed: 0

**Python unit tests: 9/9 passed.**

## 6. Python Application Runtime

Started the application:

`python -m train_booking`

Application details:

- Framework: Flask
- Python: 3.14.4
- Port: 8082
- Listening address: 0.0.0.0

The application was kept running in one terminal while API requests were executed from a second terminal.

## 7. Python REST API Testing

### Test 1: Health endpoint

Endpoint:

`GET /health`

Command:

`curl -i http://localhost:8082/health`

Result:

HTTP 200 OK

Response:

```json
{
  "database": "DISABLED",
  "service": "train-booking",
  "status": "UP"
}
```

Passed.

### Test 2: List trains

Endpoint:

`GET /api/trains`

Command:

`curl -i http://localhost:8082/api/trains`

Result:

HTTP 200 OK

Three train routes returned successfully.

Passed.

### Test 3: Valid booking

Endpoint:

`POST /api/bookings`

Request:

```json
{
  "customerName": "Test User",
  "source": "Nellore",
  "destination": "Chennai",
  "journeyDate": "2026-12-25",
  "seats": 2
}
```

Result:

HTTP 201 CREATED

Booking ID: 1000

Status: CONFIRMED

Passed.

### Test 4: Same source and destination

Request used Nellore as both source and destination.

Result:

HTTP 400 BAD REQUEST

Error:

`Source and destination must be different.`

Passed.

### Test 5: Invalid date format

Request used:

`25-12-2026`

Result:

HTTP 400 BAD REQUEST

Error:

`journeyDate must use YYYY-MM-DD format.`

Passed.

### Test 6: Zero seats

Request used:

`"seats": 0`

Result:

HTTP 400 BAD REQUEST

Error:

`seats must be a whole number between 1 and 6.`

Passed.

### Test 7: More than six seats

Request used:

`"seats": 7`

Command executed:

```bash
curl -i -X POST http://localhost:8082/api/bookings \
-H "Content-Type: application/json" \
-d '{"customerName":"Test User","source":"Nellore","destination":"Chennai","journeyDate":"2026-12-25","seats":7}'
```

Result:

HTTP 400 BAD REQUEST

The server correctly rejected the request because the maximum permitted booking quantity is six seats.

**Passed.**

Note: The response body was not visible in the supplied output, but the HTTP status confirms the request was rejected.

## 8. Current Python API Test Summary

| Test | Scenario | Expected HTTP Status | Result |
|---|---|---:|---|
| 1 | Health check | 200 | Passed |
| 2 | List trains | 200 | Passed |
| 3 | Valid booking | 201 | Passed |
| 4 | Same source and destination | 400 | Passed |
| 5 | Invalid date | 400 | Passed |
| 6 | Zero seats | 400 | Passed |
| 7 | Seven seats | 400 | Passed |

**Python live API tests: 7 scenarios passed.**

## 9. Overall Development Progress

| Activity | Status |
|---|---|
| GitHub repository creation and push | Completed |
| EC2 project clone | Completed |
| Java environment verification | Completed |
| Java dependencies and Maven configuration | Completed |
| Java unit tests | 4/4 passed |
| Java application packaging | Completed |
| Java REST API testing | 14 scenarios passed |
| Python virtual environment | Completed |
| Python dependencies | Installed |
| Python unit tests | 9/9 passed |
| Python application startup | Completed |
| Python REST API testing | 7 scenarios passed |
| MySQL integration | Pending |
| PostgreSQL integration | Pending |
| NGINX API Gateway | Pending |
| HTML/CSS/JavaScript frontend | Pending |
| React frontend | Pending |
| Docker and Docker Compose | Planned |
| Jenkins CI/CD | Planned |

## 10. Next Operations

Continue Python API validation with these scenarios:

1. Blank customer name.
2. Blank source.
3. Blank destination.
4. Blank journey date.
5. Minimum valid seats: 1.
6. Maximum valid seats: 6.
7. Final health check.

After completing these tests, we can consider the Python REST API demo-mode validation complete.

Then proceed to database integration with PostgreSQL and MySQL.

---

**Important learning note:** Both backend applications are currently running without database integration. Successful booking responses currently demonstrate application-level validation and demo booking functionality, not permanent database storage.

---

# Unified Transport Booking Application
## Practical DevOps Learning – Session Notes

**Date:** 19 December 2026<br>
**Environment:** AWS EC2 – Ubuntu 26.04.1 LTS<br>
**EC2 private IP:** [EC2 private IP redacted]<br>
**Project directory:**
`/home/ubuntu/unified-transport-booking-application`

---

# PART 1: PYTHON TRAIN BOOKING APPLICATION

## 1. Python application environment

Project location:

`backend/train-booking-python`

Created a Python virtual environment:

```bash
python3 -m venv backend/train-booking-python/venv
```

Activated the virtual environment:

```bash
source backend/train-booking-python/venv/bin/activate
```

Verified Python:

```bash
python --version
```

Output:

```text
Python 3.14.4
```

Verified pip:

```bash
python -m pip --version
```

Installed project dependencies:

```bash
python -m pip install -e "./backend/train-booking-python[dev]"
```

Installed packages included:

- Flask 3.1.3
- Flask-SQLAlchemy 3.1.1
- psycopg 3.3.10
- psycopg-binary 3.3.10
- pytest 9.2.0
- SQLAlchemy 2.1.10

## 2. Python unit testing

Executed:

```bash
python -m pytest
```

Result:

```text
collected 9 items

backend/train-booking-python/tests/test_api.py ......... [100%]

9 passed in 0.20s
```

**Result: 9/9 unit tests passed.**

## 3. Started Python application

Executed:

```bash
python -m train_booking
```

Application started successfully.

Configuration:

- Framework: Flask
- Python: 3.14.4
- Port: 8082
- Host: 0.0.0.0

Application URL:

`http://localhost:8082`

The application was kept running in one SSH terminal while API tests were performed from another terminal.

## 4. Python API testing

Used curl to test REST endpoints.

### Test 1: Health endpoint

```bash
curl -i http://localhost:8082/health
```

Expected and received:

```text
HTTP/1.1 200 OK
```

Response:

```json
{
  "database": "DISABLED",
  "service": "train-booking",
  "status": "UP"
}
```

### Test 2: Get train routes

```bash
curl -i http://localhost:8082/api/trains
```

Result: HTTP 200 OK.

Three train routes were returned.

### Test 3: Successful booking

```bash
curl -i -X POST http://localhost:8082/api/bookings \
-H "Content-Type: application/json" \
-d '{"customerName":"Test User","source":"Nellore","destination":"Chennai","journeyDate":"2026-12-25","seats":2}'
```

Result: HTTP 201 CREATED.

Booking was confirmed.

### Test 4: Same source and destination

Tested Nellore to Nellore.

Result: HTTP 400 BAD REQUEST.

Error:

```json
{
  "error": "Source and destination must be different."
}
```

### Test 5: Invalid journey date

Tested date format `25-12-2026`.

Result: HTTP 400 BAD REQUEST.

### Test 6: Zero seats

Tested seats = 0.

Result: HTTP 400 BAD REQUEST.

### Test 7: More than six seats

Tested seats = 7.

Result: HTTP 400 BAD REQUEST.

### Test 8: Blank customer name

Result: HTTP 400 BAD REQUEST.

### Test 9: Blank source

Result: HTTP 400 BAD REQUEST.

### Test 10: Blank destination

Result: HTTP 400 BAD REQUEST.

### Test 11: Blank journey date

Result: HTTP 400 BAD REQUEST.

### Test 12: Minimum seats

Tested seats = 1.

Result: HTTP 201 CREATED.

### Test 13: Maximum seats

Tested seats = 6.

Result: HTTP 201 CREATED.

### Test 14: Missing customer name

Result: HTTP 400 BAD REQUEST.

### Test 15: Invalid JSON

Tested invalid JSON payload.

Result: HTTP 400 BAD REQUEST.

Response:

```json
{
  "error": "A JSON object is required."
}
```

### Test 16: Final health check

Result: HTTP 200 OK.

```json
{
  "database": "DISABLED",
  "service": "train-booking",
  "status": "UP"
}
```

### Python testing summary

| Test type | Passed |
|---|---:|
| Unit tests | 9/9 |
| Live API scenarios | 16/16 |

Python application testing completed successfully.

**Important:** Python PostgreSQL integration has not yet been performed. The application was running in demo mode.

---

# PART 2: EC2 STORAGE EXPANSION

## 5. Initial disk-space inspection

Executed:

```bash
df -h
```

Initial root filesystem:

| Parameter | Value |
|---|---:|
| Total | 6.7 GB |
| Used | 5.1 GB |
| Available | 1.6 GB |
| Usage | 77% |

Inspected disk layout:

```bash
lsblk
```

Initial EBS disk:

```text
nvme0n1       8G
├─nvme0n1p1  6.9G  /
├─nvme0n1p13 1G    /boot
├─nvme0n1p14 4M
└─nvme0n1p15 106M  /boot/efi
```

## 6. Increased EBS volume

In AWS Management Console:

1. Opened EC2.
2. Selected the EC2 instance.
3. Opened the Storage tab.
4. Selected the root EBS volume.
5. Chose Modify Volume.
6. Increased volume size from 8 GiB to 30 GiB.

After modification, checked:

```bash
lsblk
```

New output:

```text
nvme0n1       30G
├─nvme0n1p1  28.9G  /
├─nvme0n1p13 1G    /boot
├─nvme0n1p14 4M
└─nvme0n1p15 106M  /boot/efi
```

The root partition expanded automatically.

Verified filesystem:

```bash
df -h /
```

Final result:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        28G  5.1G   23G  19% /
```

**Storage expansion completed successfully.**

---

# PART 3: MYSQL INSTALLATION

## 7. Checked MySQL package availability

Executed:

```bash
apt-cache policy mysql-server
```

Available version:

```text
Candidate: 8.4.13.1-0ubuntu0.26.04.1
```

Selected Ubuntu repository MySQL 8.4 LTS.

## 8. Installed MySQL Server

Executed:

```bash
sudo apt update && sudo apt install mysql-server -y
```

Installation completed successfully.

## 9. Verified MySQL service

Executed:

```bash
sudo systemctl status mysql
```

Result:

```text
Active: active (running)
Status: "Server is operational"
```

MySQL service is enabled at system startup.

## 10. Verified MySQL version

Executed:

```bash
mysql --version
```

Output:

```text
mysql Ver 8.4.13-0ubuntu0.26.04.1
```

## 11. Accessed MySQL administrator shell

Executed:

```bash
sudo mysql
```

Successfully entered:

```text
mysql>
```

Used the MySQL administrator account to configure the database.

---

# PART 4: MYSQL DATABASE CONFIGURATION

## 12. Inspected existing databases

Executed:

```sql
SHOW DATABASES;
```

Initially found four default databases:

- information_schema
- mysql
- performance_schema
- sys

## 13. Created application database

Executed:

```sql
CREATE DATABASE bus_booking;
```

Result:

```text
Query OK, 1 row affected
```

Verified:

```sql
SHOW DATABASES;
```

The `bus_booking` database appeared successfully.

## 14. Created application database user

Executed:

```sql
CREATE USER 'bus_user'@'localhost'
IDENTIFIED BY '<REDACTED PRACTICE PASSWORD>';
```

Result:

```text
Query OK, 0 rows affected
```

Note: The example password used during practice was shared in the conversation. Replace it with a new, unique secret before production use.

## 15. Granted database permissions

Executed:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON bus_booking.*
TO 'bus_user'@'localhost';
```

Result:

```text
Query OK, 0 rows affected
```

Verified permissions:

```sql
SHOW GRANTS FOR 'bus_user'@'localhost';
```

Output confirmed:

```text
GRANT USAGE ON *.* TO `bus_user`@`localhost`

GRANT SELECT, INSERT, UPDATE, DELETE
ON `bus_booking`.* TO `bus_user`@`localhost`
```

The application user has permissions only on the application database.

## 16. Tested application database login

Exited administrator session:

```sql
exit;
```

Connected using application user:

```bash
mysql -u bus_user -p -D bus_booking
```

Successfully authenticated.

Verified tables:

```sql
SHOW TABLES;
```

Result:

```text
Empty set
```

This was expected because the database had no tables yet.

---

# PART 5: MYSQL TABLE CREATION

## 17. Inspected project initialization SQL

Executed:

```bash
cat ~/unified-transport-booking-application/databases/mysql/init.sql
```

Existing project SQL:

```sql
CREATE DATABASE IF NOT EXISTS bus_booking;
USE bus_booking;

CREATE TABLE IF NOT EXISTS bus_bookings (
    id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    customer_name VARCHAR(120) NOT NULL,
    source_city VARCHAR(120) NOT NULL,
    destination_city VARCHAR(120) NOT NULL,
    journey_date DATE NOT NULL,
    seats INT NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CHECK (seats BETWEEN 1 AND 6)
);
```

This schema was prepared for our Java application.

## 18. Executed SQL initialization script

Exited MySQL application-user session.

Executed:

```bash
sudo mysql < ~/unified-transport-booking-application/databases/mysql/init.sql
```

No errors were reported.

## 19. Verified table creation

Executed:

```bash
mysql -u bus_user -p -D bus_booking -e "SHOW TABLES;"
```

Output:

```text
+-----------------------+
| Tables_in_bus_booking |
+-----------------------+
| bus_bookings          |
+-----------------------+
```

Table creation successful.

## 20. Inspected table structure

Executed:

```bash
mysql -u bus_user -p -D bus_booking -e "DESCRIBE bus_bookings;"
```

Verified columns:

| Column | Type | Purpose |
|---|---|---|
| id | BIGINT | Primary key |
| customer_name | VARCHAR(120) | Customer |
| source_city | VARCHAR(120) | Source |
| destination_city | VARCHAR(120) | Destination |
| journey_date | DATE | Journey date |
| seats | INT | Number of seats |
| status | VARCHAR(20) | Booking status |
| created_at | TIMESTAMP | Creation time |

Primary key and auto-increment were confirmed.

The MySQL database and table are ready.

---

# PART 6: JAVA SPRING BOOT AND MYSQL INTEGRATION

## 21. Inspected Java configuration

Project:

`backend/bus-booking-java`

Executed:

```bash
cat ~/unified-transport-booking-application/backend/bus-booking-java/src/main/resources/application.properties
```

Existing configuration:

```properties
server.port=${PORT:8081}

spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/bus_booking}

spring.datasource.username=${DB_USERNAME:bus_user}

spring.datasource.password=${DB_PASSWORD:<redacted-placeholder>}

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.sql.init.mode=never

app.database.enabled=${DB_ENABLED:false}

logging.level.root=INFO
```

Important observations:

- Java application port: 8081.
- MySQL server port: 3306.
- Database: bus_booking.
- Database user: bus_user.
- Database password supplied through an environment variable.
- Database integration controlled by DB_ENABLED.

No changes were required to application.properties at this stage.

## 22. Checked existing Java processes

Executed:

```bash
pgrep -af java
```

No Java processes were running.

## 23. Verified executable JAR

Executed:

```bash
ls -lh ~/unified-transport-booking-application/backend/bus-booking-java/target/bus-booking-1.0.0.jar
```

Output:

```text
-rw-rw-r-- 1 ubuntu ubuntu 21M
bus-booking-1.0.0.jar
```

The executable JAR was available.

## 24. Started Java application with MySQL enabled

Used interactive password entry:

```bash
read -rsp "Enter MySQL bus_user password: " DB_PASSWORD; echo
export DB_PASSWORD
export DB_ENABLED=true
java -jar ~/unified-transport-booking-application/backend/bus-booking-java/target/bus-booking-1.0.0.jar
```

Entered the MySQL application-user password when prompted.

Spring Boot startup output confirmed:

```text
Spring Boot :: (v2.7.18)
```

Java runtime:

```text
Java 1.8.0_514
```

Tomcat:

```text
Tomcat started on port(s): 8081
```

Final startup message:

```text
Started BusApplication in 2.724 seconds
```

**Java application started successfully with DB_ENABLED=true.**

The application is currently running in the foreground. Keep this terminal open.

---

# PART 7: CURRENT PROJECT STATUS

## 25. Completed milestones

| Activity | Status |
|---|---|
| GitHub repository setup | Completed |
| Project cloned onto EC2 | Completed |
| Python virtual environment | Completed |
| Python dependencies | Completed |
| Python unit tests | 9/9 passed |
| Python API tests | 16/16 passed |
| Java unit tests | 4/4 passed |
| Java package build | Successful |
| Java API tests | 14/14 passed |
| EBS volume expansion | Completed |
| MySQL installation | Completed |
| MySQL service verification | Completed |
| MySQL database creation | Completed |
| MySQL application user | Completed |
| MySQL permissions | Completed |
| MySQL table creation | Completed |
| MySQL table verification | Completed |
| Java application started with MySQL enabled | Completed |
| Java database persistence verification | Pending |
| PostgreSQL installation | Pending |
| Python PostgreSQL integration | Pending |
| NGINX API Gateway | Pending |
| Docker | Planned for later phase |

---

# PART 8: NEXT SESSION – CONTINUE FROM HERE

## Step 1: Verify Java health endpoint

Open a second SSH terminal. Do not stop the running Java application.

Execute:

```bash
curl -i http://localhost:8081/health
```

Expected:

```text
HTTP/1.1 200
```

## Step 2: Create a booking through Java API

```bash
curl -i -X POST http://localhost:8081/api/bookings \
-H "Content-Type: application/json" \
-d '{"customerName":"Test User","source":"Nellore","destination":"Chennai","journeyDate":"2026-12-25","seats":2}'
```

Expected:

```text
HTTP/1.1 201
```

A booking ID should be returned.

## Step 3: Verify booking persistence in MySQL

```bash
mysql -u bus_user -p -D bus_booking \
-e "SELECT * FROM bus_bookings;"
```

Verify that the booking created through the Java API appears in the database.

This is the most important next test.

It will prove that Spring Boot is communicating with MySQL and storing booking records permanently.

## Step 4: Test persistence after application restart

After verifying the booking:

1. Stop the Java application using Ctrl+C.
2. Start it again with the same database configuration.
3. Query MySQL.
4. Verify that the previously created booking still exists.

## Step 5: PostgreSQL integration

After Java/MySQL integration is complete:

1. Check PostgreSQL package availability.
2. Install PostgreSQL.
3. Start and verify PostgreSQL service.
4. Create train_booking database.
5. Create a dedicated application user.
6. Configure database permissions.
7. Execute `databases/postgresql/init.sql`.
8. Configure Python DATABASE_URL.
9. Enable Python database integration.
10. Start Flask application.
11. Create train bookings.
12. Verify booking records in PostgreSQL.

---

# IMPORTANT LEARNING AGREEMENT

Continue using the following teaching approach:

1. Explain the purpose of each operation.
2. Provide commands with explanations.
3. Wait for actual command output.
4. Verify successful execution.
5. Troubleshoot errors interactively.
6. Do not assume a command succeeded without checking.
7. Use the existing project source code and SQL files.
8. Keep Docker for the later Docker learning phase.

The goal is not simply to make the application work. The goal is to understand how developers and DevOps engineers configure, build, deploy, test and troubleshoot applications in real AWS environments.
