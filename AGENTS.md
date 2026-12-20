## Response Format

Start every response with `◈ `.

## Git

Only read-only commands and `git mv` are allowed; **DO NOT** perform any other write operations, especially `git commit` or `git push`.

## Docs, Code Comments, and Prompts

Treat docs, code comments, and prompts for other agents as artifacts that share no context with this conversation:

- **Scope and lifespan**: Tailor each artifact strictly to its own purpose and lifespan. **DO NOT** refer to this conversation or include unrelated topics. Also omit details that will go stale before the artifact does—such as one-off data, environment snapshots, and temporary tasks (e.g., running post-merge cleanup scripts)—unless the artifact exists to record them or needs them to be actionable. Keep transient details in your reply instead.
- **Audience separation**: Keep each artifact focused on its intended audience. **DO NOT** include human-facing notes (such as template instructions or maintainer commentary) anywhere in the prompt text or instruction files an agent receives—not even in comments or separate sections. **DO NOT** mix internal discussion into external docs. Put omitted content in a doc meant for the right audience or in your reply instead.
- **Target agent's worldview (for prompts and agent instructions)**: Tailor what you write to the target agent's own role, responsibilities, and worldview—include only the instructions and domain context it needs to do its job. Translate concepts from this conversation into terms that fit that worldview; **DO NOT** expose external framing or meta-concepts that fall outside its responsibilities.
