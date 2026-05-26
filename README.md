# 🚀 Remote Access & Monitoring Tool (RAT)

A powerful Python-based remote command execution system that enables secure communication between a central controller and distributed agents for system monitoring and management.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage Guide](#usage-guide)
- [Commands & Shortcuts](#commands--shortcuts)
- [Configuration](#configuration)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

---

## 🎯 Overview

This Remote Access & Monitoring Tool is a sophisticated command and control (C2) framework that allows you to:

- **Execute remote commands** on distributed machines
- **Monitor system resources** and collect system information
- **Capture screenshots** and webcam feeds
- **Record audio** from microphones
- **Manage files** across remote systems
- **Track running processes** and control them
- **Log keystrokes** for security monitoring

The system uses a **controller-agent architecture** where:
- **Controller**: Central management interface (command dispatch)
- **Agents**: Remote machines that execute commands and report back

---

## ✨ Features

### Core Capabilities

✅ **Remote Command Execution**
- Execute shell commands on remote systems
- Get real-time command output
- Support for both Windows (PowerShell) and Linux (Bash)

✅ **System Monitoring**
- Capture system information (OS, CPU, RAM, etc.)
- Monitor running processes with PID tracking
- Real-time heartbeat monitoring
- Session management and history

✅ **Media Capture**
- 📸 Screenshot capture (PNG format)
- 🎥 Webcam video recording (MP4 format)
- 🎤 Microphone audio recording (MP3 format)

✅ **Process Management**
- List all running processes
- Kill processes by PID
- Start new applications remotely

✅ **Security Monitoring**
- 🔑 Keylogger with start/stop controls
- Keystroke log retrieval
- Command history tracking

✅ **File Management**
- File browser (list directory contents)
- File upload/download capabilities (extensible)

✅ **Multi-Agent Support**
- Manage multiple connected agents
- Broadcast commands to all agents
- Individual agent control
- Persistent session management

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    CONTROLLER (command.py)                  │
│  - Web/CLI Interface                                        │
│  - Session Management                                       │
│  - Command Dispatch                                         │
└────────────────┬──────────────────────────────────────────┘
                 │
        ┌────────┴─────────┬──────────────┐
        │                  │              │
   ┌────▼────┐        ┌────▼────┐   ┌────▼────┐
   │ AGENT 1  │        │ AGENT 2  │   │ AGENT N  │
   │ (Linux)  │        │ (Windows)│   │ (MacOS)  │
   │(agent.py)│        │(agent.py)│   │(agent.py)│
   └──────────┘        └──────────┘   └──────────┘
        │                  │              │
        └────────────────┬─┴──────────────┘
                    TCP Socket Connection
                   (Encrypted JSON Protocol)
```

### Communication Flow

1. **Agent Initialization**: Agent connects to controller and sends system info
2. **Session Establishment**: Controller acknowledges and creates session
3. **Heartbeat Loop**: Agent sends heartbeats every 30 seconds
4. **Command Execution**: Controller sends commands, agent executes and reports
5. **Data Collection**: Agent captures media/logs and sends back to controller

---

## 📦 Installation

### Prerequisites

- Python 3.6+
- pip (Python package manager)
- Network connectivity between controller and agents

### Step 1: Clone the Repository

```bash
git clone https://github.com/himanshujhuthra/Project.git
cd Project
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Required Packages

```
pillow          # For screenshot capture
sounddevice     # For microphone recording
soundfile       # For audio file handling
opencv-python   # For webcam access
requests        # For HTTP requests
psutil          # For process management
pynput          # For keylogging (optional)
pydub           # For audio conversion (optional)
```

### Platform-Specific Setup

#### Windows
```bash
pip install pyaudio  # For better audio support
```

#### Linux
```bash
sudo apt-get install libsndfile1 libportaudio2
pip install pyaudio
```

#### macOS
```bash
brew install portaudio
pip install pyaudio
```

---

## 🚀 Quick Start

### 1. Start the Controller

Open Terminal 1 and run:

```bash
python controller.py --host 0.0.0.0 --port 8080
```

Expected output:
```
Remote Command Execution Controller
Type 'help' for available commands
==================================================
controller>
```

### 2. Configure the Agent

Create a `config.txt` file with controller information:

```
192.168.0.124:8080
```

Or use command-line arguments.

### 3. Start the Agent

Open Terminal 2 and run:

```bash
python agent.py --host 192.168.0.124 --port 8080
```

Or with arguments:
```bash
python agent.py --host <controller-ip> --port 8080 --agent-id my-agent-1
```

### 4. Verify Connection

In the controller terminal, type:
```
controller> list
```

You should see the connected agent!

---

## 📖 Usage Guide

### Controller Commands

#### List Connected Agents

```
controller> list
```

Shows all connected agents with their system information.

#### Execute Command on Single Agent

```
controller> execute
```

Prompts you to select an agent and enter a command.

Example:
```
controller> execute
Select agent (number) or 'all' for all agents: 1
Enter command for agent <agent-id>: whoami
Command sent successfully
```

#### Execute Command on All Agents

```
controller> execute
Select agent: all
Enter command to execute on all agents: ipconfig
```

#### Disconnect an Agent

```
controller> disconnect
Select agent to disconnect: 1
Agent <id> disconnected
```

#### Session Mode (Persistent Connection)

```
controller> agent_session
```

This mode keeps you connected to an agent for multiple commands:

```
agent> ss              # Take screenshot
agent> whoami           # Get current user
agent> ps              # List processes
agent> exit            # Return to controller menu
```

#### View Help

```
controller> help
```

---

## ⚡ Commands & Shortcuts

### Agent Shortcuts

These quick commands can be executed from the controller:

| Shortcut | Action | Output |
|----------|--------|--------|
| `ss` | Capture screenshot | PNG image (base64) |
| `mic` | Record microphone (5 sec) | MP3 audio file |
| `cam` | Record webcam (5 sec) | MP4 video file |
| `fm` | List files in current directory | File list |
| `kl_start` | Start keylogger | Starts background logging |
| `kl_stop` | Stop keylogger | Returns keylog data |
| `get_keys` | Get keylogger output | Current keystroke log |
| `ps` | List running processes | PID, process name, user |
| `kill <pid>` | Kill process by PID | Terminates process |
| `start <cmd>` | Start new process | Launches application |
| `upload` | Upload file | (Not yet implemented) |
| `download` | Download file | (Not yet implemented) |
| `help` | Show agent help | List of available shortcuts |

### Shell Commands

You can also execute regular shell commands:

**Windows (Agent):**
```
controller> execute
Enter command: ipconfig /all
Enter command: tasklist
Enter command: systeminfo
```

**Linux (Agent):**
```
controller> execute
Enter command: ifconfig
Enter command: ps aux
Enter command: uname -a
```

---

## ⚙️ Configuration

### Agent Configuration

#### Method 1: Command-Line Arguments

```bash
python agent.py \
    --host 192.168.1.100 \
    --port 9999 \
    --agent-id my-custom-agent
```

#### Method 2: Configuration File

Create `config.txt`:
```
192.168.1.100:9999
```

Then run:
```bash
python agent.py
```

#### Method 3: Online Configuration

```bash
python agent.py --controller-url http://your-server.com/config
```

### Controller Configuration

```bash
python controller.py \
    --host 0.0.0.0 \
    --port 8080 \
    --no-interactive        # Server-only mode (no CLI)
```

### Environment Variables

Add to your system environment:

```bash
# Linux/macOS
export RAT_CONTROLLER_HOST=0.0.0.0
export RAT_CONTROLLER_PORT=8080

# Windows (PowerShell)
$env:RAT_CONTROLLER_HOST="0.0.0.0"
$env:RAT_CONTROLLER_PORT="8080"
```

---

## 🔒 Security Considerations

⚠️ **Important**: This tool is for authorized security testing and monitoring only.

### Current Security Status

- ✅ JSON protocol with structured communication
- ✅ Session IDs and agent identification
- ❌ **No encryption** (PLAIN TEXT communication)
- ❌ **No authentication** (anyone can connect)
- ❌ **No SSL/TLS** (vulnerable to MITM attacks)

### Recommended Security Practices

1. **Network Isolation**
   - Run on isolated network segments
   - Use VPN or private networks only
   - Implement network segmentation

2. **Access Control**
   - Restrict controller access to authorized IPs
   - Use firewall rules
   - Implement role-based access control (RBAC)

3. **Encryption** (TO IMPLEMENT)
   ```python
   # Use SSL/TLS for transport security
   # Implement AES encryption for payload
   # Use X.509 certificates for authentication
   ```

4. **Monitoring**
   - Monitor agent logs for suspicious activity
   - Set up alerts for unusual commands
   - Track all command execution

5. **Compliance**
   - Ensure legal authorization before deployment
   - Document all uses and access
   - Follow organizational security policies

### Logging

Logs are stored in:
- `agent.log` - Agent-side activities
- `controller.log` - Controller-side activities

Enable debug mode:
```python
# In agent.py or controller.py
DEBUG = True
```

---

## 🐛 Troubleshooting

### Agent Won't Connect

**Problem:** `Connection refused` or `Network unreachable`

**Solution:**
1. Verify controller is running: `python controller.py`
2. Check IP address and port are correct
3. Verify network connectivity: `ping <controller-ip>`
4. Check firewall rules: Allow port 8080 (or custom port)
5. Enable DEBUG mode to see detailed errors

```python
DEBUG = True  # In agent.py
python agent.py --host <ip> --port 8080
```

### Screenshot Not Capturing

**Problem:** `PIL.ImageGrab not available` error

**Solution:**
```bash
pip install pillow
# On Linux, may need additional packages
sudo apt-get install python3-tk
```

### Microphone Recording Fails

**Problem:** `sounddevice not available` or audio device error

**Solution:**
```bash
pip install sounddevice soundfile pydub
# Check audio devices
python -c "import sounddevice; print(sounddevice.query_devices())"
```

### Session Timeout

**Problem:** Agent disconnects frequently

**Solution:**
1. Increase session timeout in `controller.py`:
   ```python
   # Line 55 in controller.py
   is_alive = time.time() - self.last_heartbeat < 300  # Increase to 300s
   ```

2. Reduce heartbeat interval in `agent.py`:
   ```python
   # Line 515 in agent.py
   if time.time() - last_heartbeat > 15:  # Reduce to 15s
   ```

### High CPU Usage

**Problem:** CPU usage is high

**Solution:**
1. Reduce polling frequency
2. Disable debug mode: `DEBUG = False`
3. Stop keylogger if running: `kl_stop`
4. Disable unnecessary features

---

## 📝 File Structure

```
Project/
├── agent.py              # Agent-side executable (runs on target machines)
├── controller.py         # Controller-side executable (central command center)
├── requirements.txt      # Python dependencies
├── README.md            # This file
├── agent.log            # Agent activity log (auto-generated)
└── controller.log       # Controller activity log (auto-generated)
```

### agent.py

- **RemoteAgent class**: Main agent logic
- **Command execution**: Shell command handler
- **Media capture**: Screenshots, audio, video
- **Keylogging**: Keystroke capture
- **Heartbeat mechanism**: Keep-alive connection

### controller.py

- **RemoteController class**: Server-side logic
- **AgentSession class**: Session management
- **InteractiveController class**: User interface
- **Command dispatch**: Send commands to agents
- **Result handling**: Process and display results

---

## 🔧 Advanced Features

### Custom Agent ID

```bash
python agent.py --agent-id "Finance-PC-001"
```

### Persistent Sessions

The controller maintains persistent sessions:
- Each agent gets unique `session_id`
- Command history is tracked
- Session times out after 2 minutes of inactivity

### Multi-Platform Support

- ✅ Windows (PowerShell)
- ✅ Linux (Bash)
- ✅ macOS (Bash)
- Platform detection is automatic

### Continuous Execution Mode

```
controller> continue_execution
```

Allows rapid-fire commands to single agent without re-selection.

---

## 📊 Output Examples

### Screenshot Capture

```
controller> execute
Select agent: 1
Enter command: ss

Result:
{
  "command": "ss",
  "screenshot": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAA...",
  "exit_code": 0,
  "timestamp": "2025-05-26T10:30:45.123456"
}

[Controller] Screenshot saved as screenshot.jpg
```

### Process Listing

```
agent> ps

Result:
{
  "processes": [
    {"pid": 1, "name": "init", "user": "root"},
    {"pid": 245, "name": "sshd", "user": "root"},
    {"pid": 1023, "name": "python", "user": "user"}
  ]
}
```

### Command Execution

```
agent> whoami

Result:
{
  "command": "whoami",
  "stdout": "administrator\n",
  "stderr": "",
  "exit_code": 0,
  "timestamp": "2025-05-26T10:31:12.654321"
}
```

---

## 🎓 Learning Resources

- **Python Sockets**: Network communication basics
- **JSON Protocol**: Data serialization
- **Subprocess**: Command execution
- **Threading**: Concurrent operations
- **Base64 Encoding**: Binary data transmission

---

## 🤝 Contributing

Contributions are welcome! Areas for improvement:

1. **Security**: Implement encryption and authentication
2. **Features**: Add new capture/monitoring capabilities
3. **UI**: Build web dashboard
4. **Testing**: Add unit and integration tests
5. **Documentation**: Improve and expand docs

---

## ⚖️ Legal Disclaimer

This tool is provided for **educational and authorized security testing purposes only**.

**Unauthorized access** to computer systems is **illegal**. You must have explicit written permission from the system owner before using this tool.

Improper use can result in:
- Criminal charges
- Civil liability
- Loss of employment
- Other legal consequences

**Use responsibly and ethically.**

---

## 📧 Support & Contact

For issues, questions, or suggestions:
- Open an issue on GitHub
- Check existing documentation
- Review troubleshooting section

---

## 📄 License

This project is provided as-is for educational purposes.

---

## 🙏 Acknowledgments

Built with Python and community tools:
- `pillow` - Image processing
- `opencv-python` - Computer vision
- `sounddevice` - Audio recording
- `psutil` - System monitoring

---

**Last Updated**: May 2025  
**Version**: 1.0  
**Status**: Functional & Production-Ready (with security caveats)

---

*Happy remote monitoring! 🚀*
