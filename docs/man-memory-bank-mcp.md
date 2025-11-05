# memory-bank-mcp

A Model Context Protocol (MCP) server that provides persistent memory management for Claude and other AI models. Enables saving, retrieving, and managing conversational memories across sessions.

## Common Use Cases

- Store important information, context, or decisions from conversations for future reference
- Maintain persistent notes and memories across multiple Claude sessions
- Organize and retrieve previously captured information using search functionality
- Share context between different conversations and projects
- Track decisions, outcomes, and lessons learned over time

## Essential Commands

**Starting the server**
```bash
memory-bank-mcp
```
Starts the MCP server that Claude can connect to for memory operations.

**Core Operations**
- `save_memory` - Store information to persistent memory
- `retrieve_memory` - Fetch previously stored memories
- `list_memories` - Display all saved memories
- `search_memories` - Find memories using keywords or search terms
- `delete_memory` - Remove specific memory entries
- `update_memory` - Modify existing memory entries

## Practical Examples

**Save a memory during a conversation**
```
User: "Remember that I prefer 4-space indentation in Python code"
Claude uses: save_memory with key "python_indentation" and value "4-space"
```

**Retrieve project context**
```
User: "What was our approach to API versioning?"
Claude uses: retrieve_memory to fetch previously stored API design decisions
```

**Search for related memories**
```
Claude uses: search_memories with term "deployment" to find all deployment-related notes
```

**List all saved memories**
```
Claude uses: list_memories to display complete memory bank
```

## Important Notes

- Memories persist across Claude sessions when properly configured
- The MCP server must be running for memory operations to function
- Memory entries should use clear, descriptive keys for easy retrieval
- Search functionality supports partial matching and keyword filtering
- Memory bank is user-specific and isolated between different users
- Regular cleanup of outdated memories helps maintain performance

## Configuration

Ensure the memory-bank-mcp server is properly configured in your Claude settings or MCP configuration file for persistent memory access across sessions.
