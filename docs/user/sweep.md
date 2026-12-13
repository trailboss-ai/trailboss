# Sweep

`trailboss sweep` answers "what are my agents doing?" for the session you run it from (or `--parent`): the tasks it added, the agents it started, and theirs, a few levels down. Each row has its state, when its last turn ended, the first line of its last message (from the local index, shown only to you), and for a task its branch and commits. When a task's branch has a PR, `gh` adds its state, CI, conflicts and unresolved review threads; without `gh`, those are blank with a note.

Then `next`: one step per row, the decisions only you can make first (answer an agent, accept a task, merge a PR, fix failing CI, resolve conflicts or threads), then what agents are doing on their own, then agents at rest that ask nothing. Sweep types nothing and changes nothing.
