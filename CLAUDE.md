# CLAUDE.md

This file provides guidance to Claude when working with the Starknet Subagents repository.

## Project Overview

This repository contains **7 specialized Dojo/Cartridge subagents** for building onchain games on Starknet. Each subagent is an expert in a specific domain of the Dojo ecosystem.

## Subagent Architecture

### MCP Integration
All subagents are configured with relevant MCP tools from Sensei and Cairo Coder servers. This provides:
- **Authoritative Guidance**: Direct access to Dojo framework documentation
- **Cairo Expertise**: Best practices and syntax assistance
- **Up-to-date Information**: Always current with latest releases
- **Reduced Errors**: Validated patterns and implementations

### Core Subagents (7 total)
1. **dojo-cairo-developer.md** - Smart contract development with Cairo and Dojo ECS
2. **dojo-ui-ux-designer.md** - Design patterns and user experience for onchain games
3. **dojo-devops-engineer.md** - Infrastructure deployment using Slot, Katana, and Torii
4. **dojo-frontend-engineer.md** - React/TypeScript frontends with dojo.js SDK
5. **dojo-game-designer.md** - Game mechanics and tokenomics design
6. **dojo-security-auditor.md** - Smart contract security and vulnerability assessment
7. **dojo-data-analyst.md** - Game analytics using Torii indexer and GraphQL

### Subagent File Structure
Each subagent follows this format:
```markdown
---
name: subagent-name
description: Brief description of expertise
color: color-code
---

You are a [role] specializing in [domain].

## Section 1
- Bullet points of capabilities

## Section 2
- More specific skills

Focus on [core mission statement].
```

## Development Process

### Subagent Review and Fact-Checking

When reviewing or creating subagents, follow this systematic approach:

#### 1. Organize Review Tasks
Use the todo system to track progress:
```javascript
todo_write({
  merge: false,
  todos: [
    {id: "review-cairo-dev", content: "Review dojo-cairo-developer.md", status: "pending"},
    {id: "review-ui-ux", content: "Review UI/UX separation", status: "pending"},
    // ... more tasks
  ]
});
```

#### 2. Fact-Check Against Official Documentation
For each subagent, verify technical accuracy using web research:

