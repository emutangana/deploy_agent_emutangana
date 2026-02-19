This project implements an automated Project Factory for a Student Attendance Tracker using Bash scripting. The script bootstraps a fully structured application workspace, dynamically configures attendance thresholds, validates the system environment, and manages process interruptions gracefully.

The script ensures reproducibility, efficiency, and reliability by automatically generating the required directory structure, initializing application files, updating configuration values using stream editing (sed), and handling user interrupts (SIGINT) through signal trapping. If interrupted, the script archives the current project state and cleans up incomplete files.

This project demonstrates practical skills in shell scripting, automation, process management, environment validation, and infrastructure as code principles.
