# Python Cross-Version Testing — Operations 167–197

**Recorded period:** 19 December 2026, based on the project session notes.<br>
**Source:** `Unified_Transport_Booking_-9.txt`

This continuation updates the earlier note where the Python 3.14 pytest run was pending. Repeated operations 136–166 are not copied again. The exports reuse operation number 194 for separate actions; that numbering is retained and clarified in context.

---

### Operation 167 – Install pytest

```bash
python -m pip install pytest
```

Installed:
- pytest 9.2.0
- iniconfig 2.3.1
- packaging 26.4
- pluggy 1.7.0
- pygments 2.21.0

### Operation 168 – Verify pytest version

```bash
python -m pytest --version
```

**Result:**

```text
pytest 9.2.0
```

### Operation 169 – Create the test file

```bash
touch tests/test_booking.py
```

Test file:

`tests/test_booking.py`

```python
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
```

### Operation 170 – Execute pytest

```bash
PYTHONPATH=src python -m pytest -v
```

**Actual result:**

```text
collected 6 items

tests/test_booking.py::test_successful_booking PASSED
tests/test_booking.py::test_empty_source PASSED
tests/test_booking.py::test_empty_destination PASSED
tests/test_booking.py::test_whitespace_source PASSED
tests/test_booking.py::test_whitespace_destination PASSED
tests/test_booking.py::test_none_source PASSED

6 passed in 0.01s
```

**Conclusion:** All six tests passed using Python 3.14.4.

---

---

## 4. Check Available Python Versions (Operations 171–175)

### Operation 171 – Check installed Python executables

```bash
ls -1 /usr/bin/python3*
```

**Result:**

```text
/usr/bin/python3
/usr/bin/python3.14
```

### Operation 172 – Check Ubuntu version

```bash
cat /etc/os-release
```

**Result:**
- Ubuntu 26.04.1 LTS
- Codename: `resolute`

### Operation 173 – Check Python 3.12 and 3.13 packages

```bash
apt-cache policy python3.12 python3.13
```

**Result:** Unable to locate packages.

### Operation 174 – Update Ubuntu package lists

```bash
sudo apt update
```

**Result:** Package lists updated successfully.

### Operation 175 – Check package availability again

```bash
apt-cache policy python3.12 python3.13
```

**Result:** Python 3.12 and 3.13 packages were still unavailable through the configured Ubuntu repositories.

**Learning:** We decided to use `pyenv` to manage multiple Python versions.

---

## 5. Install pyenv and Python 3.12 (Operations 176–188)

### Operation 176 – Install Python build dependencies

```bash
sudo apt install -y build-essential curl git libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev libffi-dev liblzma-dev tk-dev xz-utils
```

**Result:** Required build dependencies installed successfully.

### Operation 177 – Check GCC version

```bash
gcc --version
```

**Result:** GCC 15.2.0

### Operation 178 – Download pyenv

```bash
git clone https://github.com/pyenv/pyenv.git ~/.pyenv
```

**Result:** Repository cloned successfully.

### Operation 179 – Deactivate the original virtual environment

```bash
deactivate
```

**Result:** Original Python 3.14 virtual environment deactivated.

### Operation 180 – Configure pyenv in `.bashrc`

Added:

```bash
# pyenv configuration
export PYENV_ROOT="$HOME/.pyenv"
[[ -d "$PYENV_ROOT/bin" ]] && export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init - bash)"
```

### Operation 181 – Reload shell configuration

```bash
source ~/.bashrc
```

**Result:** Configuration loaded successfully.

### Operation 182 – Verify pyenv

```bash
pyenv --version
```

**Result:**

```text
pyenv 2.9.1-9-g2cd1a425
```

### Operation 183 – List available Python 3.12 and 3.13 versions

```bash
pyenv install --list | grep -E '^[[:space:]]+3\.(12|13)\.'
```

**Result:** Available stable versions included Python 3.12.16 and Python 3.13.18.

