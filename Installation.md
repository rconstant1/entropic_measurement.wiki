# Installation

## Python Version Requirements
- Python 3.8 or newer is required. Older Python versions are not supported.

## Installing with pip
1. Ensure you have pip installed (`python -m ensurepip --upgrade`).
2. Run:
    ```bash
    pip install entropic_measurement
    ```
3. Verify installation:
    ```bash
    python -m entropic_measurement --help
    ```

## Installing from Source
1. Clone the repository:
    ```bash
    git clone https://github.com/rconstant1/entropic_measurement.git
    cd entropic_measurement
    ```
2. (Optional) Create and activate a virtual environment:
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```
3. Install dependencies:
    ```bash
    pip install .
    ```

## Troubleshooting
- If 'pip' or 'python' commands fail, ensure your PATH includes your Python installation.
- For permission errors, try adding `--user` or use a virtual environment.
- If dependencies fail to install, check their documentation for platform-specific requirements or upgrade `pip` (`python -m pip install --upgrade pip`).
- For issues running the module, check your Python version (`python --version`) and environment.

## Further Assistance
See [Issues](https://github.com/rconstant1/entropic_measurement/issues) to report problems or request help.