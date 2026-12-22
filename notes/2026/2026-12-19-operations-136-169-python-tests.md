# Python Train Booking Setup and Tests — Operations 136–169

**Recorded period:** 19 December 2026 onward, based on the terminal timestamp shown in the source exports.<br>
**Sources:** `Unified_Transport_Booking-7.txt` and `Unified_Transport_Booking_-8.txt`

The overlapping accounts of operations 136–145 are consolidated. The more detailed completion evidence is retained for operations 146–169. The source labels both test-file creation and test-case writing as operation 169; this numbering is preserved as supplied. The pytest run remains pending in the latest checkpoint.

**Sensitive detail omitted:** the EC2 private hostname appearing in a terminal prompt was not included.

---

# Unified Transport Booking Platform
## Python Train Booking Service – Practical Notes
### Operations 136–145

**Project:** Unified Transport Booking Platform<br>
**Service:** Train Booking – Python<br>
**EC2 Host:** Ubuntu 26.04.1 LTS<br>
**User:** ubuntu<br>
**Python Version:** 3.14.4<br>
**Project Directory:** `/home/ubuntu/unified-transport-booking/train-booking-python`

---

## Operation 136 – Navigate to Python Project Directory

**Command:**
```bash
cd ~/unified-transport-booking/train-booking-python && pwd
```

**Actual Output:**
```text
/home/ubuntu/unified-transport-booking/train-booking-python
```

**Purpose:**
Navigate to the Train Booking Python project directory and verify the current location.

**Status:** SUCCESS

---

## Operation 137 – Check Python Version

**Command:**
```bash
python3 --version
```

**Actual Output:**
```text
Python 3.14.4
```

**Purpose:**
Identify the installed Python version on the Ubuntu EC2 instance.

**Learning:**
- `python3` invokes the system Python 3 interpreter.
- `--version` displays the installed version.

**Status:** SUCCESS

---

## Operation 138 – Check pip Availability

**Command:**
```bash
python3 -m pip --version
```

**Actual Output:**
```text
/usr/bin/python3: No module named pip
```

**Purpose:**
Check whether pip is available for the system Python installation.

**Finding:**
Python was installed, but pip was not available as a system Python module.

**Learning:**

- pip is Python's package installer.
- It is used to install and manage external Python libraries.
- Python installation does not necessarily mean pip is immediately available.

**Status:** CHECK COMPLETED – pip MISSING

---

## Operation 139 – Check Virtual Environment Support

**Command:**
```bash
python3 -m venv --help
```

**Actual Result:**

Python displayed the virtual environment usage instructions and available options.

**Purpose:**
Verify whether the `venv` module is available.

**Important Options:**

| Option | Purpose |
|---|---|
| `--system-site-packages` | Allows access to system-installed Python packages |
| `--clear` | Clears an existing environment directory |
| `--upgrade` | Upgrades an existing environment |
| `--without-pip` | Creates an environment without pip |
| `--prompt` | Changes the environment prompt |

**Learning:**

`venv` is Python's built-in module for creating isolated virtual environments.

**Status:** SUCCESS

---

## Operation 140 – Initial Virtual Environment Creation Attempt

**Command:**
```bash
python3 -m venv venv
```

**Actual Error:**
```text
The virtual environment was not created successfully because ensurepip is not available.

On Debian/Ubuntu systems, you need to install the python3-venv
package using the following command.

apt install python3.14-venv
```

**Root Cause:**

The required `ensurepip` support was missing.

`ensurepip` is responsible for bootstrapping pip inside a newly created virtual environment.

**Troubleshooting Finding:**

The system identified the missing package:

```text
python3.14-venv
```

**Status:** FAILED – DEPENDENCY MISSING

---

## Operation 141 – Install Python 3.14 Virtual Environment Support

**First Attempt:**
```bash
sudo apt install python3.14-venv
```

Confirmation:
```text
Continue? [Y/n] t
Abort.
```

The installation was aborted because `t` was not a valid confirmation response.

**Second Attempt:**
```bash
sudo apt install python3.14-venv
```

Confirmation:
```text
Continue? [Y/n] y
```

**Actual Installation:**

The following packages were installed:

