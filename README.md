
#  Study of Basic Linux Commands Used for Process Management

## 📌 Aim

To study the **basic concept of a process in Linux** and understand commonly used **Linux commands for process management**.

---

## 🧠 What is a Process? (Basic Explanation)

In Linux, a **process** is simply a **program that is currently running**.

👉 Example:

* When you open a browser → a process starts
* When you run a command in terminal → a process starts
* When you close the program → the process ends

Each process has:

* **PID (Process ID)** – unique number given by Linux
* **Parent process** – the process that started it
* **State** – running, sleeping, stopped, etc.
* **Priority** – decides how much CPU time it gets

Linux continuously manages thousands of processes in the background to keep the system running smoothly.

---

## ⚙️ Why Process Management is Important?

Process management helps to:

* Check which programs are running
* Monitor CPU and memory usage
* Stop unwanted or stuck programs
* Improve system performance
* Control background and foreground jobs

---

## 🛠️ Basic Linux Commands for Process Management

---

### 1️⃣ `ps` – Process Status

The `ps` command shows information about **currently running processes**.

```bash
ps
ps -e
ps -ef
```

📌 **Explanation**:

* `ps` → shows processes of current terminal
* `ps -e` → shows all running processes
* `ps -ef` → shows full details including PID and user

---

### 2️⃣ `top` – Live Process Monitoring

The `top` command displays **real-time system activity**.

```bash
top
```

📌 **Explanation**:

* Shows CPU usage, memory usage, and running processes
* Updates continuously
* Press `q` to exit

---

### 3️⃣ `htop` – User-Friendly Process Viewer

`htop` is an advanced and interactive version of `top`.

```bash
htop
```

📌 **Explanation**:

* Easy to read
* Allows scrolling and process killing using keyboard
* Needs installation

```bash
sudo apt install htop
```

---

### 4️⃣ `kill` – Terminate a Process

The `kill` command stops a process using its **PID**.

```bash
kill PID
kill -9 PID
```

📌 **Explanation**:

* `kill PID` → politely asks process to stop
* `kill -9 PID` → forcefully stops the process

📌 **Example**:

```bash
kill 1234
```

---

### 5️⃣ `killall` – Kill Process by Name

Stops processes using the **program name** instead of PID.

```bash
killall chrome
```

📌 **Explanation**:

* Useful when multiple instances of a program are running

---

### 6️⃣ `bg` – Run Process in Background

Resumes a stopped process in the **background**.

```bash
bg
```

📌 **Explanation**:

* Process runs without blocking the terminal

---

### 7️⃣ `fg` – Run Process in Foreground

Brings a background process to the **foreground**.

```bash
fg
```

📌 **Explanation**:

* Allows user interaction with the process

---

### 8️⃣ `jobs` – Show Background Jobs

Displays jobs started from the current terminal.

```bash
jobs
```

📌 **Explanation**:

* Shows running and stopped background jobs

---

### 9️⃣ `nice` – Set Process Priority

Starts a process with a specific priority.

```bash
nice -n 10 command
```

📌 **Explanation**:

* Lower value → higher priority
* Higher value → lower priority

---

### 🔟 `renice` – Change Priority of Running Process

Changes priority of an already running process.

```bash
renice -n 5 -p PID
```

 **Explanation**:

* Used when system performance needs adjustment

---

##  Summary Table

| Command | Use                    |
| ------- | ---------------------- |
| ps      | View running processes |
| top     | Live system monitoring |
| htop    | Interactive monitoring |
| kill    | Stop process by PID    |
| killall | Stop process by name   |
| bg      | Background execution   |
| fg      | Foreground execution   |
| jobs    | Show background jobs   |
| nice    | Set priority           |
| renice  | Change priority        |

---



