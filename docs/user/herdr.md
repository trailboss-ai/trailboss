# In Herdr

The [Trailboss mod](https://github.com/trailboss-ai/trailboss-herdr) is a thin frontend over the CLI's JSON:

- **Status block:** agents running, working and waiting; today's cost; the Claude 5-hour window and its pace; a **Resume N** button when a terminal lost its agent. It tracks sessions, notifies about agents outside Herdr, and resumes what a reboot lost when Herdr starts.
- **Dashboard** (Alt+Shift+T): Live (agents by folder or as a Board by state, Pin, Settle and Quiet on a row, spending over a limit on its row, sub-agents under the agent that started them, a running `until` loop on its row with Pause, Resume and Stop, and **Sweep ▸** on a row that started agents or tasks), Sessions, Usage, Quota and Stats tabs, plus an Insights window (Alt+Shift+I).
- **Thread** (Alt+Shift+C in an agent's terminal): its conversation beside the terminal, by day, with search, copy, copy code, and quote into the prompt; **Tree** shows the session among its forks, sub-agents and the agents it started. **⑂ Branch from here** asks a side question in a fork, as of a turn.
- **Install and update:** the mod checks the CLI's version and offers **Install** or **Update** when it's missing or too old, downloading the release to `~/.local/bin` only when you click.
- **Files, editor and Changes** (opt-in): each changed file badged with the agent that changed it; create, rename, move, drag and trash; a multi-tab editor with highlighting, word wrap and find and replace that never overwrites an agent's edit unseen; staging and discarding by hunk; review and undo by session.
- **Spaces with folders** (opt-in): Herdr's spaces list with folders up to four levels deep. Drag spaces in, or let rules file them by folder or machine; fold a folder and it still shows when something in it needs you; show one folder alone.
- It can take the places of the insights, session-history, stats and usage-bar mods in your layouts.

Install, options and details: [trailboss-herdr](https://github.com/trailboss-ai/trailboss-herdr).
