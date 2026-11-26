# Kernel Messages Popup Window.

Background process/script waits for new kernel messages and pops up a terminal running "dmesg -wT" to display them.
It's a normal terminal that the user can hide or move around.
The underlying wait might have to use dmesg to get the same filtering.
Using dmesg gets me the syntax coloration and tail/following behavior--there
may be related messages following the first one.

## Usage

`kmsg-popup` is a bash script. It runs `dmesg -W` (follow only new messages) and,
when a line arrives and no viewer is open, opens a terminal running `dmesg -wT`.
The viewer trims dmesg's timestamps from `[Thu Nov 26 14:40:31 2026]` to
`[14:40:31]`, keeping its colors, so long lines are less likely to wrap. Lines longer than the window are cut off
at the right edge rather than wrapped; set `KMSG_WRAP=1` to wrap them instead.
Two seconds after a burst of messages ends, the viewer is raised to the front,
so it lands on top of anything the event opened, such as a file manager for a
new thumb drive. Stopping the watcher (Ctrl-C, kill, logout) closes the viewer.
Close the terminal whenever you like; the next kernel message opens a new one.

The viewer runs under `flock`, so "is the viewer still open?" is just "is the lock
held?". No PID tracking, and it works with any terminal (even gnome-terminal,
which hands its windows to a server process). A burst of messages, such as a USB
device enumerating, opens only one window.

Try it in the foreground:

    ./kmsg-popup

Install and start it at login (Cinnamon, GNOME, XFCE, etc.):

    install -m 755 kmsg-popup ~/.local/bin/
    install -m 644 kmsg-popup.desktop ~/.config/autostart/

Your user must be able to run `dmesg` (true when `kernel.dmesg_restrict = 0`,
or when you're in the right group).

### Configuration (environment variables)

| Variable | Meaning | Default |
|---|---|---|
| `KMSG_TERMINAL` | Prefix that runs a command in a new terminal window, e.g. `xterm -e`, `gnome-terminal --` | first of ghostty, kitty, gnome-terminal, xterm, x-terminal-emulator |
| `KMSG_LEVELS` | Only these levels trigger a popup, e.g. `emerg,alert,crit,err,warn` | all levels |
| `KMSG_IGNORE` | Extended regex; matching messages never trigger a popup | none |
| `KMSG_FONT_SIZE` | Viewer font size in points. The terminal renders at this size, so text stays sharp. | `20` |
| `KMSG_COLS` | Viewer width in columns, or `auto` to fit the screen (uses `xrandr`) | `150` |
| `KMSG_WIDTH_PCT` | Share of the screen width that `auto` fills | `95` |
| `KMSG_WRAP` | `1` wraps long lines; `0` cuts them off at the window edge | `0` |
| `KMSG_ROWS` | Viewer height in rows | `30` |
| `KMSG_RAISE_DELAY` | Seconds after the last message of a burst before the viewer is raised to the front with `wmctrl`; `0` never raises | `2` |
| `KMSG_TITLE` | Viewer window title, used to find it for raising | `Kernel-messages` |
| `KMSG_VIEW_CMD` | Shell command the terminal runs | `dmesg -wT`, timestamps trimmed |

Ignored messages still show up in an open viewer. Example for noisy chatter:

    KMSG_IGNORE='hogged CPU|wireless extensions' kmsg-popup

Note that USB plug/unplug messages are `info` level, so restricting `KMSG_LEVELS`
to errors and warnings will stop them from popping up the window.