| Package | Purpose |
|---|---|
| `python3.14-venv` | Python 3.14 virtual environment support |
| `python3-pip-whl` | pip installation wheel |
| `python3-setuptools-whl` | setuptools installation wheel |

**Installation Result:**
```text
Setting up python3-setuptools-whl
Setting up python3-pip-whl
Setting up python3.14-venv
```

The installation completed successfully.

**Learning:**

Ubuntu uses APT to install system packages.

- `sudo`: Executes a command with administrative privileges.
- `apt install`: Installs packages.
- `python3.14-venv`: Provides the necessary support for Python 3.14 virtual environments.

**Status:** SUCCESS

---

## Operation 142 – Create Python Virtual Environment

**Command:**
```bash
python3 -m venv venv
```

**Actual Result:**

No error message was displayed.

**Purpose:**

Create an isolated Python environment named `venv` inside the Train Booking project.

**Expected Project Structure:**
```text
train-booking-python/
└── venv/
```

**Learning:**

The virtual environment contains:
- Its own Python interpreter.
- Its own pip installation.
- Its own site-packages directory.

This helps prevent dependency conflicts between projects.

**Status:** SUCCESS

---

## Operation 143 – Activate Virtual Environment

**Command:**
```bash
source venv/bin/activate
```

**Actual Output:**
```text
(venv) ubuntu@[EC2 private hostname omitted]:~/unified-transport-booking/train-booking-python$
```

**Purpose:**

Activate the Python virtual environment.

**Learning:**

- `source` executes a script in the current shell.
- `venv/bin/activate` activates the environment.
- `(venv)` appears in the terminal prompt after successful activation.

From this point, Python and pip commands use the virtual environment by default.

**Status:** SUCCESS

---

## Operation 144 – Verify Python Version Inside Virtual Environment

**Command:**
```bash
python --version
```

**Actual Output:**
```text
Python 3.14.4
```

**Purpose:**

Verify the Python version being used inside the virtual environment.

**Learning:**

The virtual environment is using Python 3.14.4.

**Status:** SUCCESS

---

## Operation 145 – Verify pip Inside Virtual Environment

**Command:**
```bash
python -m pip --version
```

**Actual Output:**
```text
pip 25.1.1 from /home/ubuntu/unified-transport-booking/train-booking-python/venv/lib/python3.14/site-packages/pip (python 3.14)
```

**Purpose:**

Verify that pip is installed and working inside the virtual environment.

**Important Finding:**

Unlike the initial system-level pip check, pip is now available inside the virtual environment.

**Learning:**

- `python -m pip` invokes pip using the currently selected Python interpreter.
- `pip` is installed inside the project's virtual environment.
- Dependencies installed through this environment will be isolated from system Python.

**Status:** SUCCESS

---

---

### Operation 146 – Verify Python interpreter location

After switching directories and finding that the virtual environment was not active, we returned to the Python project and activated it.

Command:

```bash
which python
```

Actual output:

```text
/home/ubuntu/unified-transport-booking/train-booking-python/venv/bin/python
```

Status: SUCCESS

Learning:

`which python` identifies the Python executable currently selected by the shell.

### Operation 147 – Verify pip executable

Command:

```bash
which pip
```

Actual output:

```text
/home/ubuntu/unified-transport-booking/train-booking-python/venv/bin/pip
```

Status: SUCCESS

### Operation 148 – List installed packages

Command:

```bash
pip list
```

Actual output:

```text
Package Version
------- -------
pip     25.1.1
```

Status: SUCCESS

Learning:

The virtual environment currently contains pip. We will install additional development packages when required.

---

## 3. Operations 149–156: Python Project Structure

### Operation 149 – Inspect project directory

Command:

```bash
ls -la
```

Actual directory structure:

```text
train-booking-python/
├── src/
├── tests/
└── venv/
```

Status: SUCCESS

### Operation 150 – Inspect src directory

Command:

```bash
ls -la src/
```

Actual output showed:

```text
train-booking-python/src/
└── train_booking/
```

Status: SUCCESS

### Operation 151 – Inspect Python package directory

Command:

```bash
ls -la src/train_booking/
```

Initially, the directory was empty.

Status: SUCCESS

### Operation 152 – Inspect tests directory

Command:

```bash
ls -la tests/
```

