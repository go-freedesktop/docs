# gvfs

Mount an SMB or WebDAV location in the user's GNOME session through gvfs over
D-Bus (`org.gtk.vfs.MountTracker`). The share then shows up in GNOME Files like
one mounted from its sidebar, and the program can unmount it again. Pure Go,
`CGO_ENABLED=0`, over [godbus](https://github.com/godbus/dbus).

The program answers gvfs's own "ask password" request itself, with the user and
password it was given: no dialog appears and no secret is in a command line.

## API

| | |
|---|---|
| `Mount(ctx, uri, user, password) (mountPath, error)` | mounts; an already mounted location returns its path |
| `Unmount(ctx, uri) error` | unmounts; `ErrNotMounted` when nothing is mounted there |
| `NewClient(conn)` | the same two methods on a session-bus connection you own |

- `mountPath` is the gvfs-fuse path (`/run/user/<uid>/gvfs/...`), or the URI you
  passed when gvfs-fuse is not serving the session.
- Credentials in the URI are refused (`ErrInvalidURI`): they are arguments, so
  they never sit in a string that gets logged.
- A second password request means the first answer was wrong: the mount is
  aborted and the error wraps `ErrAuthFailed`.
- On any other GOOS every call returns `ErrUnsupported`; the package still
  cross-compiles.

Source and tests: <https://github.com/go-freedesktop/gvfs>.
