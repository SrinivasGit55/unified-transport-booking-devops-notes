# NGINX Installation, Frontend, and API Gateway — 19 December 2026

**Source:** `Unified_Transport_Booking_Applicat-14.txt`

The export contains two successive checkpoints: NGINX was first installed with gateway configuration pending, then configured to serve the frontend. Initial 502 responses were traced to stopped backend processes; the Java backend was restarted and verified, while Python/gateway retesting remained pending in the final checkpoint. EC2 addresses are redacted.

---

#Unified Transport Booking Application

## 1. Project Environment

- AWS EC2 instance: Ubuntu 26.04.1 LTS
- Private IP: `<EC2_PRIVATE_IP_REDACTED>`
- Project directory: `/home/ubuntu/unified-transport-booking-application`
- Application: Unified Transport Booking Application

## 2. Objective

Install NGINX on the EC2 instance.

We will use NGINX for two purposes:

1. Serve our HTML, CSS and JavaScript frontend.
2. Act as a reverse proxy/API Gateway to route requests to our Java and Python backend services.

## 3. Operations Executed

### Step 1: Check whether NGINX is installed

Command:

```bash
nginx -v
```

Initial result:

```text
Command 'nginx' not found
```

Conclusion: NGINX was not installed.

### Step 2: Update Ubuntu package indexes

Command:

```bash
sudo apt update
```

Purpose:
- Refresh package information.
- Retrieve the latest available package indexes.
- Prepare Ubuntu to install NGINX.

Result: Successfully completed.

### Step 3: Install NGINX

Command:

```bash
sudo apt install nginx -y
```

Purpose:
- Install the NGINX web server.
- Install required dependencies.
- Start the NGINX service through systemd.

Result: Installation completed successfully.

### Step 4: Verify NGINX version

Command:

```bash
nginx -v
```

Output:

```text
nginx version: nginx/1.28.3 (Ubuntu)
```

Conclusion: NGINX 1.28.3 is installed.

### Step 5: Verify NGINX service

Command:

```bash
sudo systemctl status nginx
```

Important output:

```text
Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled)
Active: active (running)
```

Process information:

```text
nginx: master process
nginx: worker process
nginx: worker process
```

Conclusion:
- NGINX service is running.
- NGINX is enabled to start automatically during system boot.
- The master and worker processes are active.

## 4. Current Project Architecture

Our two backend applications and databases are already configured.

```text
                 AWS EC2 - Ubuntu 26.04
                         |
              NGINX API Gateway :8080
                         |
              +----------+----------+
              |                     |
         Bus Booking           Train Booking
         Java Spring Boot      Python Flask
           Port 8081             Port 8082
              |                     |
            MySQL               PostgreSQL
           Port 3306             Port 5432
```

Frontend:

```text
HTML
CSS
JavaScript
```

Frontend directory:

```text
frontend/html-css-javascript/
├── index.html
├── styles.css
└── app.js
```

NGINX configuration file in our project:

```text
api-gateway/nginx.conf
```

## 5. Current Status

| Component | Status |
|---|---|
| Ubuntu EC2 | Running |
| Java Bus Booking | Running |
| MySQL | Installed and configured |
| Python Train Booking | Running |
| PostgreSQL | Installed and configured |
| HTML frontend | Created |
| CSS frontend | Created |
| JavaScript frontend | Created |
| NGINX | Installed |
| NGINX service | Running and enabled |
| NGINX API Gateway configuration | Pending |

## 6. Important NGINX Commands Learned

Check version:

```bash
nginx -v
```

Check service:

```bash
sudo systemctl status nginx
```

Start service:

```bash
sudo systemctl start nginx
```

Stop service:

```bash
sudo systemctl stop nginx
```

Restart service:

```bash
sudo systemctl restart nginx
```

Reload configuration:

```bash
sudo systemctl reload nginx
```

Test configuration:

```bash
sudo nginx -t
```

Enable automatic startup:

```bash
sudo systemctl enable nginx
```

Disable automatic startup:

```bash
sudo systemctl disable nginx
```

## 7. Next Step

Configure NGINX to serve our frontend and route API requests.

We will:

1. Inspect the default NGINX configuration.
2. Create a directory under `/var/www/` for our frontend.
3. Copy HTML, CSS and JavaScript files into it.
4. Create an NGINX server configuration.
5. Configure the Java backend reverse proxy.
6. Configure the Python backend reverse proxy.
7. Test the NGINX configuration.
8. Reload NGINX.
9. Test both backend APIs through NGINX.
10. Open the frontend in a browser.

We will execute and validate one command at a time.

# Unified Transport Booking Application
## Work Completed – 19 December 2026

### 1. Project Environment

**EC2 server**
- OS: Ubuntu 26.04.1 LTS
- Private IP: `<EC2_PRIVATE_IP_REDACTED>`
- Public IP: `<EC2_PREVIOUS_PUBLIC_IP_REDACTED>`
- Username: `ubuntu`
- Project directory: `/home/ubuntu/unified-transport-booking-application`

### 2. NGINX Installation and Configuration

NGINX was installed and its service status was checked.

Command:
```bash
sudo systemctl status nginx
```

Result:
- NGINX service: Active (running)
- NGINX version: 1.28.3
- Service enabled.

Created the frontend document root:

```bash
sudo mkdir -p /var/www/unified-transport
```

Copied the frontend files:

```bash
sudo cp -r frontend/html-css-javascript/. /var/www/unified-transport/
```

