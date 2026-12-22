# EC2 Restart and Backend Recovery — 20 December 2026

**Source:** `Unified_Transport_Booking_Applica-15.txt`

The notes retain the initial post-restart status and the later recovery checkpoint. Current and previous EC2 public/private addresses are replaced with placeholders; passwords remain interactive and are not recorded.

---

# Unified Transport Booking Application
## EC2 Restart – Operations and Notes

### 1. Objective

We stopped and restarted our AWS EC2 instance hosting the Unified Transport Booking Application.

After restarting, we needed to verify whether the public IP address had changed and determine whether any application configuration needed updating.

### 2. Operation Executed: Retrieve the New Public IP

We executed the following command on the Ubuntu EC2 instance:

```bash
TOKEN=$(curl -sS -X PUT "http://169.254.169.254/latest/api/token" \
-H "X-aws-ec2-metadata-token-ttl-seconds: 21600") && \
curl -sS -H "X-aws-ec2-metadata-token: $TOKEN" \
http://169.254.169.254/latest/meta-data/public-ipv4
```

**Purpose:**
- Generates an IMDSv2 authentication token.
- Uses the token to access AWS EC2 instance metadata.
- Retrieves the instance's current public IPv4 address.

**Output:**

```text
<EC2_CURRENT_PUBLIC_IP_REDACTED>
```

### 3. Current EC2 Information

| Property | Value |
|---|---|
| Operating System | Ubuntu 26.04.1 LTS |
| Username | ubuntu |
| Private IP | <EC2_PRIVATE_IP_REDACTED> |
| Previous Public IP | <EC2_PREVIOUS_PUBLIC_IP_REDACTED> |
| Current Public IP | <EC2_CURRENT_PUBLIC_IP_REDACTED> |
| AWS Region | ap-southeast-2 |
| Project Directory | ~/unified-transport-booking-application |

### 4. What We Learned

When an EC2 instance is stopped and started:

1. Its automatically assigned public IPv4 address can change.
2. Its primary private IPv4 address generally remains unchanged.
3. Applications using localhost addresses do not need public IP changes.
4. NGINX reverse proxy configuration using 127.0.0.1 remains valid.
5. Frontend configuration using an empty API_BASE_URL remains valid.
6. Java and Python processes started manually with nohup do not automatically restart after an EC2 stop/start.
7. Database and NGINX services should be checked after restarting the instance.

### 5. Configuration Changes Required

Based on the existing application architecture:

| Component | Configuration Change |
|---|---|
| NGINX | Not required |
| Java backend | Check whether running |
| Python backend | Check whether running |
| MySQL | Check service status |
| PostgreSQL | Check service status |
| Frontend | Not required |
| AWS Security Group | Verify TCP 8080 access |
| Browser URL | Use the new public IP |

### 6. Next Steps

We will continue with the following operations, one command at a time.

**Step 1: Check NGINX**

```bash
sudo systemctl status nginx --no-pager
```

**Step 2: Check MySQL**

```bash
sudo systemctl status mysql --no-pager
```

**Step 3: Check PostgreSQL**

```bash
sudo systemctl status postgresql --no-pager
```

**Step 4: Check API Gateway**

```bash
curl -i http://localhost:8080/health
```

Expected response:

```json
{"status":"UP","service":"api-gateway"}
```

**Step 5: Check Java and Python backend processes**

```bash
ps -ef | grep -E '[j]ava|[t]rain_booking'
```

**Step 6: Restart Java and Python backends if necessary.**

We will restore their database environment variables securely and start them again if they are not running.

**Step 7: Test backend health through NGINX.**

Java:

```bash
curl -i http://localhost:8080/api/bus/health
```

Python:

```bash
curl -i http://localhost:8080/api/train/health
```

**Step 8: Test the application in a browser.**

Open:

```text
http://<EC2_CURRENT_PUBLIC_IP_REDACTED>:8080/
```

Then test bus and train booking functionality.

### 7. Important Future Improvement

We can consider allocating an AWS Elastic IP address to avoid automatically changing public IP addresses after future stop/start operations.

