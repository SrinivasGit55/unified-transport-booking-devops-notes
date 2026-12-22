# systemd Services for Java and Python Backends — 20 December 2026

**Source:** `Unified_Transport_Booking_Applica-16.txt`

Environment-file examples use placeholder credentials only. The note records Java service startup and enablement, and that the Python service was enabled but had not yet been started through systemd at this checkpoint.

---

# Unified Transport Booking Application
## Topic: Configuring systemd Services for Java and Python Backends
Date: 20 December 2026

### 1. Objective

Previously, both backend applications were started manually using `nohup`.

Problem:
- Applications do not automatically restart after EC2 reboot.
- Manual startup is required.
- Process management is difficult.

Objective:
Configure systemd to:
- Start applications automatically during EC2 boot.
- Restart applications if they crash.
- Manage applications using systemctl.
- Centralize application logs.

---

### 2. Create Environment Directory

Command:

```bash
sudo mkdir -p /etc/unified-transport
```

Purpose:
Created a separate directory for application environment variables and database credentials.

---

# PART A – Java Bus Booking Backend

### 3. Identify Existing Java Process

Command:

```bash
ps -ef | grep '[j]ava'
```

Existing process:

- PID: 1596
- Application: Bus Booking
- Technology: Java Spring Boot
- Port: 8081

### 4. Check Environment Variables

Checked:

```bash
sudo cat /proc/1596/environ | tr '\0' '\n' | grep -E '^(DB_ENABLED|DB_USERNAME|DB_URL)='
```

Result:

```text
DB_ENABLED=true
```

Checked database password availability without displaying its value.

Result:

```text
DB_PASSWORD is set
```

### 5. Create Java Environment File

Command:

```bash
sudo nano /etc/unified-transport/bus-booking.env
```

Variables:

```ini
DB_ENABLED=true
DB_PASSWORD=<MYSQL_PASSWORD>
```

### 6. Secure Environment File

Command:

```bash
sudo chmod 600 /etc/unified-transport/bus-booking.env
```

Verified:

```bash
ls -l /etc/unified-transport/bus-booking.env
```

Result:

```text
-rw------- 1 root root
```

### 7. Create Java systemd Service

File:

```text
/etc/systemd/system/bus-booking.service
```

Configuration:

```ini
[Unit]
Description=Bus Booking Java Backend
After=network.target mysql.service
Requires=mysql.service

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/unified-transport-booking-application/backend/bus-booking-java
EnvironmentFile=/etc/unified-transport/bus-booking.env
ExecStart=/usr/bin/java -jar /home/ubuntu/unified-transport-booking-application/backend/bus-booking-java/target/bus-booking-1.0.0.jar
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### 8. Reload systemd

```bash
sudo systemctl daemon-reload
```

### 9. Validate Service

```bash
sudo systemd-analyze verify /etc/systemd/system/bus-booking.service
```

Two warnings appeared concerning existing XFS services.

No errors were reported for our Java service.

### 10. Enable Automatic Startup

```bash
sudo systemctl enable bus-booking
```

Result:

```text
Created symlink
/etc/systemd/system/multi-user.target.wants/bus-booking.service
```

### 11. Stop Manually Running Java Process

```bash
kill -TERM 1596
```

Reason:
Avoid running two Java applications on the same port.

### 12. Start Java Through systemd

```bash
sudo systemctl start bus-booking
```

### 13. Verify Java Service

```bash
sudo systemctl status bus-booking --no-pager
```

Result:

```text
Active: active (running)
Main PID: 2243 (java)
```

### 14. Test Java Health

```bash
curl -i http://localhost:8081/health
```

Result:

```text
HTTP/1.1 200

{"status":"UP"}
```

Java systemd configuration successfully completed.

---

# PART B – Python Train Booking Backend

### 15. Identify Existing Python Process

Command:

```bash
ps -ef | grep '[t]rain_booking'
```

Existing process:

- PID: 1664
- Application: Train Booking
- Technology: Python Flask
- Port: 8082
- Virtual environment: venv

PostgreSQL process was also visible.

### 16. Check Environment Variables

Checked DATABASE_URL without displaying its value.

Result:

```text
DATABASE_URL is set
```

Checked DB_PASSWORD without displaying its value.

Result:

```text
DB_PASSWORD is set
```

### 17. Create Python Environment File

Command:

```bash
sudo nano /etc/unified-transport/train-booking.env
```

Variable:

```ini
DATABASE_URL=postgresql+psycopg://train_user:<POSTGRES_PASSWORD>@localhost:5432/train_booking
```

Note: Special characters in the password must be URL-encoded where required.

### 18. Secure Python Environment File

Command:

```bash
sudo chmod 600 /etc/unified-transport/train-booking.env
```

Verified:

```bash
ls -l /etc/unified-transport/train-booking.env
```

Result:

```text
-rw------- 1 root root
```

### 19. Create Python systemd Service

File:

```text
/etc/systemd/system/train-booking.service
```

Configuration:

```ini
[Unit]
Description=Train Booking Python Backend
After=network.target postgresql.service
Requires=postgresql.service

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/unified-transport-booking-application/backend/train-booking-python
EnvironmentFile=/etc/unified-transport/train-booking.env
ExecStart=/home/ubuntu/unified-transport-booking-application/backend/train-booking-python/venv/bin/python -m train_booking
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### 20. Reload systemd

```bash
sudo systemctl daemon-reload
```

### 21. Validate Python Service

```bash
sudo systemd-analyze verify /etc/systemd/system/train-booking.service
```

Result:

No errors reported for our Python service.

Two existing XFS service warnings appeared.

### 22. Enable Python Automatic Startup

Command:

```bash
sudo systemctl enable train-booking
```

Result:

```text
Created symlink
/etc/systemd/system/multi-user.target.wants/train-booking.service
```

IMPORTANT:
The Python service is enabled but has NOT yet been started through systemd.

---

# 23. Current Status

| Component | systemd status |
|---|---|
| Java Bus Backend | Active and running |
| Java automatic startup | Enabled |
| Python Train Backend | Still running manually |
| Python automatic startup | Enabled |
| Python systemd startup | Pending |
| MySQL | Running |
| PostgreSQL | Online |
| NGINX | Running |

### Important systemd commands learned

```bash
sudo systemctl start SERVICE
sudo systemctl stop SERVICE
sudo systemctl restart SERVICE
sudo systemctl status SERVICE
sudo systemctl enable SERVICE
sudo systemctl disable SERVICE
sudo systemctl daemon-reload
sudo systemctl is-enabled SERVICE
sudo systemctl is-active SERVICE
```

### Important security lesson

Database credentials appeared in shared terminal output during this exercise.

If those are real credentials:
1. Rotate the MySQL and PostgreSQL passwords.
2. Update the corresponding environment files.
3. Keep environment files protected with chmod 600.
4. Never share passwords or credential-containing file contents.
