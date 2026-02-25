🛠️ Windows Driver Enumeration Tool

A modern GUI-based Windows Driver Enumeration Tool built using Python, Tkinter, and WMI (Windows Management Instrumentation).

This tool allows users to fetch, view, search, analyze, and export detailed Windows driver information in an organized and visually enhanced interface.


📌 Project Overview

The Windows Driver Enumeration Tool is designed to:

1.Enumerate all system drivers
2.Display driver status (Running, Stopped, Paused)
3.Provide detailed driver metadata
4.Allow real-time search & filtering
5.Export driver logs to a file
6.Provide a clean, modern dark-themed GUI
7.This project demonstrates knowledge of:

Windows internals

1.System-level enumeration
2.GUI application development
3.File handling & logging

Python object handling & filtering logic

🚀 Features
🔍 Driver Enumeration

Fetches drivers using Win32_SystemDriver via WMI

Displays:

1.Name
2.Display Name
3.Path
4.State
5.Start Mode
6.Service Type

🎨 Visual Status Highlighting

Drivers are color-coded:
🟢 Running
🟡 Paused
🔴 Stopped / Error

🔎 Real-Time Search

Filter by:
1.Driver Name
2.State
3.Service Type

📄 Detailed Driver Information

1.On selecting a driver, displays:
2.Description
3.Dependencies
4.Error Control
5.Load Order Group

💾 Export Logs

Saves driver information to a timestamped .txt file

Automatically creates a logs/ directory

Organized output format


🖥️ Tech Stack
Technology	      Purpose
Python	          Core programming language
Tkinter	          GUI development
ttk	              Themed UI components
WMI	              Windows driver enumeration
OS & Datetime	    Logging & file handling

📂 Project Structure
Drive_Enumeration_Tool/
│
├── driver_gui.py
├── logs/
│   └── drivers_log_YYYYMMDD_HHMMSS.txt
└── README.md



⚙️ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/YOUR_USERNAME/Drive_Enumeration_Tool.git
cd Drive_Enumeration_Tool
2️⃣ Install Required Dependency
pip install wmi

⚠️ Note: This project runs only on Windows OS.

3️⃣ Run the Application
python driver_gui.py



🧠 How It Works

1.Connects to Windows Management Instrumentation (WMI)
2.Retrieves Win32_SystemDriver objects
3.Extracts driver properties safely using getattr()
4.Displays results in a Tkinter Treeview
5.Applies dynamic filtering on user input
6.Allows exporting full dataset to log file

🔐 Why This Project is Valuable

1.This project demonstrates:
2.Understanding of Windows driver architecture
3.Practical use of WMI in Python
4.GUI-based system tool development
5.Log generation & structured data formatting
6.Clean UI/UX practices


It can be extended into:

1.Driver integrity checking
2.Suspicious driver detection
3.Digital signature validation
4.Malware driver detection module
5.Export to CSV/JSON
6.Admin privilege verification
