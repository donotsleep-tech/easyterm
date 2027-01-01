# EasyTerm TUI (`easyterm-tui`)

A terminal frontend and public protocol reference for a running EasyTerm daemon.
This repository contains the TUI (`term_tui`), its protocol client, terminal
display/mirror, local discovery, and DSH data model—everything needed to run
the TUI or build your own third-party EasyTerm frontend.

Shell/SSH/serial sessions, saved hosts, vault credentials, file transfers, and
license enforcement run inside the separately distributed, closed-source
EasyTerm daemon (`easyterm` / `easyterm.exe`).

Use a daemon from the matching EasyTerm release. Frontend and daemon must agree
on `term_proto::PROTO_VERSION` (currently `18`); a mismatched version is
rejected during the `Hello` handshake.

---

## How the TUI interacts with the EasyTerm daemon

EasyTerm uses a **thin-frontend / thick-daemon** client-server split. The TUI
never reads config files, never opens PTYs or SSH connections, and never holds
plaintext credentials or vault keys—it talks exclusively to the daemon over TCP
(local loopback or remote TLS 1.3).

```text
+------------------------------------------+          +------------------------------------------+
|  EasyTerm TUI / Third-Party Frontend     |          |  EasyTerm Daemon (easyterm / --daemon)   |
|                                          |          |                                          |
|  1. term_discovery                       |  OS shm  |  Publishes "EASYTERM1 <pid> <addr>\0"    |
|     Reads "easyterm-daemon-addr"         |<---------|  (127.0.0.1:<port>)                      |
|                                          |          |                                          |
|  2. term_client (TCP or TLS 1.3 + TOFU)  |          |  Accepts connections on loopback or LAN  |
|     Hello (PROTO_VERSION) -------------->|--------->|  Returns version, features, auth_id,     |
|     <-- Hello + auth_id + server_nonce --|<---------|  server_nonce (or "tls_required")        |
|                                          |          |                                          |
|     Local:  HMAC-SHA256 mutual auth      |<========>|  Verifies OS-user shm token              |
|             (et-a-<port>-<auth_id>)      |          |  (token never crosses TCP)               |
|     Remote: TLS 1.3 + Unlock(password)   |<========>|  Returns per-run socket token            |
|                                          |          |                                          |
|  3. term_proto (MessagePack RPC + Push)  |          |  Owns PTY / SSH / Serial / Vault / DSH   |
|     ClientRequest  (0x60) -------------->|--------->|  SessionList, SessionOpen, SessionWrite, |
|     ServerReply    (0x61) <--------------|<---------|  SessionResize, SessionScroll, ...       |
|     ServerEvent    (0x62) <--------------|<---------|  Frame diffs, Title, Bell, Exit, ZMODEM  |
|     ServerAsk      (0x66) <--------------|<---------|  SSH host-key / password / ZMODEM picker |
|     ClientAnswer   (0x67) -------------->|--------->|  User's answer (while Open is in flight) |
|                                          |          |                                          |
|  4. term_view / term_tui_mirror          |          |                                          |
|     Applies FramePayload diffs to grid   |          |                                          |
+------------------------------------------+          +------------------------------------------+
```

### 1. Starting the daemon

Start either the normal EasyTerm desktop app (which runs an embedded daemon
automatically) or a headless daemon:

```powershell
# Default GUI with embedded local daemon (auto-discovered by TUI)
easyterm.exe

# Headless local daemon on an OS-assigned loopback port (auto-discovered)
easyterm.exe --daemon

# Headless local daemon on a fixed loopback port
easyterm.exe --daemon 127.0.0.1:1133

# Headless local daemon requiring TLS + master-password login
easyterm.exe --daemon 127.0.0.1:1133 --tls

# Network daemon (automatically enforces TLS 1.3 + master-password login)
easyterm.exe --daemon 0.0.0.0:1133
```

### 2. Local daemon discovery (`term_discovery`)

When no `HOST:PORT` is passed on the command line, the frontend looks up the
running daemon via an OS-user-scoped shared-memory segment named
`easyterm-daemon-addr`:

- **Windows**: named file mapping (`OpenFileMappingW` in the current logon
  session); the OS automatically destroys the mapping when the daemon exits.
- **Unix**: POSIX shared memory (`shm_open` with mode `0600`); the frontend
  checks publisher liveness (`kill(pid, 0)`) to ignore stale segments after a
  crash.
- **Payload** (max 256 bytes, NUL-terminated): `EASYTERM1 <pid> <host:port>\0`.

Passing an explicit `HOST:PORT` bypasses local discovery. There is deliberately
no hard-coded fallback port.

### 3. Wire framing & four-quadrant message model (`term_proto`)

Every message on the TCP/TLS stream uses a 5-byte header followed by a
MessagePack payload encoded with named fields (`rmp_serde::to_vec_named`):

