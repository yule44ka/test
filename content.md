Articles:  
- https://steve-yegge.medium.com/introducing-beads-a-coding-agent-memory-system-637d7d92514a  
- https://betterstack.com/community/guides/ai/beads-issue-tracker-ai-agents/  

GitHub:  
- https://github.com/steveyegge/beads  

## Problems

### Agent with Markdown-based planning
1. **Dementia/amnesia problem**  

2. **No dependencies between tasks**  

3. **Markdown is unstructured**  

4. **Markdown file explosion**

5. **Incorrect tracking of completed tasks**  


### Agent behavior
1. **Denial / abandoning work near the end of the context window**  
   Beads helps solve this because you can simply kill your agents after they complete each assignment. Beads helps agents easily find where they need to continue development.

2. **Ignoring errors**  
   Agents will no longer ignore problems that are “unrelated” to them.  
   Instead, your agents will say: “I noticed all your tests are broken by *someone else*, and I created issue #397 so they work again.”

## Benefits / Improvements
Beads is distributed by nature. You can run worker agents on multiple machines in the same project, using the same Beads database backed by Git in the same project as your code. Any merge conflicts will be automatically resolved by Beads.

## Hypotheses
If you break `bd` tasks into smaller ones, then each session becomes quadratically cheaper, and your agents will make more balanced decisions overall, because by doing only one small task at a time they tend to be near the beginning of their context windows.

# High-level system architecture
A centrally managed database, but behind the scenes it writes issues into Git as JSONL lines. It performs intelligent merging when conflicts occur.

## Tasks tree
Beads uses a hierarchical task structure built around epics, tasks, and dependencies.  
An agent queries the database to find an epic, analyzes its description, creates a plan, and automatically creates related subtasks.

## Main components

### SQLite database storage
At its core, Beads uses a local SQLite database (`beads.db`) stored in the `.beads` folder in your project directory. This database contains all tasks, their statuses, priorities, descriptions, and relationships.

### JSON-L
Storing SQLite binary files directly in Git creates problems. Binary files are not human-readable, and any change produces a completely new binary file, making merges and conflict resolution almost impossible.  
Beads solves this with an additional file: `issues.jsonl`.  
JSON-L (JSON Lines) is a text format where each line is a valid JSON object.  
When the SQLite database changes, a background daemon automatically exports the changes as new lines into the `issues.jsonl` file.  
This text file is the only issue-related file that gets committed to Git.

### Two-way synchronization mechanism
![[Pasted image 20260216150218.png]]

**Sending changes**: When user A closes a task, the local SQLite database is updated. The Beads daemon appends a new JSON object representing that change to `issues.jsonl`. User A commits and pushes this text file to the remote repository.

**Receiving changes**: When user B pulls changes from the repository, they get the updated `issues.jsonl`. Their local Beads daemon detects the change and automatically imports the new information, updating their local SQLite database accordingly.

This architecture ensures that all project participants maintain a perfectly synchronized and up-to-date view of the project status while still using the familiar Git workflow.

## Files
The `.beads` folder contains several important files:
- `beads.db`: The main SQLite database storing all project issues locally.  
- `beads.db-shm` and `beads.db-wal`: Temporary files used by SQLite’s Write-Ahead Logging (WAL) mode for performance and concurrent read access.  
- `issues.jsonl`: A text log of all database changes. This is the file you commit to Git.  
- `config.yaml`: A local configuration file containing API keys and model parameters. Usually added to `.gitignore` to avoid committing secrets.  
- `daemon.*`: Files related to the background daemon process (`daemon.log`, `daemon.pid`, `daemon.lock`) that handles automatic sync between `beads.db` and `issues.jsonl`.  
- `bd.sock`: A Unix socket file enabling communication between the `bd` CLI, AI agents, and the Beads database.

# Development

## Start
Creating an epic includes specifying its name, type, priority, and description:

```command
bd create "Brew UI" -t epic -p 1 --description="A React application to view, search, and manage Homebrew-installed packages with beautiful UI and dependency visualization"
```

An agent given the task “Read the epic description and create tasks within the epic that make sense for executing the assignment” should:
1. Query the database to retrieve epic information.  
2. Analyze the requirements.  
3. Create logical subtasks (setup, component building, dependency visualization).  
4. Run `bd create` commands linking the new tasks to the parent epic.

## Resume and update
1. **Check for ready tasks**: run `bd ready` to get a list of tasks to work on.  
2. **Choose a task**: pick the highest-priority task from the list.  
3. **Update status**: mark the task as in progress.

```command
bd update <issue-id> --status in_progress
```

4. **Do the work**: write code, create files, or perform required actions.  
5. **Mark as done**: close the task after verification.

```command
bd close <issue-id> --reason "Implemented"
```

6. **Repeat**: go back to step 1, since completing one task may unblock others.

This cycle continues until `bd ready` returns no open tasks, indicating the project is complete.

## Extras (“perks”)
1. While the CLI provides power and precision, Beads also includes a web UI for a graphical overview.  
2. You can import tasks from Jira projects into the local Beads database and export tasks created in Beads back to Jira.  
3. In large projects, thousands of issues accumulate over time. The `bd compact` command implements “agent memory decay” to manage database growth:  
   1. **Analyze**: identify old, closed issues (e.g., closed more than 30 days ago).  
   2. **Summarize**: use an LLM to read the full issue content and generate concise summaries.  
   3. **Apply**: replace the detailed issue description with the generated summaries, marking them as “compacted.”  