Initially, the directory was empty.

Status: SUCCESS

### Operation 153 – Create Python package initialization file

Command:

```bash
touch src/train_booking/__init__.py
```

Status: SUCCESS

Purpose:

Create the package initialization file.

Learning:

`__init__.py` identifies the directory as a Python package.

### Operation 154 – Verify initialization file

Command:

```bash
ls -l src/train_booking/
```

Actual output:

```text
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 19 04:18 __init__.py
```

Status: SUCCESS

### Operation 155 – Create booking module

Command:

```bash
touch src/train_booking/booking.py
```

Status: SUCCESS

Learning:

Python modules are generally individual `.py` files containing classes, functions, or other reusable code.

### Operation 156 – Verify Python files

Command:

```bash
ls -l src/train_booking/
```

Actual output:

```text
__init__.py
booking.py
```

Status: SUCCESS

---

## 4. Operations 157–160: Create Python Business Logic

### Operation 157 – Write Train Booking Service

Command:

```bash
cat > src/train_booking/booking.py <<'EOF'
class TrainBookingService:

    def book_ticket(self, source, destination):

        if not source or not source.strip() or not destination or not destination.strip():
            return "Invalid journey details"

        return "Train ticket booked successfully"
EOF
```

Status: SUCCESS

Created source code:

```python
class TrainBookingService:

    def book_ticket(self, source, destination):

        if not source or not source.strip() or not destination or not destination.strip():
            return "Invalid journey details"

        return "Train ticket booked successfully"
```

Concepts learned:

**Class:** A blueprint for creating objects.

**Method:** A function defined inside a class.

**self:** Represents the current object instance.

**Parameters:**
- `source`
- `destination`

**strip():** Removes leading and trailing whitespace.

**not:** Checks whether a value is false or empty.

**return:** Sends a result back to the caller.

### Operation 158 – Inspect Python source code

Command:

```bash
cat src/train_booking/booking.py
```

Result:

The source code matched the implementation created in Operation 157.

Status: SUCCESS

### Operation 159 – First Python import attempt

Command:

```bash
python -c "from train_booking.booking import TrainBookingService; service = TrainBookingService(); print(service.book_ticket('Vijayawada', 'Hyderabad'))"
```

Actual error:

```text
ModuleNotFoundError: No module named 'train_booking'
```

Status: FAILED

Reason:

Our Python source code is inside the `src` directory.

Python did not automatically search this directory for the package.

### Operation 160 – Configure temporary Python module search path

Command:

```bash
export PYTHONPATH=src
```

Status: SUCCESS

Learning:

`PYTHONPATH` tells Python which additional directories to search when importing modules.

Important:

This configuration is temporary for the current shell session.

Later, we will configure proper Python packaging using `pyproject.toml` and editable installation.

---

## 5. Operations 161–165: Execute and Validate Business Logic

### Operation 161 – Test successful booking

Command:

```bash
python -c "from train_booking.booking import TrainBookingService; service = TrainBookingService(); print(service.book_ticket('Vijayawada', 'Hyderabad'))"
```

Actual output:

```text
Train ticket booked successfully
```

Status: SUCCESS

Learning:

The application successfully accepts valid journey details.

### Operation 162 – Test empty source

Command:

```bash
python -c "from train_booking.booking import TrainBookingService; service = TrainBookingService(); print(service.book_ticket('', 'Hyderabad'))"
```

Actual output:

```text
Invalid journey details
```

Status: SUCCESS

Learning:

An empty source is rejected.

### Operation 163 – Test empty destination

Command:

```bash
python -c "from train_booking.booking import TrainBookingService; service = TrainBookingService(); print(service.book_ticket('Vijayawada', ''))"
```

Actual output:

```text
Invalid journey details
```

Status: SUCCESS

Learning:

An empty destination is rejected.

### Operation 164 – Test whitespace-only source

Command:

```bash
python -c "from train_booking.booking import TrainBookingService; service = TrainBookingService(); print(service.book_ticket('   ', 'Hyderabad'))"
```

Actual output:

```text
Invalid journey details
```

Status: SUCCESS

Learning:

A string containing spaces is not treated as valid journey information.

The `strip()` method removes whitespace, leaving an empty string.