We will consider this separately.

---

**Current Status:** New public IP successfully retrieved.

**Next operation:** Verify NGINX service status.

# Unified Transport Booking Application
## EC2 Restart – Application Recovery Operations

**Date:** 20 December 2026<br>
**Server:** Ubuntu 26.04.1 LTS<br>
**AWS Region:** ap-southeast-2

---

## 1. Objective

We stopped and restarted our AWS EC2 instance.

After restarting, we needed to:
1. Identify the new public IP address.
2. Verify infrastructure services.
3. Restart Java and Python applications.
4. Restore database connectivity.
5. Verify NGINX reverse proxy communication.
6. Prepare for final browser testing.

## 2. Retrieve the New Public IP

Executed an IMDSv2 command to retrieve the EC2 public IPv4 address.

Current public IP:

```text
<EC2_CURRENT_PUBLIC_IP_REDACTED>
```

Previous public IP:

```text
<EC2_PREVIOUS_PUBLIC_IP_REDACTED>
```

The public IP changed after the EC2 stop/start operation.

## 3. Infrastructure Verification

### 3.1 NGINX

Command:

```bash
sudo systemctl status nginx --no-pager
```

Result:
- Service: active (running)
- Service enabled: yes
- NGINX workers: running
- Startup configuration test: successful

### 3.2 MySQL

Command:

```bash
sudo systemctl status mysql --no-pager
```

Result:
- Service: active (running)
- MySQL server: operational
- Main process: mysqld

### 3.3 PostgreSQL

Command:

```bash
sudo systemctl status postgresql --no-pager
```

The service showed:

```text
Active: active (exited)
```

We then checked the actual database cluster.

Command:

```bash
sudo pg_lsclusters
```

Result:

```text
Ver Cluster Port Status Owner
18  main    5432 online postgres
```

PostgreSQL cluster is ONLINE.

## 4. API Gateway Verification

Command:

```bash
curl -i http://localhost:8080/health
```

Result:

```json
{"status":"UP","service":"api-gateway"}
```

HTTP status: 200 OK.

NGINX API Gateway is healthy.

## 5. Backend Process Verification

Command:

```bash
ps -ef | grep -E '[j]ava|[t]rain_booking'
```

Result: No output.

This confirmed that the Java and Python application processes were not running after the EC2 restart.

The databases and NGINX had restarted automatically, but our manually started application processes needed to be restored.

---

# 6. Java Bus Booking Backend Recovery

### 6.1 Verify JAR file

Command:

```bash
ls -lh ~/unified-transport-booking-application/backend/bus-booking-java/target/bus-booking-1.0.0.jar
```

Result:
- JAR exists.
- Size: 21 MB.
- No rebuild required.

### 6.2 Configure MySQL password

```bash
read -rsp "Enter MySQL bus_user password: " DB_PASSWORD; echo
```

Export password:

```bash
export DB_PASSWORD
```

Enable database mode:

```bash
export DB_ENABLED=true
```

### 6.3 Start Java backend

```bash
nohup java -jar ~/unified-transport-booking-application/backend/bus-booking-java/target/bus-booking-1.0.0.jar > ~/bus-booking.log 2>&1 &
```

Process ID:

```text
1596
```

### 6.4 Verify Java startup

```bash
tail -20 ~/bus-booking.log
```

Important startup messages:

```text
Tomcat started on port(s): 8081
Started BusApplication
```

Java backend started successfully.

### 6.5 Test Java health

```bash
curl -i http://localhost:8081/health
```

Result:

```json
{"status":"UP"}
```

HTTP 200.

### 6.6 Verify Java through NGINX

```bash
curl -v http://localhost:8080/api/bus/health
```

Result:

```json
{"status":"UP"}
```

HTTP 200.

Java backend and NGINX reverse proxy are working.

---

# 7. Python Train Booking Backend Recovery

### 7.1 Verify Python virtual environment

```bash
ls -l ~/unified-transport-booking-application/backend/train-booking-python/venv/bin/python
```

