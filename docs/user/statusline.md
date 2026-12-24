# Status line

`trailboss statusline` prints one short line, such as `2 need you (w1:p3) · $12.48 today · 5h 42%, pace 78%`: how many agents need you and the first one's terminal, today's cost, and Claude's 5-hour window and its pace. `--json` gives the same parts. It's cached briefly and Claude's quota is fetched in the background (or taken from a recent `trailboss quota`), so it's cheap to run every few seconds; `--no-quota` leaves the quota out. Trailboss never edits these files; add the line yourself:

```jsonc
// Claude Code: ~/.claude/settings.json
"statusLine": { "type": "command", "command": "trailboss statusline" }
```

```sh
# tmux: ~/.tmux.conf
set -g status-right '#(trailboss statusline)'
set -g status-interval 10

# zsh
setopt PROMPT_SUBST
RPROMPT='$(trailboss statusline --no-quota)'

# bash
PS1='$(trailboss statusline --no-quota) \$ '
```
