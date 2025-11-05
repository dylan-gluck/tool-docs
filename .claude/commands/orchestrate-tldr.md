---
description: Orchestrate specialized @agent-man-pages to document all user-installed cli tools listed in tools.json. Spawns N agents in parallel to create man-page documentation, then updates tools.json to mark completed items.
argument-hint: "[number-of-agents] [iterations]"
allowed-tools: Bash(jq:*), Bash(head:*), Read, Task, Edit
---

# Orchestrate Parallel Documentation of CLI Tools

This command orchestrates the parallel documentation of CLI tools listed in `tools.json` by spawning multiple man-page agents simultaneously. Each agent uses the `/tldr` command to generate documentation.

## Configuration

Parse arguments with these defaults:
- `$1` = number-of-agents (default: 6, max: 10)
- `$2` = iterations (default: 1)

## Orchestration Workflow

For each iteration, execute the following steps in sequence:

### Step 1: Validate Configuration

1. Parse the number-of-agents argument:
   - If `$1` is provided and is a number: Use that value
   - If `$1` is not provided or invalid: Use default of 6
   - If `$1` exceeds 10: Set to maximum of 10 and warn user

2. Parse the iterations argument:
   - If `$2` is provided and is a number: Use that value
   - If `$2` is not provided or invalid: Use default of 1

3. Display the configuration being used:
   ```
   Configuration:
   - Number of agents: [N]
   - Iterations: [I]
   - Current iteration: [X of I]
   ```

### Step 2: Query Undocumented Tools

Use Bash with jq to query tools.json and select N tools where `docs: false`:

```bash
jq -r --argjson limit [N] '.tools[] | select(.docs == false) | .command' tools.json | head -n [N]
```

This will output up to N tool names, one per line.

**Important**: If fewer than N tools are available, process only the available tools. If zero tools are available, report completion and exit.

### Step 3: Spawn Parallel Agents

**CRITICAL**: All agents for this iteration MUST be spawned in a SINGLE response using multiple Task tool calls.

For each tool name retrieved in Step 2, create a Task with these specifications:

**Task Configuration**:
- **Agent Name**: `man-pages` (specialized agent for documentation)
- **Task Description**: Clear, specific instruction for this single tool
- **Instruction Format**: "Create a tldr guide for `[tool-name]` and save it to `docs/man-[tool-name].md`"

**Example Task Invocations** (all in one response):
```
Task(man-pages, "Create a tldr guide for `jq` and save it to `docs/man-jq.md`")
Task(man-pages, "Create a tldr guide for `git` and save it to `docs/man-git.md`")
Task(man-pages, "Create a tldr guide for `docker` and save it to `docs/man-docker.md`")
Task(man-pages, "Create a tldr guide for `kubectl` and save it to `docs/man-kubectl.md`")
Task(man-pages, "Create a tldr guide for `npm` and save it to `docs/man-npm.md`")
Task(man-pages, "Create a tldr guide for `curl` and save it to `docs/man-curl.md`")
```

**Important Notes**:
- DO NOT wait between Task calls - invoke all N tasks simultaneously
- DO NOT execute /tldr yourself - each agent will use it internally
- The agent will call `/tldr [tool]` to fetch raw documentation, then process and write the guide
- DO NOT proceed to Step 4 until ALL agents have completed their tasks
- Monitor agent progress and capture which tools were successfully documented

### Step 4: Update tools.json

**CRITICAL**: Only execute this step after ALL agents from Step 3 have completed.

1. Read the current state of tools.json
2. Verify which documentation files were actually created in `docs/`
3. For each successfully documented tool, update its entry in tools.json:
   - Change `"docs": false` to `"docs": true`
4. For any tools where the agent was not able to identify man pages, update its entry in tools.json:
   - Change `docs: false` to `docs: "failed"`.

Use the Edit tool to update tools.json atomically:
- Match the exact JSON structure
- Update only the tools that were successfully documented or failed during that iteration
- Preserve all other entries and formatting

Example edit for a single tool:
```
OLD: { "command": "jq", "docs": false }
NEW: { "command": "jq", "docs": true }
```

4. Verify the update was successful by reading tools.json again

### Step 5: Report Results

After updating tools.json, provide a comprehensive summary:

```markdown
## Iteration [X of I] Complete

**Agents Spawned**: [N]
**Tools Documented**: [list of tool names]
**Documentation Location**: docs/man-[tool].md

**Tools Marked as Documented in tools.json**:
- [tool1]
- [tool2]
- [tool3]
...

**Remaining Undocumented Tools**: [count]
```

### Step 6: Handle Multiple Iterations

If `iterations > 1`, repeat Steps 2-5 for each iteration:
- Query the next batch of N undocumented tools
- Spawn N new agents in parallel
- Update tools.json after completion
- Report results

Continue until either:
- All iterations are complete, OR
- No more undocumented tools remain

## Error Handling

- If jq is not available: Report error and exit
- If tools.json is malformed: Report error and exit
- If an agent fails: Log the failure but continue with remaining agents
- If no tools need documentation: Report completion status
- If tools.json update fails: Report error and do NOT proceed to next iteration

## Final Summary

After all iterations complete, provide a final summary:

```markdown
## Orchestration Complete

**Total Iterations**: [I]
**Total Agents Spawned**: [total]
**Total Tools Documented**: [count]

**All Documentation Files**: docs/man-*.md

**Status**: All requested iterations completed successfully.

**Next Steps**:
- Review generated documentation in docs/ directory
- Verify tools.json has been updated correctly
- Run additional iterations if more tools need documentation: /orchestrate-tldr [N] [I]
```

## Usage Examples

**Example 1**: Document 6 tools in one iteration (default)
```
/orchestrate-tldr
```

**Example 2**: Document 10 tools in one iteration
```
/orchestrate-tldr 10
```

**Example 3**: Document 5 tools per iteration, 3 iterations (15 tools total)
```
/orchestrate-tldr 5 3
```

**Example 4**: Document all remaining tools in batches of 8
```
/orchestrate-tldr 8 999
```
(Will stop when no more tools remain)
