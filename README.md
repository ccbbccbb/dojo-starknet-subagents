# Dojo & Starknet Subagents for Claude Code

A collection of 7 specialized Claude Code subagents for building onchain games with Dojo on Starknet. Each subagent is an expert in a specific domain of the Dojo/Cartridge ecosystem. Works best with Cairo Coder and Sensei MCP servers.

## i. Subagent Team

### Development Team
- **dojo-cairo-developer** - Smart contract development with Cairo and Dojo ECS
- **dojo-frontend-engineer** - React/TypeScript frontends with dojo.js SDK
- **dojo-devops-engineer** - Infrastructure deployment using Slot, Katana, and Torii

### Design & Strategy Team  
- **dojo-game-designer** - Game mechanics and tokenomics design
- **dojo-ui-ux-designer** - Design patterns and user experience for onchain games
- **dojo-data-analyst** - Game analytics using Torii indexer and GraphQL

### Quality Assurance
- **dojo-security-auditor** - Smart contract security and vulnerability assessment

## ii. Quick Start

### Prerequisites - Install MCP Servers

We **highly recommend** installing both MCP servers to unlock the full potential of the Starknet subagents. These provide authoritative, up-to-date guidance for Dojo and Cairo development.

#### 1. Get a Cairo Coder API Key
Visit https://cairo-coder.com/ to obtain your API key

#### 2. Install MCP Servers
```bash
# Install Sensei MCP (Dojo Framework Guidance)
claude mcp add sensei-mcp npx github:dojoengine/sensei-mcp

# Install Cairo Coder MCP
claude mcp add cairo-coder -e CAIRO_CODER_API_KEY=YOUR-API-KEY-HERE -- npx -y @kasarlabs/cairo-coder-mcp
```
**Note**: Replace `YOUR-API-KEY-HERE` with your actual API key from cairo-coder.com

#### 3. Restart Claude Code
After installation, restart Claude Code to enable the MCP tools.

#### What MCP Servers Provide
- **Sensei MCP**: Dojo-specific guidance for models, systems, configuration, testing, and tokens
- **Cairo Coder**: Cairo syntax, best practices, and Starknet ecosystem features

### Setup Agents in Your Project

#### Option 1: Use This Repository (Project-Level)
```bash
# Clone this repository into your Dojo project
git clone https://github.com/ccbbccbb/dojo-starknet-subagents.git
cd your-dojo-project
cp -r ../dojo-starknet-subagents/.claude .
```

#### Option 2: Install Globally (User-Level)
```bash
# Clone and install for all projects
git clone https://github.com/ccbbccbb/dojo-starknet-subagents.git
cp -r dojo-starknet-subagents/.claude/agents ~/.claude/
```

### Using the Agents
- **Invoke directly**: `@dojo-cairo-developer`, `@dojo-frontend-engineer`, etc.
- **Let Claude choose**: Agents will activate automatically based on your task

## iii. Key Dojo Concepts

### Entity-Component-System (ECS)
- **Entities**: Unique identifiers (player addresses, generated IDs)
- **Components**: Models defining data structure (Position, Health, Inventory)
- **Systems**: Smart contracts containing game logic

### World Contract
- **Central Database**: Stores all models and their data
- **Permission Manager**: Controls read/write access via namespaces
- **Event Hub**: Emits events for state changes
- **Resource Registry**: Manages models, systems, contracts

## iv. Subagent Specializations

### a. Dojo Cairo Developer
- ECS architecture implementation
- Gas-efficient contract design
- Testing with `spawn_test_world()` and `sozo test`
- World API integration (`world.read_model`, `world.write_model`)

### b. Dojo Frontend Engineer
- Real-time world state synchronization
- dojo.js SDK integration
- Wallet connection flows (Cartridge, Argent, Braavos)
- Performance optimization for gaming applications

### c. Dojo DevOps Engineer
- Slot CLI for rapid deployment
- Katana and Torii instance management
- Production monitoring and scaling
- Multi-environment infrastructure setup

### d. Dojo Game Designer
- Blockchain-native gameplay patterns
- Tokenomics and player incentive design
- ECS component composition strategies
- Cartridge VRF for provable randomness

### e. Dojo UI/UX Designer
- ECS data visualization patterns
- Starknet wallet user experience flows
- Game interface wireframes and mockups
- Accessibility guidelines for Web3 gaming

### f. Dojo Security Auditor
- Modern Cairo security patterns
- Dojo World contract permission auditing
- Economic exploit prevention
- Game-specific vulnerability assessment

### g. Dojo Data Analyst
- Torii indexer configuration and optimization
- Player behavior analysis and retention metrics
- Game economy health monitoring
- GraphQL/gRPC API integration


## Resources

### MCP Servers
- [Sensei MCP](https://github.com/dojoengine/sensei-mcp) - Dojo framework guidance
- [Cairo Coder MCP](https://github.com/kasarlabs/cairo-coder-mcp) - Cairo development assistant
- [Cairo Coder API](https://cairo-coder.com/) - Get your API key here