### Operation 165 – Test whitespace-only destination

Command:

```bash
python -c "from train_booking.booking import TrainBookingService; service = TrainBookingService(); print(service.book_ticket('Vijayawada', '   '))"
```

Actual output:

```text
Invalid journey details
```

Status: SUCCESS

Learning:

The application correctly rejects a destination containing only whitespace.

---

## 6. Current Python Project Structure

Our current project structure:

```text
train-booking-python/
│
├── src/
│   └── train_booking/
│       ├── __init__.py
│       └── booking.py
│
├── tests/
│
└── venv/
```

### Current business logic

File:

```text
src/train_booking/booking.py
```

Code:

```python
class TrainBookingService:

    def book_ticket(self, source, destination):

        if not source or not source.strip() or not destination or not destination.strip():
            return "Invalid journey details"

        return "Train ticket booked successfully"
```

## 7. Java vs Python Concepts

We already practised similar business logic in the Java Bus Booking application.

| Concept | Java | Python |
|---|---|---|
| Class | `class BusService` | `class TrainBookingService` |
| Method | `bookTicket()` | `book_ticket()` |
| Object | `new BusService()` | `TrainBookingService()` |
| Empty string validation | `StringUtils.isBlank()` | `not value or not value.strip()` |
| Return value | `return` | `return` |
| Unit testing | JUnit | pytest (planned) |
| Build tool | Maven | pip / Python packaging |

Important difference:

Java uses static types, while Python allows dynamic typing.

## 8. Current Validation Results

| Test case | Input | Actual result | Status |
|---|---|---|---|
| Valid booking | Vijayawada → Hyderabad | Train ticket booked successfully | PASS |
| Empty source | `''` | Invalid journey details | PASS |
| Empty destination | `''` | Invalid journey details | PASS |
| Whitespace source | `'   '` | Invalid journey details | PASS |
| Whitespace destination | `'   '` | Invalid journey details | PASS |

All five manually executed test cases passed.

Note: These are manual functional checks, not yet automated pytest tests.

## 9. Important Learning Points

1. Installed Python virtual environment support.
2. Created an isolated Python virtual environment.
3. Activated and verified the virtual environment.
4. Checked Python and pip executable locations.
5. Learned the Python `src` project layout.
6. Created a Python package using `__init__.py`.
7. Created a business logic module.
8. Implemented a Train Booking Service class.
9. Learned Python's `strip()` method.
10. Learned how `PYTHONPATH` affects Python imports.
11. Executed Python code directly using `python -c`.
12. Tested valid, empty, and whitespace-only inputs.

## 10. Next Learning Checkpoint – Operation 166 Onward

Our next steps:

| Operation | Planned activity |
|---|---|
| 166 | Test `None` as source |
| 167 | Test `None` as destination |
| 168 | Review business logic validation |
| 169 | Introduce automated testing concepts |
| 170 | Install pytest inside virtual environment |
| 171 onward | Create automated tests in `tests/test_booking.py` |
| Later | Execute pytest and analyse test results |
| Later | Configure `pyproject.toml` |
| Later | Practise editable installation using pip |
| Later | Prepare Python service for GitHub and Docker |

### Important comparison

In our Java project, we used JUnit to automate tests.

Now we will learn the equivalent testing workflow in Python using pytest.

**Our learning objective:** Understand how Python developers write, execute, debug, and automate unit tests before integrating the application into Jenkins CI/CD.

---

**Current checkpoint: Operation 165 completed successfully.**

**Next pending operation: 166 – Test `None` as source.**

# Python Train Booking – Pytest Setup and Test Case Preparation
## Operations 167–169

**Project:** Unified Transport Booking Platform<br>
**Component:** Python Train Booking Service<br>
**Working directory:** `~/unified-transport-booking/train-booking-python`<br>
**Python version:** 3.14.4<br>
**Virtual environment:** `venv`

---

### Operation 167 – Install pytest

**Command executed:**
```bash
python -m pip install pytest
```

**Purpose:**

Installed pytest, a Python testing framework used to execute automated tests and verify application functionality.

**Installation result:**

Successfully installed:

- pytest 9.2.0
- iniconfig 2.3.1
- packaging 26.4
- pluggy 1.7.0
- pygments 2.21.0