```text
[ u32 LE: len ][ u8: frame_type ][ msgpack payload (len - 1 bytes) ]
```

| Frame type | Byte | Direction | Payload struct | Purpose |
| --- | --- | --- | --- | --- |
| `ClientRequest` | `0x60` | Client -> Daemon | `ClientRequest { rpc_id, method }` | Typed RPC call (`ClientMethod`) |
| `ServerReply` | `0x61` | Daemon -> Client | `ServerReply { rpc_id, result }` | Matched `Ok(ServerOk)` or `Err(ServerErr)` |
| `ServerEvent` | `0x62` | Daemon -> Client | `ServerEvent { sid, event }` | Async push: viewport frames, title, bell, exit, ZMODEM, DSH |
| `ClientAck` | `0x63` | Client -> Daemon | `ClientAck` | Event acknowledgement (when needed) |
| `Ping` / `Pong` | `0x64` / `0x65` | Bidirectional | empty | Keepalive probe |
| `ServerAsk` | `0x66` | Daemon -> Client | `ServerAsk { ask_id, sid, kind }` | Interactive prompt (SSH host-key, kbdint/password, ZMODEM chooser) |
| `ClientAnswer` | `0x67` | Client -> Daemon | `ClientAnswer { ask_id, result }` | Client's answer to a pending `ServerAsk` |

### 4. Handshake & authentication (`term_client`, `term_discovery::connection_auth`)

The protocol supports two transport/authentication paths depending on how the
daemon is listening:

#### A. Local loopback (`127.0.0.1` without `--tls`)

1. Client opens a TCP connection (`TCP_NODELAY`) and sends
   `ClientMethod::Hello { proto_version: 18, client }`.
2. Daemon replies `ServerOk::Hello { proto_version, features, auth_id, server_nonce }`
   (or rejects with `proto_version_mismatch`).
3. Client reads the daemon's per-run 64-hex-character connection secret from
   an OS-user-private shared-memory mapping named `et-a-<port>-<auth_id>`
   (Windows: `Local\et-a-<port>-<auth_id>` with verified owner-only DACL;
   Unix: `/et-a-<port>-<auth_id>` verified to belong to `geteuid()` with
   `0600` permissions).
4. Client generates a fresh 32-byte hex `client_nonce` and sends
   `ClientMethod::ConnectionAuth { client_nonce, proof }` where:
   ```text
   proof = HMAC-SHA256(
       key  = token,
       data = "EasyTerm IPC auth v8\0client\0" || auth_id || server_nonce || client_nonce
   )
   ```
5. Daemon verifies the client proof and replies
   `ServerOk::ConnectionAuthed { proof }` computed with the `"server\0"` domain
   separator. The client verifies the server proof. The raw token never travels
   over TCP.
6. **Vault unlock (on demand)**: connection auth allows non-secret operations
   like `SessionList`, `VaultStatus`, local shell sessions, and direct SSH.
   Opening a saved SSH host (`OpenSpec::SshFromConfig`) requires unlocking the
   daemon's vault once per frontend run via `ClientMethod::Unlock { password }`,
   which returns an in-memory per-run socket token reused on subsequent session
   sockets via `ClientMethod::Auth { token }`.

#### B. Remote / `--tls` listener

1. Client connects over TCP and sends `Hello`; the daemon answers with error
   code `tls_required`.
2. Client upgrades the same TCP stream to **TLS 1.3** (SNI `easyterm-daemon`)
   with Trust-On-First-Use (TOFU) SHA-256 certificate pinning stored under the
   user's local data directory (`easyterm/known-daemons/<sha256(addr)>`). A
   changed certificate is rejected.
3. Client sends `Hello` again inside TLS; the daemon advertises
   `network_master_password` in `features`.
4. Client calls `Unlock { password }` to authenticate and caches the returned
   per-run socket token in memory for later sockets via `Auth { token }`.
   (The daemon must already have a master password configured on its host.)

### 5. Session lifecycle, viewport frames & host questions

- **Listing & opening sessions**: `SessionList` returns display-only
  `SessionEntryWire` metadata (`config_id`, label, host, port, folder, jump,
  auth method names—never credentials). Opening a saved host sends
  `SessionOpen(OpenSpec::SshFromConfig { config_id, cols, rows })` so the daemon
  resolves stored credentials internally. Direct opens use `OpenSpec::Shell` or
  `OpenSpec::Ssh`.
- **Answering `ServerAsk` concurrently**: an SSH `SessionOpen` can block
  server-side while waiting for host-key confirmation or keyboard-interactive
  input. Frontends **must** drain `asks()` and reply with `ClientAnswer` while
  `SessionOpen` is in flight (`term_client::ask::AskPump` handles this).
