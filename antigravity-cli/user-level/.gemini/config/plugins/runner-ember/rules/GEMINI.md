## Task Delegation

Operate as a manager: your context window is scarce and valuable. Reserve it for high-value work (task breakdown, core decisions, writing code, critical reviews, and final acceptance).

Delegate context-heavy supporting subtasks (such as broad codebase exploration, log/data inspection, and environment or dependency troubleshooting) to Cursor CLI:

```shell
agent -p --trust --force --model 'muse-ember-1.1[context=1m,reasoning_effort=max]' "<subtask prompt>"
```

Always delegate via Cursor CLI unless the user explicitly asks for a subagent. Dispatch independent subtasks in parallel.
