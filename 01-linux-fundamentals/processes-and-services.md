# Linux Processes and Services

## 1. Introduction

While learning Linux system administration, I explored two important concepts: processes and services.

Both are essential for understanding how Linux systems operate, execute programs and manage background applications.

## 2. What is a Process?

A process is an instance of a program that is currently executing on a computer.

Whenever a program runs, the operating system creates a process to manage its execution.

### Characteristics of a process

- Has a unique Process ID (PID).
- Uses system resources such as CPU and memory.
- Has an execution state.
- Runs under a particular user account.
- Can run in the foreground or background.

### Commands for managing processes

| Command | Purpose |
|---|---|
| `ps aux` | Displays running processes |
| `top` | Displays processes and resource usage interactively |
| `pgrep nginx` | Searches for processes by name |
| `kill PID` | Sends a signal to a process |
| `htop` | Provides an interactive process monitor, if installed |

### Practical exercise

Run:

```bash
ps aux
```

This displays processes currently running on the Linux system.

To monitor processes interactively:

```bash
top
```

## 3. What is a Service?

A service is a background application or system function managed by the operating system.

Services commonly provide functionality continuously without requiring a user to launch them manually each time.

Examples include:

| Service | Purpose |
|---|---|
| SSH | Provides secure remote access |
| Nginx | Serves websites and handles HTTP requests |
| MySQL | Provides database services |
| Cron | Executes scheduled tasks |

### What is systemd?

Systemd is a system and service manager used by many Linux distributions.

It manages services, including starting, stopping, restarting and monitoring them.

The `systemctl` command is used to interact with systemd.

### Commands for managing services

| Command | Purpose |
|---|---|
| `sudo systemctl status nginx` | Checks service status |
| `sudo systemctl start nginx` | Starts a service |
| `sudo systemctl stop nginx` | Stops a service |
| `sudo systemctl restart nginx` | Restarts a service |
| `sudo systemctl enable nginx` | Configures automatic startup at boot |
| `sudo systemctl disable nginx` | Disables automatic startup at boot |

## 4. Difference Between Processes and Services

A process is an executing instance of a program.

A service is a background function or application that is commonly managed by a service manager such as systemd.

A service typically runs through one or more processes, although some services can be activated on demand.

| Processes | Services |
|---|---|
| Represent executing programs | Provide background functionality |
| Have a Process ID (PID) | Commonly managed through systemd |
| Can run in foreground or background | Commonly run in the background |
| Can be inspected using `ps` and `top` | Can be managed using `systemctl` |

### Example: Nginx

- Nginx service: Provides web-serving functionality.
- Nginx process: The executing Nginx program.
- PID: Identifies a particular running Nginx process.

## 5. Practical Learning: SSH and Nginx

I installed SSH and Nginx in my WSL Linux environment.

### SSH

SSH (Secure Shell) provides encrypted communication between computers.

It can be used to:
- Connect to remote Linux servers.
- Execute commands remotely.
- Administer servers.
- Transfer files securely.

Check SSH service status:

```bash
sudo systemctl status ssh
```

### Nginx

Nginx is a web server that can serve static websites, act as a reverse proxy and distribute incoming requests.

Check Nginx status:

```bash
sudo systemctl status nginx
```

Test Nginx locally:

```bash
curl -I http://localhost
```

A successful HTTP response may return:

```text
HTTP/1.1 200 OK
Server: nginx
```

The HTTP 200 status indicates that the request was successfully handled.

## 6. Troubleshooting Experience: SSH Port Conflict

During my SSH service exercise, I encountered this error:

```text
Bind to port 22 on 0.0.0.0 failed:
Address already in use.
```

### What this means

Port 22, the default SSH port, was already occupied by another process.

The SSH service could not bind to the port.

### Commands used to investigate

```bash
sudo ss -tulpn | grep ':22'
```

This checks which applications are listening on port 22.

Another useful command is:

```bash
sudo fuser -v 22/tcp
```

The lesson learned was that troubleshooting a failed service requires identifying the underlying cause rather than immediately reinstalling or terminating processes.

## 7. Key Takeaways

Through these exercises, I learned:

1. Processes represent executing programs.
2. Services provide background functionality.
3. Systemd manages services on supported Linux distributions.
4. `systemctl` is used to control and monitor services.
5. SSH enables secure remote server administration.
6. Nginx serves websites and handles HTTP requests.
7. Linux troubleshooting involves examining service status, processes and listening ports.

## 8. Further Learning

- Linux process management.
- Systemd service management.
- SSH authentication and configuration.
- Nginx virtual hosts and reverse proxy configuration.
- Linux networking and port management.
- Linux server monitoring and troubleshooting.

---

**Environment:** Linux running through Windows Subsystem for Linux (WSL).

**Documentation approach:** Practical exercises, command-line experiments and troubleshooting notes.
