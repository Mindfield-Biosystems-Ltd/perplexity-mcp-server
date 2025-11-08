# Perplexity MCP Server - VS Code Extension Setup Guide

**Complete guide for installing Perplexity MCP Server in Claude Code VS Code Extension**

This guide is specifically for the **VS Code Extension** of Claude Code, which uses a different configuration approach than the CLI version.

---

## 🎯 Overview

The VS Code Extension uses `.claude.json` (global config) instead of `~/.claude/mcp_config.json` (CLI config).

**Key Differences from CLI:**
- ❌ Does NOT use `~/.claude/mcp_config.json`
- ✅ Uses `~/.claude.json` (Windows: `C:\Users\<username>\.claude.json`)
- ✅ Workspace-based configuration
- ✅ Supports auto-approve for tools

---

## 📋 Prerequisites

1. **VS Code** with **Claude Code Extension** installed
2. **Python 3.8+** installed
3. **Perplexity API Key** from https://perplexity.ai/settings/api

---

## 🚀 Installation

### Step 1: Clone Repository

```bash
# Navigate to your preferred location
cd ~/Desktop  # or any directory

# Clone the repository
git clone https://github.com/promptadvisers/perplexity-mcp-server.git
cd perplexity-mcp-server
```

### Step 2: Install Dependencies

```bash
# Install FastMCP version (recommended for VS Code)
pip install -r requirements_fastmcp.txt

# Or install standard version
pip install -r requirements.txt
```

### Step 3: Configure API Key

**Create `.env` file:**

```bash
# Copy example
cp config/.env.example .env

# Edit .env file
# Add your API key:
PERPLEXITY_API_KEY=your_api_key_here
```

**IMPORTANT:** The FastMCP implementation needs to load `.env` from the correct directory. Update `src/perplexity_fastmcp.py`:

```python
# Add this at the top after imports
from pathlib import Path

# Replace: load_dotenv()
# With:
script_dir = Path(__file__).parent.parent
env_path = script_dir / ".env"
load_dotenv(dotenv_path=env_path)
```

### Step 4: Test Server

```bash
# Test that server starts correctly
python src/perplexity_fastmcp.py

# Should run without errors (Ctrl+C to stop)
```

---

## ⚙️ VS Code Configuration

### Understanding .claude.json

The VS Code Extension uses **workspace-based configuration** in `.claude.json`:

**Location:**
- Windows: `C:\Users\<username>\.claude.json`
- Mac/Linux: `~/.claude.json`

**Structure:**
```json
{
  "projects": {
    "/path/to/workspace": {
      "mcpServers": {
        "server-name": {
          "type": "stdio",
          "command": "python",
          "args": ["/path/to/server.py"],
          "env": {}
        }
      },
      "allowedTools": [
        "mcp__server-name__*"
      ]
    }
  }
}
```

### Manual Configuration

#### 1. Locate Your Workspace Path

**Windows:**
```cmd
cd
# Output: C:\Users\username\workspace
```

**Mac/Linux:**
```bash
pwd
# Output: /Users/username/workspace
```

#### 2. Edit .claude.json

**Windows Example:**
```json
{
  "projects": {
    "C:\\Users\\username\\workspace": {
      "mcpServers": {
        "perplexity": {
          "type": "stdio",
          "command": "C:\\Python313\\python.exe",
          "args": [
            "C:\\Users\\username\\Desktop\\perplexity-mcp-server\\src\\perplexity_fastmcp.py"
          ],
          "env": {}
        }
      },
      "allowedTools": [
        "mcp__perplexity__*"
      ]
    }
  }
}
```

**Mac/Linux Example:**
```json
{
  "projects": {
    "/Users/username/workspace": {
      "mcpServers": {
        "perplexity": {
          "type": "stdio",
          "command": "/usr/local/bin/python3",
          "args": [
            "/Users/username/Desktop/perplexity-mcp-server/src/perplexity_fastmcp.py"
          ],
          "env": {}
        }
      },
      "allowedTools": [
        "mcp__perplexity__*"
      ]
    }
  }
}
```

**Important Notes:**
- Windows: Use double backslashes `\\` in paths
- Use **absolute paths** for both `command` and `args`
- Get Python path: `which python3` (Mac/Linux) or `where python` (Windows)

### Automated Configuration (Python Script)

Save this script as `install_to_vscode.py`:

```python
#!/usr/bin/env python3
"""
Automated installer for Perplexity MCP Server in Claude Code VS Code Extension
"""
import json
import sys
import shutil
from pathlib import Path
from datetime import datetime

# Paths
CLAUDE_JSON_PATH = Path.home() / ".claude.json"
PERPLEXITY_SERVER_PATH = Path(__file__).parent / "src" / "perplexity_fastmcp.py"

def backup_config():
    """Create backup of .claude.json"""
    if CLAUDE_JSON_PATH.exists():
        backup_path = CLAUDE_JSON_PATH.with_suffix(f".json.backup.{datetime.now().strftime('%Y%m%d_%H%M%S')}")
        shutil.copy2(CLAUDE_JSON_PATH, backup_path)
        print(f"✅ Backup created: {backup_path}")
        return backup_path
    return None

def get_workspace_path():
    """Get current workspace path"""
    import os
    return str(Path.cwd())

def main():
    print("🚀 Installing Perplexity MCP Server for VS Code Extension\n")

    # Backup
    backup_config()

    # Load or create config
    if CLAUDE_JSON_PATH.exists():
        with open(CLAUDE_JSON_PATH, 'r', encoding='utf-8') as f:
            config = json.load(f)
    else:
        config = {"projects": {}}

    # Get workspace
    workspace = get_workspace_path()
    print(f"📁 Workspace: {workspace}\n")

    # Ensure project exists
    if workspace not in config["projects"]:
        config["projects"][workspace] = {
            "allowedTools": [],
            "mcpContextUris": [],
            "mcpServers": {},
            "enabledMcpjsonServers": [],
            "disabledMcpjsonServers": []
        }

    # Add server
    config["projects"][workspace]["mcpServers"]["perplexity"] = {
        "type": "stdio",
        "command": sys.executable,
        "args": [str(PERPLEXITY_SERVER_PATH.absolute())],
        "env": {}
    }

    # Add permission
    if "mcp__perplexity__*" not in config["projects"][workspace]["allowedTools"]:
        config["projects"][workspace]["allowedTools"].append("mcp__perplexity__*")

    # Save
    with open(CLAUDE_JSON_PATH, 'w', encoding='utf-8') as f:
        json.dump(config, f, indent=2, ensure_ascii=False)

    print("✅ Installation complete!\n")
    print(f"📝 Configuration saved to: {CLAUDE_JSON_PATH}\n")
    print("⚠️  Next steps:")
    print("1. Restart VS Code completely (Ctrl+Shift+P → 'Quit')")
    print("2. Open VS Code in your workspace")
    print("3. Use /mcp to verify server is connected")
    print("4. Test: 'Search with Perplexity for latest AI news'\n")

if __name__ == "__main__":
    main()
```

**Run the installer:**
```bash
cd perplexity-mcp-server
python install_to_vscode.py
```

---

## 🔄 Restart VS Code

**IMPORTANT:** You must **completely restart** VS Code, not just reload the window.

1. `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (Mac)
2. Type "Quit"
3. Close VS Code
4. Reopen VS Code

---

## ✅ Verification

### Check Server Status

In Claude Code chat:
```
/mcp
```

**Expected output:**
```
Available MCP Servers:
- perplexity (perplexity-sonar v1.20.0) [connected]
  Tools: search_web, search_academic, search_with_context, reasoning_search, analyze_image_url, analyze_pdf
```

### Test the Server

```
Search with Perplexity for the latest AI developments
```

**Should:**
- ✅ Execute without permission prompt
- ✅ Return search results with citations
- ✅ Show sources at the bottom

---

## 🔧 Troubleshooting

### Server Not Appearing in /mcp

**Check 1: Workspace Path**
```bash
# Get current workspace
pwd  # Mac/Linux
cd   # Windows

# Compare with .claude.json
# Paths must match EXACTLY
```

**Check 2: Python Path**
```bash
# Get Python executable path
which python3  # Mac/Linux
where python   # Windows

# Use this EXACT path in .claude.json
```

**Check 3: Server Script Path**
```bash
# Verify file exists
ls /path/to/perplexity-mcp-server/src/perplexity_fastmcp.py
```

**Check 4: .env File**
```bash
# Verify .env exists and has API key
cat /path/to/perplexity-mcp-server/.env

# Should contain:
# PERPLEXITY_API_KEY=pplx-xxxxx...
```

**Check 5: Test Server Manually**
```bash
cd perplexity-mcp-server
python src/perplexity_fastmcp.py