**Result:** Successful.

---

### Operation 168 – Verify pytest installation

**Command executed:**
```bash
python -m pytest --version
```

**Actual output:**
```text
pytest 9.2.0
```

**Purpose:**

Verified that pytest was installed correctly and could be executed through the active Python virtual environment.

**Result:** Successful.

---

### Operation 169 – Create the test file

**Command executed:**
```bash
touch tests/test_booking.py
```

**Purpose:**

Created a Python test file inside the `tests` directory.

The filename follows pytest's default test discovery convention: files beginning with `test_`.

**Result:** Successful.

---

### Operation 169 – Write automated test cases

**Command executed:**
```bash
cat > tests/test_booking.py <<'EOF'
from train_booking.booking import TrainBookingService


def test_successful_booking():
    service = TrainBookingService()
    assert service.book_ticket("Vijayawada", "Hyderabad") == "Train ticket booked successfully"


def test_empty_source():
    service = TrainBookingService()
    assert service.book_ticket("", "Hyderabad") == "Invalid journey details"


def test_empty_destination():
    service = TrainBookingService()
    assert service.book_ticket("Vijayawada", "") == "Invalid journey details"


def test_whitespace_source():
    service = TrainBookingService()
    assert service.book_ticket("   ", "Hyderabad") == "Invalid journey details"


def test_whitespace_destination():
    service = TrainBookingService()
    assert service.book_ticket("Vijayawada", "   ") == "Invalid journey details"


def test_none_source():
    service = TrainBookingService()
    assert service.book_ticket(None, "Hyderabad") == "Invalid journey details"
EOF
```

**Purpose:**

Created six automated test cases for `TrainBookingService`.

**Test cases created:**

| No. | Test function | Scenario | Expected result |
|---|---|---|---|
| 1 | `test_successful_booking()` | Valid source and destination | Booking successful |
| 2 | `test_empty_source()` | Empty source | Invalid journey details |
| 3 | `test_empty_destination()` | Empty destination | Invalid journey details |
| 4 | `test_whitespace_source()` | Source contains spaces | Invalid journey details |
| 5 | `test_whitespace_destination()` | Destination contains spaces | Invalid journey details |
| 6 | `test_none_source()` | Source is `None` | Invalid journey details |

**Important Python testing concepts:**

- `def test_...()` – pytest discovers functions whose names begin with `test_`.
- `assert` – compares the actual result with the expected result.
- `TrainBookingService()` – creates an instance of the application service.
- `book_ticket()` – calls the business logic being tested.

---

### Verify the test file

**Command executed:**
```bash
cat tests/test_booking.py
```

**Actual result:**

The complete test file was displayed successfully, confirming that all six test functions were written.

**Result:** Successful.

---

## Current Project Structure

```text
train-booking-python/
│
├── src/
│   └── train_booking/
│       ├── __init__.py
│       └── booking.py
│
├── tests/
│   └── test_booking.py
│
└── venv/
```

## Current Progress

| Item | Status |
|---|---|
| Python virtual environment | Completed |
| pytest installation | Completed |
| pytest version verification | Completed |
| Test directory | Completed |
| Test file creation | Completed |
| Six automated test cases | Written |
| Execute pytest tests | Pending |
| Verify all six tests pass | Pending |

## Next Operation – Run automated tests

**Command:**
```bash
PYTHONPATH=src python -m pytest -v
```

**Purpose:**

- `PYTHONPATH=src` makes the application package available to Python.
- `python -m pytest` runs pytest using the active virtual environment.
- `-v` displays the individual test names and their results.

**Expected result if all tests pass:**
```text
6 passed
```

This is an expected result, not yet an actual test result. The tests must be executed to confirm it.

---

## Learning Outcome

We have moved from manual Python testing to automated testing.

Previously, we manually executed individual booking scenarios using Python commands. Now, we have prepared six reusable pytest test cases.

This is useful in DevOps because automated tests can later be integrated into:

1. GitHub workflows.
2. Jenkins Freestyle projects.
3. Jenkins Pipeline (`Jenkinsfile`).
4. CI/CD build and deployment pipelines.

**Current stopping point:** Six pytest test cases have been created but have not yet been executed.
