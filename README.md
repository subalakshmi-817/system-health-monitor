# 🖥️ System Health Monitoring Project

## 📌 Overview
This project is a Linux-based System Health Monitoring tool that continuously tracks system performance such as CPU usage, memory usage, and disk utilization. It generates alerts when system usage exceeds defined thresholds, helping administrators maintain system stability and performance.

---

## 🚀 Features
- Real-time CPU usage monitoring  
- Memory usage tracking  
- Disk usage monitoring  
- Process monitoring  
- Automated alert system (Email/Logs)  
- Continuous monitoring support  
- Log file generation for system history  

---

## 🛠️ Tech Stack
- Linux (Ubuntu)
- Python 3
- psutil library
- smtplib (for email alerts)
- Cron / systemd automation

---

## 📂 Project Structure
system-health-monitoring/
│
├── monitor.py
├── alert.py
├── config.py
├── logs/system_health.log
└── README.md

---

## ⚙️ Installation

```bash
git clone https://github.com/your-username/system-health-monitoring.git
cd system-health-monitoring
pip install psutil
