# Database Integration — Java/MySQL Persistence and Python/PostgreSQL — 19 December 2026

**Source:** `Unified_Transport_Booking_Applica-13.txt`

This continuation updates earlier notes where Java database persistence and Python/PostgreSQL integration were pending. Database passwords are entered interactively or read from environment variables; no credential values are included here. EC2 network identifiers and personal test customer names are redacted.

---

### 7. Java and MySQL Integration

Configured the Java application using environment variables:

- DB_ENABLED
- DB_PASSWORD
- DB_URL
- DB_USERNAME

Started the Java application with database mode enabled.

Verified:
- Health endpoint.
- Bus routes endpoint.
- Successful booking insertion.
- Invalid booking rejection.
- Minimum seat validation.
- Maximum seat validation.

API tests: 11/11 expected status codes.

Verified the inserted records directly using MySQL.

Three booking records were successfully inserted.

Restarted the Java application and queried MySQL again.

Result: All three records remained in the database.

**Java + MySQL integration and persistence successfully verified.**

---

# Python Train Booking – PostgreSQL Integration

## 1. Project Environment

**EC2 Server**
- OS: Ubuntu 26.04.1 LTS
- Private IP: <EC2_PRIVATE_IP_REDACTED>
- User: ubuntu

**Project location:**
```bash
~/unified-transport-booking-application
```

**Python application:**
```text
backend/train-booking-python/
```

**Application port:** 8082

**Database:** PostgreSQL 18.7

---

## 2. Python Environment Verification

Verified Python:
```bash
python3 --version
```

Verified pip:
```bash
python3 -m pip --version
```

Verified pytest:
```bash
pytest --version
```

Created Python virtual environment:
```bash
python3 -m venv backend/train-booking-python/venv
```

Activated virtual environment:
```bash
source backend/train-booking-python/venv/bin/activate
```

Installed application and development dependencies:
```bash
python -m pip install -e "./backend/train-booking-python[dev]"
```

Installed dependencies included:
- Flask
- Flask-SQLAlchemy
- SQLAlchemy
- Psycopg
- Pytest

### Unit test execution

```bash
python -m pytest
```

Result:
```text
9 passed
```

**Status: Python unit tests successful.**

---

## 3. Python Application Structure

Application directory:
```text
backend/train-booking-python/
├── pyproject.toml
├── src/
│   └── train_booking/
│       ├── __init__.py
│       ├── __main__.py
│       ├── app.py
│       ├── models.py
│       └── service.py
├── tests/
└── venv/
```

Important application files:

**app.py**
- Creates Flask application.
- Configures database connection.
- Implements health endpoint.
- Implements train listing endpoint.
- Implements booking endpoint.
- Handles database and validation errors.

**models.py**
- Defines the TrainBooking database model.
- Maps Python fields to PostgreSQL columns.
- Converts database records into API JSON responses.

**__main__.py**
- Starts Flask.
- Uses port 8082 by default.

---

## 4. Python Demo Mode Testing

Before connecting PostgreSQL, we tested the Python application in demo mode.

Endpoints tested:

```text
GET  /health
GET  /api/trains
POST /api/bookings
```

We tested:
- Health endpoint.
- Train listing.
- Valid booking.
- Minimum seats.
- Maximum seats.
- Zero seats.
- Seven seats.
- Same source and destination.
- Invalid journey date.
- Missing customer name.
- Invalid JSON.
- Other required-field validations.

Result:

**16/16 expected API test outcomes passed.**

---

## 5. PostgreSQL Installation

