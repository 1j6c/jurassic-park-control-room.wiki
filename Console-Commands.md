# Console Commands

The console is a csh prompt on `jpsys`. Up and down arrows walk the history, Tab completes commands and paths, Ctrl+L clears, Ctrl+C cancels a prompt.

System log lines (the ones starting with `***`) arrive on their own. They're the park talking.

## Park systems

| Command | What it does |
|---|---|
| `status` | One screen with the state of everything |
| `access <system>` | Opens a panel: `access main program grid`, `access security`, `access tour`, `access cameras`, `access power`, `access cryo`, `access phones`, `access dock`, `access weather`, `access map` |
| `fences` | List the twelve circuits |
| `fences test` | Pulse every circuit and report continuity |
| `fences reset` | Re-energize everything that's down. The command you'll need at the end |
| `sensors` | Sensor network status |
| `tour` / `tour stop` / `tour resume` / `tour return` | The tour program |
| `cameras` | Video status |
| `power` | Generators and breakers |
| `cryo` | The embryo vault |
| `phones` / `phones test` / `phones call mainland` | The PBX |
| `dock` | The east dock |
| `weather` | Storm watch |
| `map` | The island |
| `locks` / `locks engage` / `locks release` | Visitor center door locks |
| `ack` | Acknowledge the current alarm |
| `people` | Logged-in sessions |
| `open <panel>` | Open any panel by id |

## Investigation

| Command | What it does |
|---|---|
| `who` / `w` | Who's logged in, from where, doing what |
| `ps` / `top` | Processes. Watch this one after Nedry leaves |
| `kill <pid>` | Try it on 4127 |
| `keychecks` | The keystroke audit log from workstation 3 |
| `log [n]` / `syslog` | The last n lines of the system log |
| `timeline` | The evening's events, done and pending |

## Files

`ls [-l] [-a] [path]`, `cd`, `pwd`, `cat`, `more`, `head`, `file`, `find <name>`. See [[File System]].

## The machine

`date`, `uname`, `hostname`, `uptime`, `whoami`, `id`, `df`, `free`, `man <cmd>`, `echo`, `clear`.

## The scenario

| Command | What it does |
|---|---|
| `shutdown` | Cuts all park power. Asks first. This is how the film does it |
| `reboot` | Tells you to go to the shed |
| `scenario status` / `pause` / `resume` / `skip` / `restart` | Control the timeline |
| `timescale <n>` | Park seconds per real second (default 3) |
| `fsn` / `unix` | The 3D file system navigator |
| `mute` / `unmute` | Sound |
| `nocrt` | Toggle the scanlines |
| `help` | This list, shorter |

## fsn keys

Left and right move between sibling directories, up goes into the first child, down (or Backspace) goes to the parent, Tab cycles the files on the current platform, Enter opens the selected file, Escape closes it. Clicking a platform flies to it.

There are about thirty more commands that `help` doesn't mention. See [[Secrets]] if you must.
