# IT3040 – ITPM Assignment 1 (Option 2) - Automation UI

This project contains the automated test script for verifying the image preview functionality on the [PixelsSuite](https://www.pixelssuite.com) website.

## Project Structure

- `image_preview_test.py`: The main Playwright automation script.
- `sample.png`: The input image used for the automated test.
- `execution_results.csv`: Log of the test execution results.
- `results/`: Directory containing screenshots of the test execution.

## Prerequisites

- Python 3.11 or 3.12
- `pip` (Python package installer)

## Installation

1.  **Navigate to the project directory:**
    ```bash
    cd IT23571020
    ```

2.  **Set up a virtual environment (if not already present):**
    ```bash
    python3 -m venv venv
    ```

3.  **Activate the virtual environment:**
    - On Windows:
      ```bash
      venv\Scripts\activate
      ```
    - On macOS/Linux:
      ```bash
      source venv/bin/activate
      ```

4.  **Install dependencies:**
    ```bash
    pip install playwright openpyxl
    ```

5.  **Install Playwright browsers:**
    ```bash
    playwright install chromium
    ```

## Running the Tests

To run the automated preview test for the PNG converter, use the following command:

```bash
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --slow-mo-ms 2000
```

### Command Arguments:
- `--url`: The PixelsSuite tool URL to test (default: https://www.pixelssuite.com/convert-to-png).
- `--png`: Path to the input PNG file (default: `sample.png`).
- `--slow-mo-ms`: Slows down the execution by the specified milliseconds (useful for observation).
- `--headless`: Run the browser in the background (no UI).

## Checking Results

- **CSV Report:** Open `execution_results.csv` to see the pass/fail status and metadata.
- **Screenshots:** View the `results/` folder for the `preview_pass.png` screenshot taken during the test.