### Operation 184 – Install Python 3.12.16

```bash
pyenv install 3.12.16
```

**Result:**

```text
Installed Python-3.12.16 to /home/ubuntu/.pyenv/versions/3.12.16
```

### Operation 185 – Check pyenv versions

```bash
pyenv versions
```

**Actual result:**

```text
* system (set by /home/ubuntu/.pyenv/version)
  3.12.16
```

### Operation 186 – Select Python 3.12.16

```bash
pyenv shell 3.12.16
```

**Result:** Python 3.12.16 selected for the current shell.

### Operation 187 – Verify Python version

```bash
python --version
```

**Result:**

```text
Python 3.12.16
```

### Operation 188 – Verify pip version

```bash
python -m pip --version
```

**Result:**

```text
pip 25.0.1
```

---

## 6. Create Python 3.12 Virtual Environment (Operations 189–194)

### Operation 189 – Navigate to the Python project

```bash
cd ~/unified-transport-booking/train-booking-python
```

### Operation 190 – Create Python 3.12 virtual environment

```bash
python -m venv venv312
```

**Result:** Successfully created `venv312`.

### Operation 191 – Activate Python 3.12 virtual environment

```bash
source venv312/bin/activate
```

**Result:** Activated the new environment.

Terminal prompt:

```text
((venv312) ) ubuntu@[EC2 private hostname redacted]
```

### Operation 192 – Verify Python version

```bash
python --version
```

**Actual result:**

```text
Python 3.12.16
```

### Operation 193 – Verify pip version

```bash
python -m pip --version
```

**Actual result:**

```text
pip 25.0.1 from /home/ubuntu/unified-transport-booking/train-booking-python/venv312/lib/python3.12/site-packages/pip (python 3.12)
```

### Operation 194 – Install pytest in Python 3.12 environment

```bash
python -m pip install pytest
```

**Actual result:**

```text
Successfully installed iniconfig-2.3.1 packaging-26.4 pluggy-1.7.0 pygments-2.21.0 pytest-9.2.0
```

**Conclusion:** Pytest 9.2.0 is now installed inside the Python 3.12 virtual environment.

The six tests have not yet been executed under Python 3.12.

---

# 7. Current Project Structure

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
├── venv/
│   └── Python 3.14 virtual environment
│
└── venv312/
    └── Python 3.12 virtual environment
```

# 8. Current Environment Status

| Component | Version / Status |
|---|---|
| Ubuntu | 26.04.1 LTS |
| System Python | 3.14.4 |
| pyenv | 2.9.1-9-g2cd1a425 |
| Additional Python | 3.12.16 |
| Python 3.14 virtual environment | Created |
| Python 3.12 virtual environment | Created and activated |
| pip in Python 3.12 | 25.0.1 |
| pytest in Python 3.12 | 9.2.0 |
| Application code | Created |
| Test cases | 6 |
| Python 3.14 test result | 6 passed |
| Python 3.12 test result | Pending |

# 9. Next Steps

Continue from Operation 195.

**Operation 195 – Run the same six tests using Python 3.12.**

```bash
PYTHONPATH=src python -m pytest -v
```

Expected purpose:
- Confirm that the same application works on Python 3.12.
- Confirm that all six existing tests pass.
- Avoid duplicating application code for different Python versions.

After that:

1. Install Python 3.13.18 using pyenv.
2. Create a separate `venv313` virtual environment.
3. Install pytest in that environment.
4. Run the same six tests using Python 3.13.
5. Compare test results across Python 3.12, 3.13, and 3.14.
6. Continue with the agreed application preparation work.

**Important:** Python 3.15 should only be included when a suitable stable release is available.

---

## Final Learning Summary

Through Operations 136–194, we practised:

- Python virtual environments.
- Python package installation using pip.
- Python package import paths and `PYTHONPATH`.
- Python application structure.
- Manual application validation.
- Automated unit testing using pytest.
- Ubuntu package management.
- Installing Python build dependencies.
- Managing Python versions using pyenv.
- Creating separate virtual environments for different Python versions.
- Preparing a Python application for cross-version compatibility testing.

**Current stopping point:** Python 3.12 virtual environment is active, and pytest is installed. The next operation is to execute the six tests under Python 3.12.

---

# Python Train Booking – Operations Notes

**Project:** Unified Transport Booking Platform<br>
**Component:** Train Booking – Python<br>
**EC2 Host:** `ubuntu@[EC2 private hostname redacted]`<br>
**Project Directory:** `~/unified-transport-booking/train-booking-python`

## 1. Python 3.13 Test Verification

**Environment:** Python 3.13.18<br>
**Virtual environment:** `venv313`

### Operation 194 – Verify pytest installation

Command:
```bash
python -m pytest --version
```

Actual output:
```text
pytest 9.2.0
```

Result: pytest was installed successfully.

### Operation 195 – Execute Python unit tests using Python 3.13

Command:
```bash
PYTHONPATH=src python -m pytest -v
```

Actual output:
```text
platform linux -- Python 3.13.18
collected 6 items

