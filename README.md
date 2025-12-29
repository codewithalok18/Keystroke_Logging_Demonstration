# Keystroke Logging Demonstration

## Project Overview

The **Keystroke Logging Demonstration** project provides hands-on exposure to how keyboard input events are captured at the operating system level. This project is designed strictly for **educational and defensive cybersecurity learning**.

The goal of this project is to help learners understand how keystroke-based attacks work so that such threats can be **identified, analyzed, and prevented** in real-world environments.

The application captures the following keyboard events:

- **Key Press**
- **Key Hold**
- **Key Release**

All captured data is stored in both **JSON format** for structured analysis and **text format** for human-readable interpretation. A **Tkinter-based GUI** is included to ensure ethical and controlled execution.

---

## Key Features

- Real-time keystroke monitoring  
- Captures key press, hold, and release events  
- Supports alphanumeric and special keys  
- JSON-based structured logging  
- Text-based readable logs  
- GUI-controlled execution using Tkinter  
- Ethical and educational implementation  

---

## Technologies Used

- **Python (3.10 or higher)**
- **pynput**
- **Tkinter**
- **JSON**
- **File Handling**

---

## Folder & File Structure

Keystroke_Logging_Demonstration/
│
├── keylogger.py # Core keystroke logging logic
├── keylogger_gui.py # GUI-based execution using Tkinter
├── logs.json # Sample JSON output (demo data)
├── logs.txt # Sample text output (demo data)
├── requirements.txt # Project dependencies
├── README.md # Project documentation

yaml
Copy code

> Note: The `logs.json` and `logs.txt` files contain **only sample data** for demonstration purposes.

---

## Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/codewithalok18/Keystroke_Logging_Demonstration.git
2. Navigate to the project directory
bash
Copy code
cd Keystroke_Logging_Demonstration
3. Install dependencies
bash
Copy code
pip install pynput
4. Run the keylogger (CLI version)
bash
Copy code
python keylogger.py
5. Run the GUI version
bash
Copy code
python keylogger_gui.py
Learning Outcomes
Understanding system-level keyboard event handling

Awareness of keystroke-based cyber threats

Experience with structured logging using JSON

Practical exposure to GUI-based cybersecurity tools

Improved understanding of ethical hacking principles

Ethical Notice
⚠️ This project is created strictly for educational purposes.
It must only be used in controlled environments with proper authorization.

Unauthorized use of keylogging techniques is illegal and unethical.

Internship Information
This project was developed as part of a Cybersecurity Internship conducted by Edunet Foundation under the VOIS for Tech Program, supported by AICTE.

Internship Duration: December 2025 – January 2026

Internship Mode: Project-based learning with mentor guidance

The project follows all internship guidelines and ethical cybersecurity standards.

Author
codewithalok18
Cybersecurity Intern