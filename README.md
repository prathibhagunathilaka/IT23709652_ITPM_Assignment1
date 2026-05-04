 Test Automation Project (Playwright + Excel)
 Project Overview

This project automates transliteration test cases using Python Playwright.

The system reads test data from an Excel file, sends Singlish input to a web-based chat translator, captures the translated Sinhala output, and automatically compares it with the expected output to generate PASS / FAIL results.

 Objective

To test the accuracy of the Chat Sinhala transliteration system available at:

https://www.pixelssuite.com/chat-translator

The automation helps evaluate whether Singlish inputs are correctly converted into Sinhala output.

⚙️ Technologies Used
Python 3.14+
Playwright
openpyxl
 Project Structure
test_automation/
│
├── test_automation.py              # Main automation script
├── Assignment 1 - Test cases.xlsx  # Excel test data file
├── requirements.txt                # Python dependencies
├── README.md                       # Project documentation
 Installation Steps
 Install dependencies

Run this command in Command Prompt:

py -m pip install -r requirements.txt

If needed, manually install:

py -m pip install playwright openpyxl
  Install Playwright browsers
playwright install
 How to Run the Project

Navigate to the project folder and run:

python test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator"
 Output Behavior

After execution:

Excel file will be automatically updated
Actual Output column will be filled
Status column will show PASS or FAIL
Results are based on comparison with expected output