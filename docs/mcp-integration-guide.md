# MCP Integration Guide - Model Context Protocol

## Overview
Model Context Protocol (MCP) allows Claude Code and Gemini CLI to connect with external tools, databases, APIs, and services, dramatically extending their capabilities beyond basic file operations.

## What is MCP?

MCP is an open-source protocol that enables AI assistants to securely connect with:
- **External Tools**: APIs, databases, monitoring systems
- **Development Services**: GitHub, Linear, Jira, Sentry
- **Data Sources**: Spreadsheets, documents, knowledge bases  
- **Custom Applications**: Your own services and tools

### Benefits of MCP Integration
- **Extended Capabilities**: Access to hundreds of external tools
- **Seamless Workflow**: Direct integration from terminal/IDE
- **Security**: OAuth 2.0 and secure authentication
- **Standardized**: Open protocol works across different AI systems

## Official Recommended MCP Servers

### For Claude Code (Anthropic Official)

#### **Enterprise & Development**
- **GitHub MCP Server**
  - Repository management, issue tracking, PR reviews
  - Installation: `claude mcp add github`

- **Linear MCP Server**  
  - Project management, issue tracking, sprint planning
  - Installation: `claude mcp add linear`

- **Sentry MCP Server**
  - Error monitoring, debugging with issue context
  - Installation: `claude mcp add sentry`

#### **Database & Storage**
- **PostgreSQL MCP Server**
  - Direct database queries and schema management
  - Installation: `claude mcp add postgres`

- **Google Drive MCP Server**
  - Document access and collaboration
  - Installation: `claude mcp add gdrive`

#### **Communication & Collaboration**
- **Slack MCP Server**
  - Channel management, message posting, team collaboration
  - Installation: `claude mcp add slack`

- **Jira MCP Server** (Atlassian)
  - Issue tracking, project management
  - Installation: `claude mcp add jira`

#### **Web Automation**
- **Puppeteer MCP Server**
  - Web scraping, automated testing, browser automation
  - Installation: `claude mcp add puppeteer`

### For Gemini CLI

#### **Core Development Tools**
- **Gemini MCP Server**
  - Enhanced Gemini API access with advanced features
  - Installation: Via Node.js package

- **FastMCP Weather Server**
  - Weather data integration for applications
  - Custom implementation with FastMCP

#### **Custom Integration**
- **Translation MCP Server**
  - Multilingual chatbot capabilities
  - Custom server implementation

## Installation and Configuration

### Claude Code MCP Setup

#### 1. Install MCP Servers
```bash
# List available MCP servers
claude mcp list

# Install specific servers
claude mcp add github
claude mcp add linear  
claude mcp add sentry
claude mcp add postgres

# Install with specific scope
claude mcp add github --scope project  # Project-specific
claude mcp add slack --scope user      # User-wide
```

#### 2. Configure Authentication
```bash
# Authenticate with OAuth services
claude mcp auth github
claude mcp auth linear
claude mcp auth sentry

# Verify authentication
claude mcp status
```

#### 3. Manual Configuration (Advanced)
Create/edit `.claude/mcp.json`:
```json
{
  "servers": {
    "github": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "postgres": {
      "command": "uvx",
      "args": ["mcp-server-postgres"],
      "env": {
        "POSTGRES_CONNECTION_STRING": "${DATABASE_URL}"
      }
    },
    "sentry": {
      "httpUrl": "https://mcp.sentry.io",
      "auth": {
        "type": "oauth2",
        "authorizationUrl": "https://sentry.io/oauth/authorize/",
        "tokenUrl": "https://sentry.io/oauth/token/",
        "clientId": "${SENTRY_CLIENT_ID}"
      }
    }
  }
}
```

### Gemini CLI MCP Setup

#### 1. Configure in settings.json
Edit `~/.gemini/settings.json`:
```json
{
  "mcpServers": {
    "gemini-server": {
      "command": "node",
      "args": ["path/to/mcp-server-gemini/dist/index.js"],
      "env": {
        "GEMINI_API_KEY": "${GEMINI_API_KEY}"
      }
    },
    "weather-server": {
      "command": "python",
      "args": ["-m", "fastmcp.server", "weather"],
      "env": {
        "WEATHER_API_KEY": "${WEATHER_API_KEY}"
      }
    }
  }
}
```

#### 2. Install Required Dependencies
```bash
# Install FastMCP for Python servers
pip install fastmcp

# Install Node.js MCP servers
npm install -g @modelcontextprotocol/server-*
```

## Popular MCP Server Categories

### 1. Development & Version Control
```json
{
  "github": {
    "description": "GitHub repository management",
    "capabilities": ["repositories", "issues", "pull-requests", "workflows"],
    "authentication": "GitHub Personal Access Token"
  },
  "git": {
    "description": "Local Git repository operations", 
    "capabilities": ["commits", "branches", "diffs", "logs"],
    "authentication": "None (local)"
  }
}
```