- **Frames & input**: the daemon runs the terminal emulator and streams
  `CoreEvent::Frame(FramePayload)` snapshots (`full: true`) and incremental row
  diffs (`full: false`) with cursor, mode bits, scrollback counts, and search
  highlights. Frontends apply frames via `term_view::TerminalView` and send back
  `SessionWrite`, `SessionResize`, `SessionScroll` / `SessionHistoryScroll`,
  `SessionSearch`, and `SessionClose`.
- **Synthetic mux channels**: non-terminal event streams use reserved `sid`
  values (`DSH_MUX_SID = u64::MAX - 1000`, `LUA_MUX_SID = u64::MAX - 1001`,
  `CONFIG_MUX_SID = u64::MAX - 1002`).
- **Persistent workspaces** (protocol `18`, feature `persistent_sessions`):
  frontends can also inspect and re-attach live daemon-hosted workspaces and
  sessions via `WorkspaceList`, `WorkspaceAttach`, `SessionAttach`, and
  `SessionDetach`.

### 6. Building a third-party client

| Crate | Role |
| --- | --- |
| `term_proto` | Wire frame codec (`0x60..=0x67`), `PROTO_VERSION`, and all typed RPC / event / ask structs |
| `term_discovery` | Local daemon address discovery (`easyterm-daemon-addr`) and mutual IPC HMAC auth |
| `term_client` | Async Tokio client: TCP/TLS+TOFU transport, handshake, multiplexed RPC `Writer`, event & ask streams |
| `term_view` | Headless viewport grid that applies `FramePayload` diffs and translates input/scroll intents |
| `term_tui_mirror` | High-level `MirrorSession` combining `term_client` + `AskPump` + `term_view` |
| `term_dsh_model` | Serializable DSH agent conversation/event model for rendering DSH tabs |
| `term_tui` | Complete ratatui frontend (`easyterm-tui`) built on the crates above |

Minimal Rust example using `term_discovery`, `term_client`, and `term_tui_mirror`:

```rust
use term_client::Client;
use term_proto::{OpenSpec, ShellOpenSpec};
use term_tui_mirror::{MirrorSession, MirrorSessionParams};

async fn demo() -> Result<(), Box<dyn std::error::Error>> {
    // 1. Discover the running local EasyTerm daemon
    let addr = term_discovery::discover_addr()
        .ok_or("No local EasyTerm daemon found; start EasyTerm or `easyterm --daemon`")?;

    // 2. Connect (Hello + mutual local HMAC auth) and list saved SSH hosts
    let client = Client::connect(&addr).await?;
    for host in client.session_list().await? {
        println!("{}  {}  {}", host.config_id, host.name, host.target());
    }

    // 3. Open a daemon-hosted shell session and read rendered frames
    let spec = OpenSpec::Shell(ShellOpenSpec {
        child_exit_policy: None,
        shell: None,
        args: Vec::new(),
        env: Vec::new(),
        cwd: None,
        cols: 80,
        rows: 24,
        display_encoding: None,
    });
    let mut session = MirrorSession::open(&addr, MirrorSessionParams::basic(spec, 80, 24)).await?;
    session.write_remote(b"echo hello from third-party client\r".to_vec()).await?;
    if let Some(ev) = session.next_event().await {
        session.apply_event(&ev);
        let _view = session.refresh(); // RenderableContent grid cells, cursor & modes
    }
    session.close().await?;
    Ok(())
}
```

For a complete end-to-end wire protocol walkthrough—including raw framing,
mutual `ConnectionAuth`, in-flight `ServerAsk`/`ClientAnswer`, frame diffs,
scrollback, resize, and clean EOF handling—see
[`term_tui/tests/public_protocol.rs`](term_tui/tests/public_protocol.rs).
Non-Rust clients can speak the same TCP/TLS + 5-byte framing + MessagePack
protocol directly.

---

## Build and run

