# Unread turns and recaps

`trailboss live` marks a session that finished a turn you haven't seen: one that ended after you last marked it seen and after your last prompt to it (replying means you saw it). A session's row also counts its branches and started agents with unread replies.

```sh
trailboss seen claude:<id>            # mark it seen; --unread marks its last turn unread again
trailboss recap                       # what each session with unread turns did while you were away
trailboss recap claude:<id> --since 2h
```

Recaps count shell commands, tests and builds for every agent (pass or fail where the agent records it).

A recap is one line ("api while you were away (42m): 3 turns, 6 files, 11 commands, cargo test passed, at prompt"), then the last thing it said, its model, context and cost. Marks are kept next to the index (session ids and times only). In Herdr, Live rows show the unread badge and the recap, and going to an agent from the mod marks it seen.