Installed PostgreSQL:
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib -y
```

Checked PostgreSQL service:
```bash
sudo systemctl status postgresql
```

The umbrella service showed:
```text
active (exited)
```

This is normal for the PostgreSQL service wrapper.

Checked actual PostgreSQL cluster:
```bash
sudo pg_lsclusters
```

Verified:
- PostgreSQL version: 18
- Cluster: main
- Port: 5432
- Status: online
- Owner: postgres

Checked version:
```bash
psql --version
```

Result:
```text
PostgreSQL 18.7
```

---

## 6. PostgreSQL Database and User Creation

Connected as PostgreSQL administrator:
```bash
sudo -u postgres psql
```

Created database:
```sql
CREATE DATABASE train_booking;
```

Created application user:
```sql
CREATE USER train_user WITH LOGIN;
```

Configured password securely:
```sql
\password train_user
```

Granted database access:
```sql
GRANT ALL PRIVILEGES ON DATABASE train_booking TO train_user;
```

Granted schema access:
```sql
GRANT USAGE ON SCHEMA public TO train_user;
```

Connected to the database:
```sql
\c train_booking
```

Exited:
```sql
\q
```

---

## 7. PostgreSQL Table Creation

Inspected the project's database initialization file:

```text
databases/postgresql/init.sql
```

The file contains the following table definition:

```sql
CREATE TABLE IF NOT EXISTS train_bookings (
    id SERIAL PRIMARY KEY,
    customer_name VARCHAR(120) NOT NULL,
    source VARCHAR(120) NOT NULL,
    destination VARCHAR(120) NOT NULL,
    journey_date DATE NOT NULL,
    seats INTEGER NOT NULL CHECK (seats BETWEEN 1 AND 6),
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Initially, PostgreSQL could not access the schema file because the project was inside `/home/ubuntu`, which is not accessible to the postgres operating-system user.

We investigated directory permissions:

```bash
namei -l /home/ubuntu/unified-transport-booking-application/databases/postgresql/init.sql
```

Copied the SQL file into `/tmp`:

```bash
cp ~/unified-transport-booking-application/databases/postgresql/init.sql /tmp/train-booking-init.sql
```

Executed the SQL file:

```bash
sudo -u postgres psql -d train_booking -f /tmp/train-booking-init.sql
```

Result:
```text
CREATE TABLE
```

**The train_bookings table was created successfully.**

---

## 8. PostgreSQL Permissions

Granted table permissions:

```bash
sudo -u postgres psql -d train_booking -c "GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO train_user;"
```

Granted sequence permissions:

```bash
sudo -u postgres psql -d train_booking -c "GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO train_user;"
```

Sequence permissions are important because the table uses:

```sql
id SERIAL PRIMARY KEY
```

PostgreSQL uses a sequence to generate automatic IDs.

---

## 9. Database Table Verification

Listed tables:

```bash
sudo -u postgres psql -d train_booking -c "\dt"
```

Verified table structure:

```bash
sudo -u postgres psql -d train_booking -c "\d train_bookings"
```

Confirmed columns:
- id
- customer_name
- source
- destination
- journey_date
- seats
- status
- created_at

Also verified the primary key and seats constraint.

---

## 10. Application Database User Verification

Connected using the application database user:

```bash
psql -h localhost -U train_user -d train_booking -W
```

Entered the password interactively.

Verified table access:

```sql
\dt
```

Confirmed that train_user could access the train_bookings table.

Exited:

```sql
\q
```

---

## 11. Psycopg Driver Verification

Verified the PostgreSQL Python driver:

```bash
~/unified-transport-booking-application/backend/train-booking-python/venv/bin/python -c "import psycopg; print('Psycopg version:', psycopg.__version__)"
```

Result:
```text
Psycopg version: 3.3.10
```

---

## 12. Secure Database Password Configuration

Read the PostgreSQL password interactively:

```bash
read -rsp "Enter PostgreSQL train_user password: " DB_PASSWORD; echo
export DB_PASSWORD
```

Constructed the SQLAlchemy database URL:

```bash
export DATABASE_URL="$(~/unified-transport-booking-application/backend/train-booking-python/venv/bin/python -c 'import os; from urllib.parse import quote_plus; print("postgresql+psycopg://train_user:" + quote_plus(os.environ["DB_PASSWORD"]) + "@localhost:5432/train_booking")')"
```

Verified that the variable was configured without displaying its value:

```bash
echo "DATABASE_URL configured: ${DATABASE_URL:+YES}"
```

Result:
```text
DATABASE_URL configured: YES
```

---

## 13. SQLAlchemy Database Connectivity Test

Executed:

```bash
~/unified-transport-booking-application/backend/train-booking-python/venv/bin/python -c "from sqlalchemy import create_engine, text; import os; engine=create_engine(os.environ['DATABASE_URL']); conn=engine.connect(); print('PostgreSQL connection: SUCCESS'); print('Database test:', conn.execute(text('SELECT current_database(), current_user')).fetchone()); conn.close(); engine.dispose()"
```

Result:
```text
PostgreSQL connection: SUCCESS
Database test: ('train_booking', 'train_user')
```

This confirmed:
- Python can connect to PostgreSQL.
- Psycopg driver works.
- SQLAlchemy works.
- Database authentication works.
- Database permissions are sufficient.

---

## 14. Flask Application Started in PostgreSQL Mode

Started the Python application:

```bash
~/unified-transport-booking-application/backend/train-booking-python/venv/bin/python -m train_booking
```

Application started successfully:

```text
Running on http://127.0.0.1:8082
Running on http://<EC2_PRIVATE_IP_REDACTED>:8082
```

The application was configured to use PostgreSQL through DATABASE_URL.

Kept this terminal running and used another SSH terminal for API testing.

---

## 15. Python + PostgreSQL API Integration Testing

Executed the API test batch.

### Test 1: Health endpoint

```bash
curl -i http://localhost:8082/health
```

Result:
```text
HTTP 200
database: UP
status: UP
```

### Test 2: Train listing

```bash
curl -i http://localhost:8082/api/trains
```

Result:
```text
HTTP 200
```

Returned three trains:
- TRAIN-201: Nellore → Chennai
- TRAIN-202: Vijayawada → Hyderabad
- TRAIN-203: Chennai → Bengaluru

### Test 3: Valid booking

Srinivas:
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
```text
HTTP 201
bookingId: 1
status: CONFIRMED
```

### Test 4: Minimum seats

```text
1 seat
HTTP 201
bookingId: 2
```

### Test 5: Maximum seats

```text
6 seats
HTTP 201
bookingId: 3
```

### Test 6: Zero seats

```text
HTTP 400
```

### Test 7: Seven seats

```text
HTTP 400
```

### Test 8: Same source and destination

```text
HTTP 400
```

### Test 9: Invalid date format

```text
HTTP 400
```

### Test 10: Final health check

```text
HTTP 200
database: UP
```

**Result: 10/10 expected API test outcomes passed.**

---

## 16. Direct PostgreSQL Record Verification – Latest Operation

Executed:

```bash
psql -h localhost -U train_user -d train_booking -c "SELECT * FROM train_bookings ORDER BY id;"
```

Entered the PostgreSQL password interactively.

Database returned:

| ID | Customer | Source | Destination | Journey date | Seats | Status |
|---|---|---|---|---|---:|---|
| 1 | Test User | Nellore | Chennai | 2026-12-25 | 2 | CONFIRMED |
| 2 | Test User | Nellore | Chennai | 2026-12-26 | 1 | CONFIRMED |
| 3 | Test User | Vijayawada | Hyderabad | 2026-12-27 | 6 | CONFIRMED |

PostgreSQL also returned the created_at timestamps for all three records.

Result:
```text
(3 rows)
```

**This confirms that the Python API successfully inserted three booking records into PostgreSQL.**

---

# 17. Current Project Progress

| Component | Status |
|---|---|
| Python environment | Completed |
| Python dependencies | Completed |
| Python unit tests | 9/9 passed |
| Python demo API tests | 16/16 passed |
| PostgreSQL installation | Completed |
| Database creation | Completed |
| Database user creation | Completed |
| Table creation | Completed |
| Database permissions | Completed |
| Psycopg installation | Completed |
| SQLAlchemy connection | Successful |
| Flask + PostgreSQL integration | Successful |
| PostgreSQL API tests | 10/10 passed |
| Direct database record verification | Successful |
| Restart and persistence test | Pending |

---

# 18. What We Have Achieved

We now have two independently working backend applications with database integration.

### Java Bus Booking
```text
Java Spring Boot
       |
       v
    REST API
       |
       v
      JDBC
       |
       v
      MySQL
```

### Python Train Booking
```text
Python Flask
       |
       v
    REST API
       |
       v
  SQLAlchemy
       |
       v
   Psycopg
       |
       v
  PostgreSQL
```

Both applications have successfully inserted booking records into their respective databases.

**Next milestone: Verify persistence after restarting the Python application.**
