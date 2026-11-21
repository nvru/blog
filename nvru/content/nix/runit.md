+++
title = "runit: Simple, Fast, Easy"
date = "2026-11-01"
author = "nvru"
description = "A short guide to runit on Void Linux: /var/service, run scripts, sv commands, user services, and PipeWire."
tags = ["runit", "void", "linux", "services", "pipewire"]
draft = false
+++

## Overview

runit is a small init system built on one idea:

> **A service is a directory with an executable `run` script.**

No unit files, no dependency graph, no enable database. If the directory exists
and has no `down` file, runit runs `./run`.

**Root:** system commands assume a root shell. Prefix with `sudo` or `doas` if
needed. **User services:** run as yourself.

**Editors:** `vi file`, `vim file`, or `nano file`. In nano, use `Ctrl+O`,
`Enter`, `Ctrl+X` to save and quit. In vi/vim, press `i`, type, then `Esc`,
`:wq`, `Enter`.

## Process Model

```text
runit (PID 1)
└── runsvdir /var/service
    ├── runsv sshd
    │   └── ./run
    └── runsv runsvdir-nvru
        └── chpst -u nvru:groups runsvdir ~/.config/service
            └── runsv pipewire
                └── ./run
```

`runsvdir` rescans every five seconds and starts one `runsv` per service
directory. `runsv` runs `./run`, restarts it, and listens to `sv`.

## Service Chain

`/var/service` is a chain of symlinks:

```text
/var/service
  -> ../run/runit/runsvdir/current
     -> /etc/runit/runsvdir/current
        -> default
           -> /etc/runit/runsvdir/default/
              ├── sshd           -> /etc/sv/sshd
              ├── NetworkManager -> /etc/sv/NetworkManager
              └── ...
```

So `/var/service/myservice` resolves to
`/etc/runit/runsvdir/default/myservice`.

- `/var/service` is the stable name.
- `/run` is volatile.
- `current` is the active runlevel.
- `default` holds symlinks to `/etc/sv`.

**Quick test:** create the service directory directly in `/var/service`.

```bash
mkdir /var/service/myservice
vi /var/service/myservice/run
chmod +x /var/service/myservice/run
```

It works, but the service lives in `default`, so it disappears from the active
set if you switch runlevels with `runsvchdir`.

**Recommended:** keep the definition in `/etc/sv` and symlink it into
`/var/service`.

```bash
mkdir -p /etc/sv/myservice
vi /etc/sv/myservice/run
chmod 755 /etc/sv/myservice/run
ln -s /etc/sv/myservice /var/service/myservice
```

The symlink **is** the enable switch. Remove it to disable the service; the
definition stays in `/etc/sv`.

## Run Script

```sh
#!/bin/sh
exec 2>&1

export HOME=/root
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

[ -r ./conf ] && . ./conf

exec /usr/local/bin/mydaemon --foreground
```

- Make it executable: `chmod +x run`.
- Stay in the foreground. No `&`, no daemonize flag, no PID file.
- Use `exec` so `runsv` supervises the real process.
- Use absolute paths and set `HOME`, `PATH`, and other variables yourself.
- `runsv` starts in the service directory, so `./conf` works.

The service starts automatically unless a `down` file exists. `sv up` starts it
immediately; `sv start` also waits up to seven seconds and runs `./check` if
present. Both remove `down`.

## Service Directory

```text
/etc/sv/myservice/
├── run          # required, executable
├── finish       # optional, runs after ./run exits
├── check        # optional, readiness test
├── conf         # optional, if your run sources it
├── log/
│   └── run      # optional, svlogd
├── supervise/   # created by runsv at runtime
└── down         # created by sv down
```

- `run` is the only file runit starts automatically.
- `finish` gets the exit code as `$1` and the wait status as `$2`.
- `check` exits `0` when ready; used by `sv start`, `restart`, and `check`.
- `conf` is not magic; your `run` must source it.
- `supervise/` and `down` are runtime state.

For logs, add `log/run`:

```sh
#!/bin/sh
exec svlogd -tt /var/log/myservice
```

## sv Commands

For system services, run `sv` as root.

| Command                      | Meaning                                     |
| ---------------------------- | ------------------------------------------- |
| `sv status myservice`        | Show state, PID, and uptime.                |
| `sv up myservice`            | Start and keep restarting.                  |
| `sv down myservice`          | Stop and keep down.                         |
| `sv once myservice`          | Start once, do not restart.                 |
| `sv start myservice`         | `up` + wait + `check`.                      |
| `sv stop myservice`          | `down` + wait.                              |
| `sv restart myservice`       | `term`, `cont`, `up`, then wait.            |
| `sv try-restart myservice`   | Restart only if running.                    |
| `sv force-restart myservice` | Restart, `KILL` on timeout.                 |
| `sv force-stop myservice`    | Stop, `KILL` on timeout.                    |
| `sv reload myservice`        | Send `HUP`, then report.                    |
| `sv check myservice`         | Wait for the requested state.               |
| `sv exit myservice`          | Stop and tell `runsv` to exit.              |
| `sv shutdown myservice`      | `exit`, then wait for `runsv` to terminate. |