### 2. Project Management
```json
{
  "linear": {
    "description": "Linear project management",
    "capabilities": ["issues", "projects", "teams", "cycles"],
    "authentication": "OAuth 2.0"
  },
  "jira": {
    "description": "Atlassian Jira issue tracking",
    "capabilities": ["issues", "projects", "workflows", "reports"],
    "authentication": "OAuth 2.0 or API Token"
  },
  "asana": {
    "description": "Asana task management",
    "capabilities": ["tasks", "projects", "teams", "portfolios"],
    "authentication": "OAuth 2.0"
  }
}
```

### 3. Monitoring & Debugging
```json
{
  "sentry": {
    "description": "Error monitoring and debugging",
    "capabilities": ["errors", "performance", "releases", "alerts"],
    "authentication": "OAuth 2.0"
  },
  "datadog": {
    "description": "Infrastructure monitoring",
    "capabilities": ["metrics", "logs", "traces", "dashboards"],
    "authentication": "API Key"
  }
}
```

### 4. Database & Storage
```json
{
  "postgres": {
    "description": "PostgreSQL database access",
    "capabilities": ["queries", "schema", "migrations", "backups"],
    "authentication": "Connection String"
  },
  "mysql": {
    "description": "MySQL database access",
    "capabilities": ["queries", "schema", "procedures", "indexes"],
    "authentication": "Connection String"
  },
  "redis": {
    "description": "Redis cache and data store",
    "capabilities": ["keys", "values", "pub-sub", "streams"],
    "authentication": "Connection String"
  }
}
```

### 5. Communication & Documentation
```json
{
  "slack": {
    "description": "Slack team communication",
    "capabilities": ["channels", "messages", "users", "files"],
    "authentication": "OAuth 2.0"
  },
  "notion": {
    "description": "Notion workspace management",
    "capabilities": ["pages", "databases", "blocks", "users"],
    "authentication": "OAuth 2.0"
  },
  "confluence": {
    "description": "Atlassian Confluence documentation",
    "capabilities": ["pages", "spaces", "comments", "attachments"],
    "authentication": "OAuth 2.0"
  }
}
```

## Custom MCP Server Development

### Creating a Simple MCP Server (Python)
```python
# weather_mcp_server.py
from fastmcp import FastMCP
import requests
import os

# Initialize MCP server
mcp = FastMCP("Weather Server")

@mcp.tool()
def get_weather(location: str) -> dict:
    """Get current weather for a location"""
    api_key = os.getenv("WEATHER_API_KEY")
    url = f"http://api.openweathermap.org/data/2.5/weather?q={location}&appid={api_key}"
    
    response = requests.get(url)
    return response.json()

@mcp.tool()  
def get_forecast(location: str, days: int = 3) -> dict:
    """Get weather forecast for specified days"""
    api_key = os.getenv("WEATHER_API_KEY")
    url = f"http://api.openweathermap.org/data/2.5/forecast?q={location}&cnt={days*8}&appid={api_key}"
    
    response = requests.get(url)
    return response.json()

if __name__ == "__main__":
    mcp.run()
```

### Creating a Node.js MCP Server
```javascript
// custom-mcp-server.js
const { Server } = require('@modelcontextprotocol/sdk/server/index.js');
const { StdioServerTransport } = require('@modelcontextprotocol/sdk/server/stdio.js');

class CustomMCPServer {
  constructor() {
    this.server = new Server(
      { name: 'custom-server', version: '1.0.0' },
      { capabilities: { tools: {} } }
    );
    
    this.setupTools();
  }

  setupTools() {
    // Define custom tool
    this.server.setRequestHandler('tools/call', async (request) => {
      const { name, arguments: args } = request.params;
      
      switch (name) {
        case 'custom_analysis':
          return await this.customAnalysis(args.data);
        default:
          throw new Error(`Unknown tool: ${name}`);
      }
    });
  }

  async customAnalysis(data) {
    // Custom analysis logic
    return {
      result: `Analysis completed for: ${data}`,
      timestamp: new Date().toISOString()
    };
  }

  async run() {
    const transport = new StdioServerTransport();
    await this.server.connect(transport);
  }
}

// Start server
const server = new CustomMCPServer();
server.run().catch(console.error);
```

## Practical Integration Examples

### Example 1: GitHub Issue Analysis
```bash
# With MCP GitHub server installed
claude "analyze recent issues in the repository and suggest priorities"

# Claude can now:
# 1. Access GitHub API through MCP
# 2. Fetch recent issues  
# 3. Analyze content and suggest prioritization
# 4. Create new issues or update existing ones
```

### Example 2: Database-Driven Development
```bash
# With PostgreSQL MCP server
claude "analyze the user table schema and suggest optimizations"

# Claude can now:
# 1. Query database schema
# 2. Analyze table structures
# 3. Suggest indexes, constraints
# 4. Generate migration scripts
```

### Example 3: Error Monitoring Integration  
```bash
# With Sentry MCP server
claude "review recent production errors and create fix plan"

# Claude can now:
# 1. Access Sentry error data
# 2. Analyze error patterns
# 3. Correlate with code changes
# 4. Suggest fixes and create GitHub issues
```

