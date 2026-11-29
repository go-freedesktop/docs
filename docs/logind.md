# logind

[![Go Reference](https://pkg.go.dev/badge/github.com/go-freedesktop/logind.svg)](https://pkg.go.dev/github.com/go-freedesktop/logind)

Watcher for the session and power signals of systemd-logind
([`org.freedesktop.login1`](https://www.freedesktop.org/software/systemd/man/latest/org.freedesktop.login1.html)):
the session is locked or unlocked, the machine goes to sleep or wakes, the machine
shuts down. It is how a program closes what must not stay open (an unlocked vault, a
mounted share) when the user walks away. Pure Go, `CGO_ENABLED=0`, over
[godbus](https://github.com/godbus/dbus).

```go
events, err := logind.Watch(ctx) // closed when ctx is done or the bus goes away
if err != nil {
	// logind unreachable, or no login session: nothing is watched.
}
for ev := range events {
	switch ev {
	case logind.Lock, logind.Sleep, logind.Shutdown:
		closeEverything()
	}
}

locked, err := logind.Locked() // the session's LockedHint, once
```

| Event      | logind says                                           |
|------------|-------------------------------------------------------|
| `Lock`     | `Session.Lock`, or `LockedHint` became true           |
| `Unlock`   | `Session.Unlock`, or `LockedHint` became false        |
| `Sleep`    | `Manager.PrepareForSleep(true)`                       |
| `Resume`   | `Manager.PrepareForSleep(false)`                      |
| `Shutdown` | `Manager.PrepareForShutdown(true)`                    |

Only logind's own signals are believed, and the session signals only for the login
session of the calling process. Off Linux, `Watch` returns `ErrUnsupported`.

## Install

```sh
go get github.com/go-freedesktop/logind
```

The full API is on [pkg.go.dev](https://pkg.go.dev/github.com/go-freedesktop/logind).
Source: [github.com/go-freedesktop/logind](https://github.com/go-freedesktop/logind).
