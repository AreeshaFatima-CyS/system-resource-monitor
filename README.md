System Resource Monitor & Alert Script

A simple Python CLI tool that monitors your system's CPU, RAM, and disk usage in real time, warns you when usage crosses limits you set, and keeps a log of everything for later review.

Features


Real-time tracking of CPU, RAM, and Disk usage
Custom alert thresholds (set your own limits)
Alerts printed to the console when a threshold is exceeded
Logs saved automatically to a CSV file with timestamps
Simple menu-driven interface, no extra setup needed


Requirements


Python 3.7 or higher
psutil library


Installation


Clone this repository


git clone https://github.com/your-username/system-resource-monitor.git
cd system-resource-monitor


Install the required library


pip install psutil

Usage

Run the script:

python monitor.py

You'll see a menu with four options:

1. Start Monitoring
2. Set Thresholds
3. View Logs
4. Exit

Start Monitoring — shows live CPU, RAM, and disk usage every 2 seconds. Press Ctrl+C to stop and return to the menu.

Set Thresholds — change the alert limits for CPU, RAM, and disk (defaults are 80%, 80%, and 90%).

View Logs — displays the last 15 recorded entries from the log file.

Exit — closes the program.

Log File

All readings are saved to system_log.csv in the same folder as the script, with the following columns:

timestampcpu_percentram_percentdisk_percent

Example Output

=== System Resource Monitor ===
CPU Usage : 45.2%
RAM Usage : 62.1%
Disk Usage: 71.5%
--------------------------------

If a threshold is crossed, you'll see something like:

ALERT: CPU usage is high -> 85.3%

Project Structure

system-resource-monitor/
│
├── monitor.py          # Main script
├── system_log.csv      # Auto-generated log file
└── README.md           # This file

Notes


The log file is created automatically the first time you run the monitor.
Thresholds set during a session are not saved after exiting; you'll need to re-enter them next time (or edit the defaults in the code if you want them permanent).


License

This project is free to use and modify for personal or educational purposes.

for demo video click here
https://drive.google.com/file/d/1kfySPT6mUfQL-XIhbcoTtk2XH0IwU37L/view?usp=drive_link