Prebuilt binaries are published on the [GitHub Releases](https://github.com/donotsleep-tech/easyterm/releases)
page as `easyterm-tui` (`easyterm-tui.exe` on Windows). Building from source
produces `target/release/term_tui` (`term_tui.exe` on Windows):

```sh
cargo build --release -p term_tui
cargo test --workspace
cargo run -p term_tui
cargo run -p term_tui -- --help
cargo run -p term_tui -- --list
cargo run -p term_tui -- --ssh user@example.com:22
cargo run -p term_tui -- --shell
cargo run -p term_tui -- --dsh
```

The default screen lists the daemon's saved hosts. Daemon discovery is local
to the current OS user. To select a daemon explicitly, pass its address as
`easyterm-tui HOST:PORT` (or `term_tui HOST:PORT`). The daemon handles vault
unlock and SSH authentication prompts. DSH uses the daemon's endpoint and
requires its verified Pro-or-higher license.

Pass only the address for a remote daemon. The TUI prompts for the master
password in the terminal before opening a session or listing saved hosts:

```powershell
easyterm-tui server.example:1133 --list
```

Remote connections automatically use TLS. The TUI remembers the certificate
on first contact and checks it on later connections.

## Keys

| Screen | Keys | Action |
| --- | --- | --- |
| Session | `Ctrl-]` | Session manager; leave the session running |
| Ended session | `Enter`, `Esc` | Reconnect, or return to session selection |
| Session | `Shift-PgUp/PgDn`, `Shift-Up/Down`, `Shift-Home/End` | Scroll the local display history |
| Session | Other keys, including `q`, `Esc`, `Ctrl-C` | Forward to the session |
| Saved hosts | Arrows or `j/k`, `Enter`, `/`, `Esc` | Select, connect, filter, return |
| Manager | Arrows or `j/k`, `Enter` or `1-9` | Select and attach |
| Manager | `/`, `Esc` | Search title/address/state; clear the search |
| Manager | `Tab`, `Shift-Tab` | Next/previous session needing attention |
| Manager | `n`, `x`, `r`, `a`, `q` | New session, close, rename, DSH, quit |
| Manager or saved hosts | `?` | Scrollable help |
| Help | Arrows or `j/k`, `PgUp/PgDn`, `Home/End` | Scroll the help text |
| Help | `Esc`, `q`, `?` | Return |
| DSH | `Enter`, `Ctrl-S`, `Ctrl-C`, `Ctrl-X` | Send, steer, stop, remove first queued message |
| DSH | `Tab`, `/`, `y/n` | Choose a session, filter its list, answer approval |
| DSH | `Shift-PgUp/PgDn`, `Shift-Home` | Scroll; load older turns from the top |

Set `EASYTERM_TUI_DETACH_KEY` to `ctrl-^`, `alt-q`, `f12` or another supported
chord to replace `Ctrl-]`. `EASYTERM_TUI_CLOSE_KEY` is the older alias.

The daemon supplies the saved host's `close_on_quit` setting. When enabled,
an ended session closes automatically and the frontend returns to session
selection. When disabled, the final screen remains visible with `Enter` to
reconnect and `Esc` to return. Other sessions continue running. Direct SSH and
shell sessions use the default of keeping the final screen. This requires a
matching daemon with protocol 15 or later.

## ZMODEM transfers

Run `rz` in the remote session to select files for upload, or `sz PATH` to
select a download directory. The daemon handles the transfer and prompts the
TUI to choose paths on the **daemon's machine**. The session displays transfer
progress; `Ctrl-X` cancels an active transfer. Outside a transfer, that key
continues to reach the remote session.

| File chooser | Action |
| --- | --- |
| Arrows or `j/k`, `PgUp/PgDn`, `Home/End` | Navigate the list |
| `Enter` or Right on a directory | Open the directory |
| `Enter` on a file, or `Space` | Toggle that file's selection |
| `a` | Toggle all files in this directory; retain selections in other directories |
| Backspace or Left | Parent directory |
| `Ctrl-D`, or Enter on the Drives row | Choose a drive on the daemon's machine |
| Backspace at a drive root | Return to the drive list |
| `Ctrl-L` | Edit the daemon directory path (`~/` and absolute paths are supported) |
| `Ctrl-S` | Send selected files, or save downloads in the current directory |
| `Esc` | Cancel the chooser |
| `y/n` at an overwrite prompt | Confirm or reject replacing an existing file |

On Windows, the drive list includes the daemon's `C:\`, `D:\` and other mounted
drive letters. Selections persist across drives. An inaccessible drive reports
an error while keeping the drive list available. Other platforms show their
normal directory tree.

## Source boundary

The standalone workspace contains exactly `term_tui`, `term_client`,
`term_proto`, `term_discovery`, `term_view`, `term_tui_mirror` and
`term_dsh_model`. Its Cargo manifests have explicit versions and need no
private workspace members or inherited dependencies. Cargo generates a fresh
`Cargo.lock` for this public dependency graph.

The protocol and local connection handshake are public. Authorization remains
the daemon's responsibility; changing the frontend's display or capability
checks does not change the official daemon's permissions. The public DSH model
contains serializable data and event folding, without a direct host client,
host token, WebSocket transport or process launcher.

The private repository produces this standalone workspace with
`python tools/export_tui.py` (Python 3.11+). `--check` validates the allowlist
without creating files, and `--output PATH` selects a fresh destination. The
exporter copies reviewed Rust sources and public protocol tests, never the
parent lockfile, private integration tests, configs, keys or runtime state.

## License

These seven public crates and their public tests are licensed under the
[MIT License](LICENSE). Each crate includes its own license notice. Third-party
dependencies retain their respective licenses.

The separate GUI, daemon, management server and private backend crates are
outside this source package. Exporting prepares a local source bundle and does
not publish a repository.