# Should start without errors
# Press Ctrl+C to stop
```

**Check 6: VS Code Output Logs**
1. View → Output
2. Select "Claude Code" from dropdown
3. Look for errors related to "perplexity"

### Permission Prompts Still Appearing

**Check allowedTools array:**
```json
"allowedTools": [
  "mcp__perplexity__*"  // Must include this!
]
```

**Note the pattern:**
- Prefix: `mcp__`
- Server name: `perplexity`
- Suffix: `__*`
- Total: `mcp__perplexity__*`

### JSON Syntax Errors

**Validate your .claude.json:**
1. Copy entire file content
2. Go to https://jsonlint.com
3. Paste and click "Validate JSON"
4. Fix any errors shown

**Common errors:**
- Missing commas between array elements
- Extra comma after last element
- Unescaped backslashes (Windows paths)
- Smart quotes instead of straight quotes

---

## 🎯 Multi-Workspace Setup

To enable Perplexity in **all workspaces**, add the server configuration to each workspace path in `.claude.json`.

**Automated approach:**

Save this as `install_all_workspaces.py`:

```python
#!/usr/bin/env python3
"""Install Perplexity MCP Server to all existing workspaces"""
import json
import sys
from pathlib import Path

CLAUDE_JSON_PATH = Path.home() / ".claude.json"
PERPLEXITY_SERVER_PATH = Path(__file__).parent / "src" / "perplexity_fastmcp.py"

with open(CLAUDE_JSON_PATH, 'r', encoding='utf-8') as f:
    config = json.load(f)

for workspace_path in config.get("projects", {}).keys():
    workspace = config["projects"][workspace_path]

    # Add server
    if "perplexity" not in workspace.get("mcpServers", {}):
        workspace.setdefault("mcpServers", {})["perplexity"] = {
            "type": "stdio",
            "command": sys.executable,
            "args": [str(PERPLEXITY_SERVER_PATH.absolute())],
            "env": {}
        }

    # Add permission
    if "mcp__perplexity__*" not in workspace.get("allowedTools", []):
        workspace.setdefault("allowedTools", []).append("mcp__perplexity__*")

with open(CLAUDE_JSON_PATH, 'w', encoding='utf-8') as f:
    json.dump(config, f, indent=2, ensure_ascii=False)

print("✅ Installed in all workspaces!")
```

---

## 📊 Available Tools

The Perplexity MCP Server provides these tools:

1. **search_web** - Web search with Sonar
2. **search_academic** - Academic paper search
3. **search_with_context** - Contextual web search
4. **reasoning_search** - Complex reasoning queries
5. **analyze_image_url** - Image analysis from URL
6. **analyze_pdf** - PDF document analysis

**Usage examples:**
```
Search with Perplexity for quantum computing advances

Use Perplexity academic search to find papers on machine learning

Analyze this image with Perplexity: https://example.com/image.jpg

Summarize this PDF with Perplexity: https://example.com/doc.pdf
```

---

## 🔐 Security Notes

- **Never commit `.env` files** with API keys to git
- **Never commit `.claude.json`** to git (contains workspace-specific configs)
- Add to `.gitignore`:
  ```
  .env
  .claude.json
  ```

---

## 🆘 Getting Help

1. **Test server manually first:**
   ```bash
   python src/perplexity_fastmcp.py
   ```

2. **Check VS Code logs:**
   View → Output → "Claude Code"

3. **Verify configuration:**
   - Python path is correct
   - Server script path is correct
   - .env file exists with API key
   - Workspace path matches exactly

4. **Create GitHub issue** with:
   - Operating system
   - Python version (`python --version`)
   - VS Code version
   - Error messages from logs
   - .claude.json structure (without secrets)

---

## 📝 Summary Checklist

- [ ] Python 3.8+ installed
- [ ] Dependencies installed (`pip install -r requirements_fastmcp.txt`)
- [ ] `.env` file created with API key
- [ ] Updated `perplexity_fastmcp.py` to load `.env` from script directory
- [ ] `.claude.json` configured with server definition
- [ ] `allowedTools` includes `mcp__perplexity__*`
- [ ] Paths are absolute (command and args)
- [ ] Windows paths use double backslashes `\\`
- [ ] VS Code completely restarted
- [ ] Server shows as "connected" in `/mcp`
- [ ] Search works without permission prompts

---

## 🎉 Success!

Once everything is set up, you can use Perplexity directly in Claude Code:

```
Search with Perplexity for the latest developments in AI safety
```

No permission prompts, instant web search results with citations! 🚀

---

**Version:** 1.0
**Last Updated:** 2025-11-08
**Tested With:**
- Claude Code VS Code Extension 2.0.28+
- Python 3.13.3
- Windows 11, macOS 14+, Ubuntu 22.04+
