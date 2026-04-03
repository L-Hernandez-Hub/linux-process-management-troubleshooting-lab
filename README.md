# Linux Process Management & CPU Troubleshooting Lab

## Objective
Simulate and troubleshoot a Linux process consuming excessive CPU resources. Identify the process using both graphical and command-line tools, terminate it, and verify that system resource usage returns to normal.

---

## Lab Environment 
- Ubuntu Virtual Machine

---

## Steps

### 1. Observed Slow Performance & Identified High CPU Usage
Noticed Ubuntu system becoming slow and unresponsive. Began troubleshooting by checking system performance using both Terminal and graphical tools.

Opened the terminal and ran `top` to monitor real-time processes, where a process `yes`, PID 3036, was observed consuming 100% CPU. At the same time, opened System Monitor to visually confirm the issue. The same `yes` process appeared at the top of the process list with high CPU usage.

**Command Used:**
```
top
```

![Screenshot 1](screenshots/1-terminal-top-yes.png)

![Screenshot 2](screenshots/2-yes-system-monitor.png)

---

### 2. Terminated the Process
Terminated the process `yes` using `kill` and its  PID. Then re-ran `top` and used `ps aux` to confirm the process was no longer running. Also verified in System Monitor that CPU usage returned to normal.

**Command Used:**
```
kill 3036
```

```
ps aux | grep yes
```

![Screenshot 3](screenshots/3-kill-yes.png)

![Screenshot 4](screenshots/4-ps-aux.png)

![Screenshot 5](screenshots/5-kill-confirmed.png)

---

## Key Takeaways 
- Linux process management
- System performance monitoring
- Basic troubleshooting methodology
- Command-line usage (top, ps, kill)
-GUI and CLI cross-verification