Result:

```text
venv/bin/python -> python3
```

Virtual environment exists.

### 7.2 Navigate to Python project

```bash
cd ~/unified-transport-booking-application/backend/train-booking-python
```

### 7.3 Configure PostgreSQL password

```bash
read -rsp "Enter PostgreSQL train_user password: " DB_PASSWORD; echo
```

Export:

```bash
export DB_PASSWORD
```

### 7.4 Configure DATABASE_URL

```bash
export DATABASE_URL="$(./venv/bin/python -c 'import os; from urllib.parse import quote_plus; print("postgresql+psycopg://train_user:" + quote_plus(os.environ["DB_PASSWORD"]) + "@localhost:5432/train_booking")')"
```

Connection details:

| Property | Value |
|---|---|
| Database | train_booking |
| Username | train_user |
| Host | localhost |
| Port | 5432 |
| Driver | psycopg |

### 7.5 Start Python backend

```bash
nohup ./venv/bin/python -m train_booking > ~/train-booking.log 2>&1 &
```

Process ID:

```text
1664
```

### 7.6 Verify Python startup

```bash
tail -30 ~/train-booking.log
```

Result:

```text
Serving Flask app 'train_booking.app'
Debug mode: off
Running on http://127.0.0.1:8082
Running on http://<EC2_PRIVATE_IP_REDACTED>:8082
```

Python backend started successfully.

### 7.7 Test Python health

```bash
curl -i http://localhost:8082/health
```

Result:

```json
{"database":"UP","service":"train-booking","status":"UP"}
```

HTTP 200.

Python and PostgreSQL connectivity are confirmed.

### 7.8 Verify Python through NGINX

```bash
curl -sS http://localhost:8080/api/train/health
```

Result:

```json
{"database":"UP","service":"train-booking","status":"UP"}
```

HTTP 200.

Python backend and NGINX reverse proxy are working.

---

# 8. Final Infrastructure Status

| Component | Port | Status |
|---|---:|---|
| NGINX | 8080 | Running |
| MySQL | 3306 | Running |
| PostgreSQL | 5432 | Online |
| Java Bus Booking | 8081 | Running |
| Python Train Booking | 8082 | Running |
| API Gateway | 8080 | Healthy |
| Java database connection | MySQL | Verified previously; needs post-restart booking verification |
| Python database connection | PostgreSQL | UP |

## 9. Important Learning

We learned that EC2 stop/start does not automatically restore every application component.

- NGINX restarted automatically.
- MySQL restarted automatically.
- PostgreSQL restarted automatically.
- Java backend needed manual startup.
- Python backend needed manual startup.
- Database environment variables needed to be configured again.

We also learned how to retrieve the new public IP using AWS instance metadata.

---

# 10. Next Steps

We will continue with these operations:

### Step 1 – Test frontend through the new public IP

Open:

```text
http://<EC2_CURRENT_PUBLIC_IP_REDACTED>:8080/
```

### Step 2 – Verify browser application

Check:
- Frontend loads.
- Bus selection works.
- Train selection works.
- Booking form accepts valid input.
- Booking submission works.

### Step 3 – Test bus booking

Submit a valid bus booking and verify the response.

Expected HTTP status: 201 Created.

### Step 4 – Test train booking

Submit a valid train booking and verify the response.

Expected HTTP status: 201 Created.

### Step 5 – Verify MySQL persistence

```bash
mysql -u bus_user -p bus_booking -e "SELECT * FROM bus_bookings ORDER BY id;"
```

### Step 6 – Verify PostgreSQL persistence

```bash
sudo -u postgres psql -d train_booking -c "SELECT * FROM train_bookings ORDER BY id;"
```

### Step 7 – Complete integration testing

Verify frontend → NGINX → Java/Python → MySQL/PostgreSQL.

### Step 8 – Future improvement

Configure systemd services for Java and Python so they automatically start after future EC2 reboots.

---

**Current milestone: Application infrastructure and both backend services successfully restored.**

**Next milestone: Browser-based booking and database persistence verification.**