**Primary Sources:**
- [Anthropic Claude Code Subagents](https://docs.anthropic.com/en/docs/claude-code/sub-agents) - Best practices for agents
- [Dojo Book](https://book.dojoengine.org/) - Core framework documentation
- [Cartridge Docs](https://docs.cartridge.gg/) - Infrastructure and tooling
- [Starknet Documentation](https://docs.starknet.io/) - Blockchain specifics

**Key Areas to Verify:**
- API method names and signatures
- Tool commands and usage patterns
- Architecture concepts and terminology
- Security best practices
- Performance considerations

#### 3. Use MCP Servers for Fact-Checking
Leverage the MCP servers for authoritative Dojo and Cairo information:
```javascript
// Use Sensei MCP for Dojo-specific guidance
mcp__sensei-mcp__dojo_model(),  // For model patterns
mcp__sensei-mcp__dojo_logic(),  // For system implementation
mcp__sensei-mcp__dojo_config(), // For configuration

// Use Cairo Coder for Cairo syntax and best practices
mcp__cairo-coder__assist_with_cairo({
  query: "Cairo security patterns for game contracts",
  codeSnippets: ["contract code here"]
})
```

#### 4. Ensure Proper Role Separation
Maintain clear boundaries between related roles:

**UI/UX Designer vs Frontend Engineer:**
- **UI/UX**: Wireframes, mockups, user flows, visual design patterns
- **Frontend**: Technical implementation, performance, integration code

**Game Designer vs Cairo Developer:**
- **Game Designer**: Mechanics, tokenomics, player experience
- **Cairo Developer**: Smart contract implementation, ECS architecture

#### 5. Update and Validate Changes
For each issue found:
1. Use `search_replace` to fix technical inaccuracies
2. Update terminology to match current documentation
3. Remove outdated information (e.g., old Cairo constraints)
4. Add missing concepts (e.g., modern testing approaches)

#### 6. Mark Tasks Complete
Track progress systematically:
```javascript
todo_write({
  merge: true,
  todos: [{id: "review-cairo-dev", status: "completed"}]
});
```

### Common Issues Found and Fixed

#### Technical Accuracy Issues
- **Outdated Cairo Information**: Removed "no loops, ownership" constraints
- **API Method Names**: Updated to current `world.read_model()` syntax
- **Testing Approaches**: Added `sozo test` alongside `spawn_test_world()`
- **Security Patterns**: Updated for modern Cairo security practices

#### Role Separation Issues
- **UI/UX vs Frontend**: Clarified design vs implementation responsibilities
- **Overlapping Technologies**: Moved technical details to appropriate roles

#### Missing Dojo-Specific Concepts
- **World Contract Integration**: Added namespace and permission concepts
- **Cartridge VRF**: Included provable randomness for game design
- **Torii Architecture**: Specified SQLite backend and API details

## Technical Standards

### Subagent Quality Requirements
- **Technical Accuracy**: All information must be verified against official documentation
- **Current Information**: Remove outdated concepts, use modern syntax and patterns
- **Role Clarity**: Clear separation of responsibilities between related subagents
- **Dojo-Specific**: Include framework-specific concepts (World contract, namespaces, ECS)
- **Practical Focus**: Emphasize actionable skills and deliverables

### Documentation Verification Process
1. **Read Official Docs**: Start with primary sources (Dojo Book, Cartridge Docs)
2. **Cross-Reference**: Verify API methods, command syntax, and concepts
3. **Update Terminology**: Use current naming conventions and patterns
4. **Test Claims**: Ensure all technical statements are accurate
5. **Remove Speculation**: Stick to documented features and capabilities

### MCP Servers for Development

#### Sensei MCP
- **Purpose**: Dojo framework expertise and guidance
- **Tools Available**:
  - `mcp__sensei-mcp__dojo_101`: Beginner introduction
  - `mcp__sensei-mcp__dojo_config`: Configuration and setup
  - `mcp__sensei-mcp__dojo_logic`: System implementation
  - `mcp__sensei-mcp__dojo_model`: Model design patterns
  - `mcp__sensei-mcp__dojo_test`: Testing strategies
  - `mcp__sensei-mcp__dojo_token`: Token standards
  - `mcp__sensei-mcp__dojo_sensei`: Comprehensive guidance

#### Cairo Coder MCP
- **Purpose**: Cairo language assistance and Starknet development
- **Tool**: `mcp__cairo-coder__assist_with_cairo`
- **Parameters**:
  - `query`: Development question
  - `codeSnippets`: Context code
  - `history`: Conversation context

#### Installation Required
Both MCP servers must be installed for optimal subagent performance:
```bash
# Sensei MCP
claude mcp add sensei-mcp npx github:dojoengine/sensei-mcp

# Cairo Coder MCP (requires API key from cairo-coder.com)
claude mcp add cairo-coder -e CAIRO_CODER_API_KEY=YOUR-KEY -- npx -y @kasarlabs/cairo-coder-mcp
```

## Subagent Ecosystem Architecture

### Role Distribution
The 7 subagents cover the complete Dojo development lifecycle:

```
Development Flow:
├── Dojo Game Designer → Designs mechanics and tokenomics
├── Dojo Cairo Developer → Implements smart contracts
├── Dojo UI/UX Designer → Creates user experience flows
├── Dojo Frontend Engineer → Builds client applications
├── Dojo DevOps Engineer → Deploys infrastructure
├── Dojo Security Auditor → Ensures contract safety
└── Dojo Data Analyst → Monitors and optimizes
```

### Technology Stack Coverage
- **Smart Contracts**: Cairo, Dojo ECS, World contract, Systems, Models
- **Infrastructure**: Slot CLI, Katana sequencer, Torii indexer
- **Frontend**: React, TypeScript, dojo.js SDK, Starknet.js
- **Data**: GraphQL, gRPC, SQLite, analytics pipelines
- **Security**: Cairo auditing, economic attack vectors, access controls

### Key Dojo Concepts for All Subagents

#### Entity-Component-System (ECS)
- **Entities**: Unique identifiers (player addresses, generated IDs)
- **Components**: Models defining data structure (Position, Health, Inventory)
- **Systems**: Smart contracts containing game logic

#### World Contract
- **Central Database**: Stores all models and their data
- **Permission Manager**: Controls read/write access via namespaces
- **Event Hub**: Emits events for state changes
- **Resource Registry**: Manages models, systems, contracts

#### Dojo Toolchain
- **Sozo**: CLI for building, testing, and deploying
- **Katana**: Local Starknet sequencer for development
- **Torii**: Indexing engine with GraphQL/gRPC APIs
- **Slot**: Cartridge's deployment and scaling infrastructure

### Subagent Specialization Areas

#### Development Roles
- **Cairo Developer**: ECS implementation, gas optimization, testing
- **Frontend Engineer**: dojo.js integration, real-time synchronization
- **DevOps Engineer**: Slot deployments, monitoring, scaling

#### Design & Strategy Roles  
- **Game Designer**: Tokenomics, player incentives, game mechanics
- **UI/UX Designer**: User flows, wireframes, blockchain UX patterns
- **Data Analyst**: Player behavior, economic metrics, performance analytics

#### Quality Assurance
- **Security Auditor**: Vulnerability assessment, access control, economic exploits

### Maintenance and Updates

#### Regular Review Schedule
- **Monthly**: Check for Dojo framework updates and new features
- **Quarterly**: Comprehensive review of all subagent accuracy
- **As-needed**: When major Dojo releases or Cartridge updates occur

#### Update Process
1. **Monitor Sources**: Watch Dojo GitHub, Discord, and documentation updates
2. **Identify Changes**: Note API changes, new features, deprecated functionality
3. **Update Subagents**: Modify affected subagent files with current information
4. **Verify Accuracy**: Test claims against official documentation
5. **Maintain Separation**: Ensure role boundaries remain clear

## Best Practices

### When Creating New Subagents
1. **Research First**: Thoroughly understand the domain before writing
2. **Verify Claims**: Every technical statement should be documentable
3. **Maintain Boundaries**: Ensure clear separation from existing subagents
4. **Include Examples**: Reference real Dojo projects and patterns
5. **Update Dependencies**: Consider impact on related subagents

### When Updating Existing Subagents
1. **Systematic Review**: Use the todo system to track progress
2. **Parallel Research**: Use multiple tool calls for efficiency
3. **Cross-Reference**: Verify changes don't conflict with other subagents
4. **Test Accuracy**: Ensure all updates reflect current documentation
5. **Document Changes**: Note what was updated and why

### Quality Assurance Checklist
- [ ] All API methods and syntax are current
- [ ] No outdated framework concepts or constraints
- [ ] Clear role separation from related subagents
- [ ] Dojo-specific terminology and concepts included
- [ ] Practical, actionable skills and deliverables listed
- [ ] Links to official documentation where relevant
- **Clear structure** - Consistent sections across all READMEs