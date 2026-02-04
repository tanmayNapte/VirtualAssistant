# 🤖 JARVIS - Just A Rather Very Intelligent System

**100% FREE - No API Costs - Works Completely Offline!**

A full-featured assistant with system-level permissions, inspired by Iron Man's JARVIS. Control your computer with voice or text commands, manage files, automate tasks, and boost productivity - all without any subscription fees or internet dependency!

## 🌟 Key Features

### ✅ 100% Free & Offline
- **No API costs** - Zero subscription fees
- **Works offline** - No internet required for core functions  
- **No cloud dependency** - Your data stays on your machine
- **Open source** - Free to use and modify

### 🎤 Voice & Text Control
- Natural language voice commands
- Type commands for precision
- Text-to-speech responses
- Dual interface support

### 💻 System Control
- Launch and manage applications
- Monitor system resources (CPU, RAM, disk)
- Execute commands (with permission)
- System information retrieval

### 📁 File Management
- Create, read, and search files
- List directory contents
- Organize documents
- Quick file access

### 🌐 Web Automation
- Open websites by command
- Quick Google searches
- Browser control

### ⏰ Task Scheduling
- Set reminders with time
- Scheduled task execution
- Background job management

### 🔒 Security Built-In
- Granular permission system
- Directory access restrictions
- Confirmation for sensitive actions
- Full audit logging

---

## 🚀 Quick Start

### 1. Install (One Command)
```bash
chmod +x setup.sh && ./setup.sh
```

### 2. Run JARVIS
```bash
python3 jarvis_assistant.py
```

### 3. Try Commands
```
What can you do?
What's my system status?
Open Chrome
List files in Documents
```

**That's it! No API keys, no registration, no costs!**

---

## 🎯 What Can JARVIS Do?

### System Commands
```
"What's my system status?"        → CPU, RAM, disk usage
"Open Chrome"                      → Launch applications  
"What time is it?"                 → Get current time/date
```

### File Operations
```
"List files in Documents"          → Browse directories
"Create file notes.txt"            → Make new files
"Read file report.txt"             → View file contents
```

### Web & Search
```
"Open website github.com"          → Navigate to sites
"Search for Python tutorials"      → Google search
```

### Reminders
```
"Remind me at 14:30 to call John" → Set timed reminder
```

### Calculations
```
"Calculate 25 * 4"                 → Math operations
```

---

## 💡 Example Workflows

### Morning Routine
```
You: What's my system status?
JARVIS: CPU: 15%, Memory: 40%, Disk: 65%

You: Open Chrome
JARVIS: Opening chrome

You: What time is it?
JARVIS: Current time is 9:30 AM
```

### File Organization
```
You: List files in Downloads
JARVIS: Files in Downloads:
  • document.pdf
  • photo.jpg  
  • report.xlsx
  ... and 15 more files

You: Create file todo.txt with Tasks for today
JARVIS: Created file: todo.txt
```

---

## 🔒 Permission System

Configure security in `jarvis_permissions.json`:

```json
{
  "file_operations": {
    "read": true,
    "write": true,
    "delete": false,
    "allowed_directories": [
      "~/Documents",
      "~/Downloads"
    ]
  }
}
```

---

## 🎤 Voice vs Text Mode

**Text Mode** (Default): Type commands, more precise
**Voice Mode**: Speak naturally, hands-free

Choose when starting JARVIS.

---

## 🌐 Web Interface

```bash
python3 jarvis_web.py
# Open: http://localhost:5000
```

---

## 🐛 Troubleshooting

### Voice Not Working
```bash
# Linux
sudo apt-get install portaudio19-dev python3-pyaudio espeak

# macOS  
brew install portaudio espeak
```

### Module Not Found
```bash
pip3 install -r requirements.txt
```

---

## 📊 Performance

- **CPU**: 5-15% during use
- **RAM**: 100-250MB
- **Disk**: Minimal
- **Network**: Only for web searches (optional)

---

## 🎓 Command Reference

| Command | Action |
|---------|--------|
| `system status` | Show CPU/RAM/disk |
| `open [app]` | Launch application |
| `list files in [dir]` | Show directory |
| `create file [name]` | Make file |
| `search for [query]` | Google search |
| `remind me at [time]` | Set reminder |
| `calculate [expr]` | Math operation |
| `what can you do` | Show help |

---

## 📝 Files Included

- **jarvis_assistant.py** - Main application
- **jarvis_web.py** - Web interface
- **requirements.txt** - Dependencies
- **setup.sh** - Installation script
- **jarvis_permissions.json** - Security config
- **plugins/** - Extension examples

---

## 🆚 vs Other Assistants

| Feature | JARVIS | Siri/Alexa |
|---------|--------|------------|
| Cost | FREE | FREE* |
| Offline | ✅ | ❌ |
| Privacy | ✅ Local | ❌ Cloud |
| Customizable | ✅ | ❌ |
| System Control | ✅ Full | 🟡 Limited |

*Requires device purchase

---

## ⚠️ What JARVIS Can/Can't Do

### ✅ Can Do
- Control your computer
- Manage files
- Launch applications
- Set reminders
- Monitor resources
- Web searches
- Basic calculations

### ❌ Can't Do (by design - offline!)
- Answer general knowledge
- Generate creative content
- Complex natural language
- Learn from conversations

**JARVIS focuses on practical, local tasks - no cloud needed!**

---

## 🎉 Get Started

```bash
./setup.sh
python3 jarvis_assistant.py
```

**100% Free. No API. No Limits!**

See **QUICKSTART.md** for detailed guide.