Signals: `sv pause`, `cont`, `hup`, `alarm`, `interrupt`, `quit`, `1`, `2`,
`term`, `kill`. `sv` only checks the first character, so `sv t` means `sv term`.

Options:

- `-v` waits for low-level commands.
- `-w sec` changes the timeout and implies `-v`.
- `SVDIR=/path` changes the default service directory.
- `SVWAIT=sec` changes the default timeout.

> **`sv down` is persistent.** It writes a `down` file, so the service stays
> down across reboots until `sv up` removes it.
>
> **`sv exit` is not disable.** `runsvdir` starts a new `runsv` for any service
> directory that still exists. Use `sv down` or remove the symlink.

## User Services

Run desktop daemons such as PipeWire as yourself. A root-owned launcher drops
privileges once, then lets you manage services without root.

`runsvdir-nvru` is an arbitrary name. Use `runsvdir-alice`, `user-services`, or
anything else. Keep `/etc/sv/<name>`, `/var/service/<name>`, and the `sv`
commands consistent.

Create `/etc/sv/runsvdir-nvru/run`:

```sh
#!/bin/sh

export USER="nvru"
export HOME="/home/nvru"

groups="$(id -Gn "$USER" | tr ' ' ':')"
svdir="$HOME/.config/service"

exec chpst -u "$USER:$groups" runsvdir "$svdir"
```

- `USER` and `HOME` give the environment that `chpst` does not create.
- `groups` converts spaces to colons for `chpst -u user:group1:group2`.
- `svdir` is the directory you own. Change it freely.
- `exec chpst ...` drops privileges and becomes the user `runsvdir`.

As the user, create the service directory:

```bash
install -d -m 700 "$HOME/.config/service"
```

As root, enable the launcher:

```bash
chmod 755 /etc/sv/runsvdir-nvru/run
ln -s /etc/sv/runsvdir-nvru /var/service/runsvdir-nvru
```

As the user, add a service:

```bash
mkdir -p "$HOME/.config/service/hello"
cat > "$HOME/.config/service/hello/run" <<'EOF'
#!/bin/sh
exec 2>&1
exec tail -f /dev/null
EOF
chmod +x "$HOME/.config/service/hello/run"
```

Use the full path, or set `SVDIR`:

```bash
sv status "$HOME/.config/service/hello"
SVDIR="$HOME/.config/service" sv status hello
```

Do **not** casually run `sv restart runsvdir-nvru` or `sv down runsvdir-nvru`.
`runsvdir` exits on `TERM` without stopping its child `runsv` processes. Send
`HUP` instead:

```bash
sv hup runsvdir-nvru
```

`runsvdir` sends `TERM` to its children, exits, and the root `runsv` starts the
launcher again. This is also how you apply changes to the launcher.

To disable the whole tree:

```bash
sv down runsvdir-nvru
pkill -TERM -u nvru -x runsv || true
rm /var/service/runsvdir-nvru
```

### PipeWire

`~/.config/service/pipewire/run`:

```sh
#!/bin/sh

# runsvdir does not start a login session, so provide XDG_RUNTIME_DIR here.
: "${XDG_RUNTIME_DIR:=/run/user/$(id -u)}"
export XDG_RUNTIME_DIR

# Without the runtime directory PipeWire cannot create its sockets.
# Exit and let runsv retry after one second.
[ -d "$XDG_RUNTIME_DIR" ] || exit 1

# Use the session bus when it exists. PipeWire works without D-Bus, but
# rtkit (realtime scheduling) and some portal/Bluetooth features need it.
if [ -S "$XDG_RUNTIME_DIR/bus" ]; then
	export DBUS_SESSION_BUS_ADDRESS="unix:path=$XDG_RUNTIME_DIR/bus"
fi

# Optional per-service configuration.
[ -r ./conf ] && . ./conf

# Stay in the foreground so runsv can supervise PipeWire directly.
exec pipewire
```

`~/.config/service/pipewire/log/run`:

```sh
#!/bin/sh

# Forward service output to syslog with the pipewire tag.
exec vlogger -t pipewire -p daemon
```

- `XDG_RUNTIME_DIR` defaults to `/run/user/$(id -u)`.
- If it is missing, the script exits and `runsv` retries after one second.
- `DBUS_SESSION_BUS_ADDRESS` is set only if the session bus socket exists.
- `exec pipewire` lets `runsv` supervise PipeWire directly.
- `vlogger` sends the service output to syslog, tagged `pipewire` with the `daemon` facility.