tests/test_booking.py::test_successful_booking PASSED
tests/test_booking.py::test_empty_source PASSED
tests/test_booking.py::test_empty_destination PASSED
tests/test_booking.py::test_whitespace_source PASSED
tests/test_booking.py::test_whitespace_destination PASSED
tests/test_booking.py::test_none_source PASSED

6 passed in 0.02s
```

Result: All six tests passed on Python 3.13.18.

## 2. Python 3.12 Test Verification

### Operation 196 – Activate Python 3.12 virtual environment

Command:
```bash
source venv312/bin/activate
```

Actual prompt:
```text
((venv312) ) ubuntu@[EC2 private hostname redacted]:~/unified-transport-booking/train-booking-python$
```

Result: Python 3.12 virtual environment activated successfully.

### Operation 197 – Execute Python unit tests using Python 3.12

Command:
```bash
PYTHONPATH=src python -m pytest -v
```

Actual output:
```text
platform linux -- Python 3.12.16
collected 6 items

tests/test_booking.py::test_successful_booking PASSED
tests/test_booking.py::test_empty_source PASSED
tests/test_booking.py::test_empty_destination PASSED
tests/test_booking.py::test_whitespace_source PASSED
tests/test_booking.py::test_whitespace_destination PASSED
tests/test_booking.py::test_none_source PASSED

6 passed in 0.01s
```

Result: All six tests passed on Python 3.12.16.

---

## 3. Overall Python Compatibility Results

We have tested the same Train Booking application and the same six unit tests across three Python versions.

| Python Version | Virtual Environment | Tests Passed | Result |
|---|---|---:|---|
| Python 3.12.16 | `venv312` | 6/6 | PASS |
| Python 3.13.18 | `venv313` | 6/6 | PASS |
| Python 3.14.4 | `venv` | 6/6 | PASS |

**Total successful test executions:** 18<br>
**Failed tests:** 0

## 4. What We Learned

1. How to install multiple Python versions using pyenv.
2. How to create separate virtual environments for different Python versions.
3. How to activate and switch between virtual environments.
4. How to install pytest inside a virtual environment.
5. How to execute Python unit tests.
6. How to verify application compatibility across multiple Python versions.
7. How to reuse the same source code and test cases across different Python versions.

## 5. Current Project Status

Completed:
- Python 3.12 installation and virtual environment.
- Python 3.13 installation and virtual environment.
- Python 3.14 system Python environment.
- Train Booking service implementation.
- Six unit tests.
- Successful testing across all three Python versions.

Pending:
- Python project packaging configuration.
- REST API implementation.
- Database integration.
- Integration testing.
- Frontend integration.
- README and project documentation.

**Important:** We do not need three copies of the Python application. The same application source code and tests work across Python 3.12, 3.13, and 3.14.

---

**Checkpoint:** Python compatibility testing completed successfully. We can proceed to the next application development stage.