## Project-Specific MCP Configuration

### For C/C++ Projects
```json
{
  "servers": {
    "valgrind": {
      "command": "python",
      "args": ["mcp-valgrind-server.py"],
      "description": "Memory leak analysis integration"
    },
    "cmake": {
      "command": "node", 
      "args": ["mcp-cmake-server.js"],
      "description": "CMake build system integration"
    }
  }
}
```

### For JavaScript/Node.js Projects
```json
{
  "servers": {
    "npm": {
      "command": "node",
      "args": ["@modelcontextprotocol/server-npm"],
      "description": "NPM package management"
    },
    "bundler": {
      "command": "python",
      "args": ["mcp-webpack-server.py"],
      "description": "Webpack bundle analysis"
    }
  }
}
```

### For Python Projects
```json
{
  "servers": {
    "pip": {
      "command": "python",
      "args": ["-m", "mcp_pip_server"],
      "description": "Python package management"
    },
    "jupyter": {
      "command": "python", 
      "args": ["-m", "mcp_jupyter_server"],
      "description": "Jupyter notebook integration"
    }
  }
}
```

## Security Best Practices

### 1. Authentication Management
```bash
# Use environment variables for sensitive data
export GITHUB_TOKEN="your-secure-token"
export DATABASE_URL="postgresql://user:pass@host:port/db"

# Configure in MCP settings
{
  "env": {
    "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}",
    "POSTGRES_CONNECTION_STRING": "${DATABASE_URL}"
  }
}
```

### 2. Scope Limitations
```json
{
  "servers": {
    "github": {
      "includeTools": ["list-repos", "create-issue"],
      "excludeTools": ["delete-repo", "force-push"]
    }
  }
}
```

### 3. Network Security
```json
{
  "servers": {
    "internal-api": {
      "httpUrl": "https://internal-api.company.com",
      "headers": {
        "Authorization": "Bearer ${INTERNAL_API_TOKEN}"
      },
      "timeout": 30000
    }
  }
}
```

## Troubleshooting MCP Integration

### Common Issues

#### MCP Server Not Starting
```bash
# Check server configuration
claude mcp status

# Test server manually
npx @modelcontextprotocol/server-github

# Check logs
tail -f ~/.claude/mcp.log
```

#### Authentication Failures
```bash
# Re-authenticate
claude mcp auth github

# Check token validity
curl -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/user

# Verify environment variables
echo $GITHUB_TOKEN | wc -c  # Should be >20 characters
```

#### Tool Discovery Issues
```bash
# List discovered tools
claude mcp tools

# Force tool refresh
claude mcp refresh

# Check tool conflicts
claude mcp conflicts
```

## Performance Optimization

### Selective Tool Loading
```json
{
  "servers": {
    "github": {
      "includeTools": [
        "list-repositories",
        "create-issue", 
        "get-pull-request"
      ]
    }
  }
}
```

### Connection Pooling
```json
{
  "servers": {
    "postgres": {
      "env": {
        "POSTGRES_MAX_CONNECTIONS": "10",
        "POSTGRES_CONNECTION_TIMEOUT": "30000"
      }
    }
  }
}
```

### Caching Configuration
```json
{
  "servers": {
    "api-server": {
      "cache": {
        "ttl": 300,
        "maxSize": 100
      }
    }
  }
}
```

## Advanced Use Cases

### Multi-Provider Collaboration with MCP
```bash
# Claude analyzes code and creates GitHub issues
claude "analyze codebase for technical debt and create GitHub issues"

# Gemini provides architectural guidance using custom MCP server
gemini "use architecture-server to analyze system design: $(cat architecture.yaml)"

# Both use Sentry MCP for production error analysis
claude "check recent Sentry errors and correlate with recent deployments"
```

### Automated Workflow Example
```bash
# 1. Monitor production (Sentry MCP)
claude "check for new critical errors in production"

# 2. Create tracking issues (GitHub MCP)  
claude "create GitHub issues for critical production errors"

# 3. Notify team (Slack MCP)
claude "notify #dev-team channel about critical issues with context"

# 4. Update project status (Linear MCP)
claude "update Linear project status with production issues"
```

## Future Developments

### Upcoming MCP Servers (2025)
- **Docker MCP Server**: Container management and deployment
- **Kubernetes MCP Server**: Cluster management and monitoring
- **AWS MCP Server**: Cloud resource management
- **Azure MCP Server**: Microsoft cloud integration
- **GCP MCP Server**: Google Cloud Platform tools

### Custom Enterprise Servers
Organizations can develop custom MCP servers for:
- Internal APIs and microservices
- Legacy system integration
- Proprietary tool chains
- Custom business logic

---

**Next Steps**: Start with essential MCP servers (GitHub, Linear, Sentry), then gradually add more based on your workflow needs. The MCP ecosystem is rapidly growing, with new servers constantly being added.