Verified the frontend files:
- `index.html`
- `styles.css`
- `app.js`

### 3. NGINX API Gateway Configuration

Created:

```text
/etc/nginx/sites-available/unified-transport
```

Configured NGINX to serve the frontend and forward API requests.

Gateway routes:

| Request | Destination |
|---|---|
| `/` | HTML frontend |
| `/styles.css` | CSS frontend |
| `/app.js` | JavaScript frontend |
| `/api/bus/` | Java backend, port 8081 |
| `/api/train/` | Python backend, port 8082 |
| `/health` | NGINX gateway health |

Java backend:

```text
http://127.0.0.1:8081/
```

Python backend:

```text
http://127.0.0.1:8082/
```

Enabled the configuration:

```bash
sudo ln -s /etc/nginx/sites-available/unified-transport /etc/nginx/sites-enabled/unified-transport
```

Validated the configuration:

```bash
sudo nginx -t
```

Result:
- Syntax is OK.
- Test is successful.

Reloaded NGINX:

```bash
sudo systemctl reload nginx
```

### 4. NGINX Frontend Verification

Tested the gateway health:

```bash
curl -i http://localhost:8080/health
```

Result: HTTP 200.

Tested frontend HTML:

```bash
curl -i http://localhost:8080/
```

Result: HTTP 200.

Tested CSS:

```bash
curl -I http://localhost:8080/styles.css
```

Result: HTTP 200.

Tested JavaScript:

```bash
curl -I http://localhost:8080/app.js
```

Result: HTTP 200.

Therefore, NGINX successfully serves the frontend.

### 5. Backend Proxy Testing – Initial Failure

Tested Java through NGINX:

```bash
curl -i http://localhost:8080/api/bus/health
```

Result: HTTP 502.

Tested Python through NGINX:

```bash
curl -i http://localhost:8080/api/train/health
```

Result: HTTP 502.

Tested Java directly:

```bash
curl -i http://localhost:8081/health
```

Result: Connection refused.

Tested Python directly:

```bash
curl -i http://localhost:8082/health
```

Result: Connection refused.

Checked backend processes:

```bash
ps -ef | grep -E '[j]ava|[p]ython.*app.py|[f]lask'
```

No backend processes were running.

**Conclusion:** NGINX was working correctly. The 502 errors occurred because the backend applications were stopped.

### 6. Restarted Java Backend

Started the Java backend with MySQL database mode enabled.

Command:

```bash
read -rsp "Enter MySQL bus_user password: " DB_PASSWORD; echo
export DB_PASSWORD
export DB_ENABLED=true
nohup java -jar ~/unified-transport-booking-application/backend/bus-booking-java/target/bus-booking-1.0.0.jar > ~/bus-booking.log 2>&1 &
```

The shell returned:

```text
[1] 7224
```

This indicates that the background job was started with PID 7224.

Checked the application log:

```bash
tail -n 30 ~/bus-booking.log
```

Successful startup messages included:

```text
Tomcat started on port(s): 8081 (http)
Started BusApplication
```

### 7. Java Backend Health Verification

Executed:

```bash
curl -i http://localhost:8081/health
```

Result:

```text
HTTP/1.1 200
Content-Type: application/json

{"status":"UP"}
```

**Conclusion:** Java backend is now running successfully on port 8081.

---

# Current Project Status

| Component | Status |
|---|---|
| Ubuntu EC2 | Running |
| MySQL database | Previously configured |
| Java Bus Booking backend | Running – port 8081 |
| PostgreSQL database | Previously configured |
| Python Train Booking backend | Needs restart |
| NGINX | Running |
| HTML frontend | Working |
| CSS frontend | Working |
| JavaScript frontend | Working |
| NGINX gateway health | HTTP 200 |
| Java proxy through NGINX | Pending retest |
| Python proxy through NGINX | Pending retest |

# Next Steps

## Step 1: Restart Python Train Booking Backend

We need to restart the Python application using PostgreSQL database mode.

First, navigate to its directory:

```bash
cd ~/unified-transport-booking-application/backend/train-booking-python
```

Then we will configure the PostgreSQL connection securely and start the application in the background.

## Step 2: Verify Python Backend

Test:

```bash
curl -i http://localhost:8082/health
```

Expected:

```json
{"database":"UP","service":"train-booking","status":"UP"}
```

## Step 3: Test Both Backends Through NGINX

Java:

```bash
curl -i http://localhost:8080/api/bus/health
```

Python:

```bash
curl -i http://localhost:8080/api/train/health
```

Both should return HTTP 200.

## Step 4: Complete Gateway Testing

Test:
- NGINX health.
- Frontend HTML.
- Frontend CSS.
- Frontend JavaScript.
- Java backend through NGINX.
- Python backend through NGINX.

## Step 5: Test Booking Through the Gateway

Submit bus and train booking requests through NGINX and verify that the records are saved in their respective databases.

## Step 6: Test Frontend in Browser

Open:

```text
http://<EC2_PREVIOUS_PUBLIC_IP_REDACTED>:8080/
```

Verify that the booking interface loads and that both Bus and Train booking options work.

---

# Upcoming Learning Phases

After completing the NGINX gateway testing:

1. React frontend.
2. Docker.
3. Docker Compose.
4. Jenkins CI/CD.
5. SonarQube.
6. Nexus Repository.
7. Kubernetes.
8. Terraform.
9. AWS deployment improvements.
10. Monitoring and logging.
