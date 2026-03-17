# 🖥️ Automated Platform Surveillance System

A Python-based system monitoring tool that automatically logs system information such as CPU usage, memory usage, disk usage, and running processes at regular intervals.

---

## 📌 Features

- 📊 Monitors CPU usage in real-time  
- 🧠 Tracks RAM (Memory) utilization  
- 💾 Displays Disk usage details  
- ⚙️ Lists all running processes with memory consumption  
- ⏱️ Generates logs periodically using scheduling  
- 📁 Automatically creates directory for storing logs  

---

## 🛠️ Technologies Used

- Python  
- psutil (System Monitoring)  
- schedule (Task Scheduling)  
- OS & System Programming Concepts  

---

## ⚙️ How It Works

- The script runs with a user-defined time interval  
- At each interval, it:
  - Collects system information  
  - Creates a log file with timestamp  
  - Stores it inside the specified directory  

---

## 🚀 How to Run

### Step 1: Install dependencies
pip install psutil schedule


### Step 2: Run the script


python surveillance.py <TimeInterval> <DirectoryName>


### Example:


python surveillance.py 1 Logs


👉 This will generate a log file every **1 minute** inside the `Logs` folder.

---

## 📂 Project Structure
```
Automated-Platform-Surveillance-System/
│
├── surveillance.py → Main script
├── README.md → Project documentation
├── output.png → Sample output screenshot
```

---

## 📸 Output Screenshot

![System Output](Output.png)

---

## 🧠 Concepts Used

- Operating System (Process Monitoring)
- System Calls & Resource Management
- File Handling in Python
- Automation & Scheduling
- Command Line Argument Handling

---

## 🔮 Future Enhancements

- 📧 Email notification with log file  
- 🌐 Web dashboard for monitoring  
- 📊 Graphical data visualization  
- 🔔 Alert system for high CPU/RAM usage  

---

## 👩‍💻 Author

**Pallavi Sable**  
Final Year Engineering Student  

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!

