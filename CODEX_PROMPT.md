# Codex Build Brief — F5 BIG-IP SSH Fleet Automation Tool

You are building a Windows-first SSH fleet-automation tool for pushing commands to F5 BIG-IP devices via a SOCKS/HTTP proxy. The target operator is a network engineer working in a **highly sensitive production environment** where uptime and security are the top priorities. Every design decision must reflect that.

This brief is self-contained. You will receive no other context. Where a behavior depends on external tools (plink, F5 tmsh, Netmiko, Paramiko, PySide6), the relevant facts are stated below with citation URLs. **You must verify each cited claim against the source before relying on it. Do not infer, do not guess, do not fabricate.** When a detail is not documented, the brief says so; treat those as TODOs to be surfaced as runtime warnings or test-time XFAILs, not silently assumed.

---

## 1. Mission, scope, non-goals

**Mission.** Provide a trustworthy GUI + CLI tool that lets an engineer push a curated, validated set of commands to one or many F5 BIG-IP devices through a corporate proxy, with full audit trail and pre-flight safety checks.

**In scope (MVP).**
- SSH execution against F5 BIG-IP devices via SOCKS4 / SOCKS5 / HTTP CONNECT proxy.
- Two interchangeable transports: `plink.exe` (portable, no install) and Netmiko/Paramiko (pip-installable).
- Manual or file-based device and command input.
- Command validation engine (block/confirm/allow lists) tuned for F5.
- F5-specific safety: pager disable, error-output parsing, persistence reminders, optional UCS pre-backup, optional tmsh transactions, optional HA failover/sync awareness.
- Per-run audit log and human-readable end-of-session report.
- Named encrypted credential vault.
- Import of PuTTY saved-session proxy config from the Windows registry.
- Command history sidebar / file with re-run against new targets.

**Phase 2 (design for, do not implement).**
- Template commands with per-device variable resolution (`<SELF_IP>`, `<FLOAT_IP>`, etc.).
- Curated F5 command library.
- iControl REST transport as an alternative to SSH.

**Out of scope.**
- BIG-IQ, AS3, DO orchestration.
- General-purpose multi-vendor automation (Cisco, Juniper, etc.). Architecture must not preclude it, but no drivers ship.
- Continuous compliance / drift detection.

---

## 2. Hard constraints

1. **No assumptions.** If a fact is not in this brief or in cited documentation, you must either (a) verify it against the source and add the citation in code comments, or (b) raise it as an `# UNVERIFIED:` TODO and gate the dependent code behind a feature flag that defaults off.
2. **No fabricated F5 output.** Tests requiring F5 device output must use fixture files. Ship empty fixture stubs with `# TODO: capture from lab device` headers — do not invent.
3. **Operator-on-restricted-Windows is the baseline.** The plink transport path must work on a corporate laptop with no admin rights, no MSI installer, no compiler, no network access except via the configured proxy. The Netmiko transport may assume `pip install` is available.
4. **Never log secrets.** Passwords, key passphrases, `-pw` arguments, `ProxyPassword` values, and SSH private keys must be redacted from every log, report, exception, and console output. Implement a single `redact()` choke point and route all logging through it.
5. **Fail closed, not open.** When validation, host-key check, proxy config, or credential lookup is ambiguous, abort and require explicit operator override. Do not "try anyway."
6. **Idempotent and reversible where possible.** Pre-change UCS backup, tmsh transactions, and dry-run mode exist for this reason. Default to the safest combination.
7. **No telemetry, no outbound calls** other than the SSH-via-proxy traffic the operator initiated.

---

## 3. Tech stack (decided — do not substitute)

- **Language:** Python 3.11 or 3.12 (PySide6 requires `>=3.10,<3.15`; 3.11/3.12 are the safest choices for current PyInstaller hooks). Cite: https://pypi.org/project/PySide6/
- **GUI:** PySide6 (LGPLv3). Pattern: `QThread` + worker `QObject` moved via `moveToThread`, signals/slots for cross-thread updates. Cite: https://doc.qt.io/qtforpython-6/PySide6/QtCore/QThread.html
- **SSH transport (primary, portable path):** bundled `plink.exe` from PuTTY 0.84+ invoked as a subprocess. Cite: https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
- **SSH transport (alternative, pip path):** `netmiko >= 4.x` with `device_type="f5_tmsh"`, plus `PySocks` for SOCKS proxy injection via Paramiko's `sock=` parameter. Cite: https://github.com/ktbyers/netmiko/blob/develop/netmiko/f5/f5_tmsh_ssh.py and https://github.com/ktbyers/netmiko/blob/develop/netmiko/base_connection.py
- **Credential storage:** `keyring` (OS-native, default on Windows = Credential Manager) + a `cryptography.fernet` file-vault fallback derived from an Argon2id-hashed master password via `argon2-cffi`.
- **Config / data validation:** `pydantic` v2 for all schemas.
- **CLI:** `typer` (built on Click).
- **Packaging:** `pyinstaller --noconfirm --windowed --onedir` (NOT `--onefile`; one-file breaks LGPL DLL-replacement compliance per https://github.com/orgs/pyinstaller/discussions/5499 and is slower to launch).
- **Tests:** `pytest`, `pytest-qt` for GUI, container-based SSH server + SOCKS proxy for integration tests.

---

## 4. Repository layout (modular — enforced)

```
f5fleet/
  pyproject.toml
  README.md
  POLICY.example.yaml              # ships with conservative defaults
  src/f5fleet/
    __init__.py
    core/
      __init__.py
      models.py                    # pydantic: Device, Command, Credential, ProxyConfig, RunRequest, RunResult, ...
      redact.py                    # the only allowed source of log strings
      exceptions.py
    transport/
      __init__.py
      base.py                      # abstract Transport, ExecutionResult, capabilities flags
      plink.py                     # PlinkTransport
      netmiko_f5.py                # NetmikoF5Transport (optional import; raises if netmiko missing)
      hostkeys.py                  # pin-on-first-use store (JSON file, atomic write)
    proxy/
      __init__.py
      putty_import.py              # read HKCU\Software\SimonTatham\PuTTY\Sessions\*
      socks.py                     # PySocks-based socket factory for netmiko transport
    credentials/
      __init__.py
      vault.py                     # named credentials abstraction
      keyring_backend.py
      file_backend.py              # Fernet + Argon2id
    inventory/
      __init__.py
      parser.py                    # devices.txt and CLI-arg parsing
    commands/
      __init__.py
      source.py                    # manual, file, history
      history.py                   # JSONL persistence + replay
    validation/
      __init__.py
      policy.py                    # YAML policy loader
      rules.py                     # block, confirm, syntax-sanity, F5-specific
    execution/
      __init__.py
      engine.py                    # orchestrator: ordering, concurrency, HA awareness
      session.py                   # per-device session lifecycle
      f5_safety.py                 # pager disable, UCS backup, transactions, save reminder
    reporting/
      __init__.py
      audit.py                     # append-only JSONL audit
      session_report.py            # HTML + TXT end-of-session report
      logging_setup.py
    cli/
      __init__.py
      app.py                       # typer entrypoint
    gui/
      __init__.py
      main_window.py
      panes/
        inventory_pane.py
        commands_pane.py
        history_pane.py
        live_log_pane.py
        vault_pane.py
        proxy_pane.py
      workers/
        run_worker.py
        validate_worker.py
      dialogs/
        confirm_validation.py
        host_key_change.py
  tests/
    unit/
    integration/                   # uses linuxserver/openssh-server + microsocks via docker
    fixtures/
      f5_outputs/                  # TODO: real lab captures, not fabricated
```

**Modularity rule:** `cli/` and `gui/` are *thin* — they wire user input into `core` / `execution` / `validation` calls and render results. Any logic that would need to be duplicated between CLI and GUI belongs in `core` or below. The full feature set must be reachable from both surfaces.

---

## 5. Transport layer

### 5.1 Abstract interface (`transport/base.py`)

```python
class Transport(Protocol):
    name: str
    capabilities: TransportCapabilities  # supports_socks, supports_hostkey_pin, supports_session_log, ...

    def connect(self, device: Device, creds: ResolvedCredential, proxy: Optional[ProxyConfig]) -> Session: ...

class Session(Protocol):
    def send(self, command: str, *, timeout_s: float) -> ExecutionResult: ...
    def close(self) -> None: ...
```

`ExecutionResult` carries `stdout`, `stderr` (may be empty if transport mixes them), `exit_code` (may be `None` if unreliable), `duration_ms`, and a `detected_errors: list[F5ErrorMatch]` populated by the F5 error parser (§9.3) regardless of transport.

### 5.2 PlinkTransport (`transport/plink.py`)

**Verified plink facts (PuTTY manual + 0.84 release):**
- `-batch` disables all interactive prompts and **aborts the connection if the host key is unknown** — there is no flag to auto-accept-and-persist a new key. Cite: PuTTY manual §3.11.3.1 (`-batch`).
- `-hostkey <fingerprint-or-blob>` accepts SHA-256 fingerprints, MD5 colon-hex, or an OpenSSH key blob; may be repeated; **bypasses the registry host-key cache entirely**. Cite: PuTTY manual §3.11.3.22.
- `-pw <password>` is insecure (visible in process list per the manual itself); **use `-pwfile <file>` instead** — first line of file is read as the password. Cite: PuTTY manual §3.11.3.8.
- `-i <keyfile>` requires `.ppk` format; convert OpenSSH keys via `puttygen id_ed25519 -O private -o id_ed25519.ppk`. Cite: PuTTY manual §3.11.3.18.
- `-m <file>` sends the file contents as the remote command(s). **Line-ending, max-size, and mid-script error semantics are NOT documented** — verify per server and gate any reliance on multi-line `-m` behind tests. Cite: PuTTY manual §3.11.3.6.
- Proxy support via CLI: **no `-proxytype` / `-proxyhost` flags exist.** Two paths only:
  1. `-proxycmd "<shell-command>"` (backslashes doubled) — wraps a local command as the transport socket. Cite: PuTTY manual §3.11.3.27.
  2. `-load <session-name>` — loads a saved session from `HKCU\Software\SimonTatham\PuTTY\Sessions\<name>` whose Proxy panel is pre-configured. The proxy-related registry value names (`ProxyMethod`, `ProxyHost`, `ProxyPort`, `ProxyUsername`, `ProxyPassword`, `ProxyExcludeList`, `ProxyLocalhost`, `ProxyDNS`, `ProxyTelnetCommand`) are **NOT formally documented**; they are observable in exported `.reg` dumps and stable across PuTTY versions in practice, but treat as best-effort. Cite: PuTTY FAQ "Where does PuTTY store its data?".
- Logging flags: `-sessionlog` (terminal stream), `-sshlog` (decoded SSH packets), `-sshrawlog` (packets + raw bytes); add `-logappend` to avoid clobbering.
- Exit code: plink propagates the remote command's exit status as its own process exit code.

**Required PlinkTransport behavior:**
- Locate `plink.exe` via (1) explicit config path, (2) `PATH`, (3) bundled copy next to the app `.exe`. If none found, fail with a clear remediation message.
- Always pass `-batch`. Never run a transport that could pop an interactive prompt.
- Always pass `-hostkey <pinned>` when a fingerprint is known (see §6). When pinning a new host on first contact, do it via the controlled host-key store, NOT by relying on plink's registry cache (since `-batch` will abort and `-hostkey` skips the cache anyway).
- Send commands via a temporary file passed with `-m`, written to a per-run subdirectory of `%LOCALAPPDATA%\f5fleet\tmp\<run-id>\` with restrictive ACLs (owner-only). Delete on session close, including on exception paths.
- Password supplied via `-pwfile <tmpfile>`, never via `-pw`. Tmpfile lifetime ≤ the plink invocation; shred-then-delete.
- Proxy: prefer the user-selected approach — `-load <session>` if the operator picked an imported PuTTY session, else `-proxycmd` with a documented helper (e.g. `connect.exe` or a tiny bundled Go/Rust SOCKS-to-stdio shim if `connect.exe` is unavailable). If no usable SOCKS-via-stdio helper can be shipped, document this limitation in the README and steer the user to the Netmiko transport for SOCKS without a saved session.
- Capture stdout/stderr via subprocess pipes; also enable `-sessionlog` to a per-session file under the run directory for audit.

### 5.3 NetmikoF5Transport (`transport/netmiko_f5.py`)

**Verified Netmiko facts (current source):**
- `device_type="f5_tmsh"` resolves to `F5TmshSSH` which automatically:
  1. Waits for the `#` prompt.
  2. Enters tmsh via `tmsh`.
  3. Sets terminal width: `run /util bash -c "stty cols 255"`.
  4. **Disables the pager: `modify cli preference pager disabled display-threshold 0`**.
  Cite: https://github.com/ktbyers/netmiko/blob/develop/netmiko/f5/f5_tmsh_ssh.py
- Netmiko does **not** parse tmsh errors — you must do this yourself in `f5_safety.py`. Use `send_config_set(..., error_pattern=r"Syntax Error|01070[0-9a-f]{3}:|0142[0-9a-f]{4}:|unexpected argument")` to abort per-command. Cite: `BaseConnection.send_config_set` in `netmiko/base_connection.py`.
- Host-key kwargs: `ssh_strict` (False → AutoAddPolicy, True → RejectPolicy), `system_host_keys`, `alt_host_keys` + `alt_key_file`. For pin-on-first-use, manage host keys in our own store (§6) and pass `ssh_strict=True, alt_host_keys=True, alt_key_file=<our-store>`.
- Proxy: Paramiko has **no native SOCKS support**. Use PySocks: build a `socks.socksocket()`, configure proxy + auth, connect to `(host, port)`, then pass the socket as `sock=` to `ConnectHandler`. Cite: `BaseConnection._connect_params_dict` showing the `sock` kwarg.

**Required NetmikoF5Transport behavior:**
- `import netmiko` at module top with a `try/except ImportError` that records availability; expose `is_available() -> bool` and raise a clear `TransportUnavailable` if instantiated when missing.
- Use `device_type="f5_tmsh"` by default; allow `f5_linux` for bash-only sessions when the operator explicitly asks.
- Always pass `keepalive=15` and `session_log=<per-session-file>` for audit parity with plink.
- For proxy: factor `proxy/socks.py::build_proxied_socket(proxy_cfg, target_host, target_port) -> socket.socket` and inject as `sock=`.
- Pass `read_timeout_override` from RunRequest; default 30s per command, but allow per-command override for known-slow operations (`save sys ucs`, `load sys config`).

### 5.4 Transport selection

CLI: `--transport plink|netmiko` (default `plink`).
GUI: dropdown in Settings → Transport.
Auto-detect: if `--transport auto`, prefer `netmiko` when import succeeds, else `plink`.

---

## 6. Host key handling

**Default policy: pin-on-first-use, persist, warn loudly on change.**

Implementation:
- Store: `%APPDATA%\f5fleet\hostkeys.json` (or `~/.config/f5fleet/hostkeys.json` on non-Windows for dev). Schema:
  ```json
  {"version": 1, "entries": [{"host": "10.0.0.1", "port": 22, "alg": "ssh-ed25519", "sha256": "SHA256:...", "first_seen": "2026-...", "last_seen": "2026-..."}]}
  ```
- Atomic write: tmp file + `os.replace`.
- **First connect:** if no entry exists, abort by default; require explicit `--accept-new-hostkey` (CLI) or "Accept" button (GUI dialog) per device. The dialog must show the fingerprint and a copy-to-clipboard button. Acceptance is logged with operator, timestamp, fingerprint.
- **Subsequent connect:** if the fingerprint matches, proceed silently. If it does not match, **abort with a high-severity audit event** and require `--accept-changed-hostkey` (CLI) or an extra-confirmation dialog (GUI) listing both old and new fingerprints.
- For plink: pass the pinned fingerprint to `-hostkey`. For netmiko: write the key to a Paramiko-formatted `known_hosts` mirror file and pass via `alt_host_keys=True, alt_key_file=...`.

**Never** ship with auto-accept-any-host-key as default. An `--insecure-accept-any` flag may exist for lab testing only; it must print a red warning every invocation and is logged as such.

---

## 7. Proxy configuration

### 7.1 ProxyConfig model

```python
class ProxyConfig(BaseModel):
    type: Literal["socks4", "socks5", "http", "putty-session", "none"]
    host: Optional[str]
    port: Optional[int]
    username: Optional[str]
    secret_ref: Optional[str]      # vault credential name, never the secret
    exclude: list[str] = []
    putty_session_name: Optional[str]    # when type == "putty-session"
```

### 7.2 PuTTY saved-session import (`proxy/putty_import.py`)

Read `HKCU\Software\SimonTatham\PuTTY\Sessions\*` via `winreg` (Windows-only; on non-Windows return `[]`). For each session subkey, extract — when present — `HostName`, `PortNumber`, `Protocol`, `ProxyMethod`, `ProxyHost`, `ProxyPort`, `ProxyUsername`, `ProxyPassword`, `ProxyExcludeList`, `ProxyLocalhost`, `ProxyDNS`, `ProxyTelnetCommand`.

Translation table (verify empirically — these values are observed but **not formally documented**, per PuTTY FAQ):
| `ProxyMethod` | Meaning |
|---|---|
| 0 | None |
| 1 | SOCKS4 |
| 2 | SOCKS5 |
| 3 | HTTP CONNECT |
| 4 | Telnet (ignore — not supported) |
| 5 | Local (uses `ProxyTelnetCommand`) |
| 6 | SSH-to-host (ignore — not supported in MVP) |

Behavior:
- Read-only. Never write back to PuTTY's registry tree.
- When the operator selects "Import from PuTTY session" in the GUI or `--from-putty-session "<name>"` on the CLI:
  - For the plink transport, pass `-load "<name>"` and let plink consume the session natively.
  - For the netmiko transport, translate the proxy fields into a `ProxyConfig` (resolving `ProxyMethod` per table above) and route via PySocks; the imported `ProxyPassword` is moved into the credential vault under a generated name like `putty-import-<session>-proxy` and the original value is discarded from memory.
- Surface a warning if the PuTTY session uses an unsupported `ProxyMethod` (4 or 6) or `Local` mode whose command we cannot execute safely.

### 7.3 SOCKS socket factory (`proxy/socks.py`)

PySocks-based. Supports SOCKS4, SOCKS5 (with username/password per RFC 1929), HTTP CONNECT. Resolve DNS through the proxy when `ProxyDNS` was set (PySocks `rdns=True`). Wrap connect errors in a `ProxyError` with a clear message — no stack trace dump to the user.

---

## 8. Credential vault

### 8.1 Model

```python
class Credential(BaseModel):
    name: str                       # opaque label, e.g. "prod-f5-admin"
    kind: Literal["password", "ssh-key", "key-passphrase"]
    username: Optional[str]
    notes: Optional[str]
    created: datetime
    last_used: Optional[datetime]
    # secret is NEVER on the model; fetched separately via vault.get_secret(name)
```

### 8.2 Backends

- **`KeyringBackend` (default on Windows):** secrets in Windows Credential Manager via the `keyring` library; service name `f5fleet`, account = credential `name`. Metadata (everything except the secret) stored in `%APPDATA%\f5fleet\vault-meta.json`.
- **`FileBackend` (portable):** single encrypted blob `%APPDATA%\f5fleet\vault.enc` containing both metadata and secrets. Encryption: `cryptography.fernet.Fernet`, key derived from a master password via `argon2-cffi` (Argon2id, parameters: time=3, memory=64 MiB, parallelism=4 — verify against current OWASP recommendation at build time and adjust). Master password prompted on first vault access per session; cached in-memory only, zeroed on exit.
- Backend chosen at install/config time; user can migrate between them via `f5fleet vault migrate --to file|keyring`.

### 8.3 Operations

- `vault.list() -> list[Credential]` (metadata only)
- `vault.create(name, kind, username, secret, notes)` — secret arrives as `pydantic.SecretStr`; never logged
- `vault.get_secret(name) -> SecretStr` — only called by transport at connect time
- `vault.delete(name)`
- `vault.rename(old, new)`
- `vault.test(name, device) -> bool` — opens a connection, runs `show sys version`, closes; result logged, secret never logged

### 8.4 Device → credential binding

Each `Device` carries `credential: str` (a vault name). A `RunRequest` may also specify a default credential applied to any device without an explicit binding. **The CLI must never accept a raw password argument** — only `--credential <name>`. The GUI may collect a new secret only via a masked input that goes straight into `vault.create()`.

### 8.5 Audit

Every secret access is logged as `{event: "vault.get_secret", name, requester: "transport.plink", device, timestamp}`. The secret value is never logged. A vault export produces an encrypted blob only and requires explicit confirmation; plaintext export is not implemented.

---

## 9. Validation / safety engine (this is the heart of the tool)

### 9.1 Policy file (`POLICY.example.yaml`)

```yaml
version: 1
defaults:
  require_explicit_confirmation_for_confirm_rules: true
  abort_on_unknown_command: false      # if true, anything not in allow_patterns is blocked
  enforce_persistence_check: warn       # one of: off | warn | auto-save | block
  pre_change_ucs_backup: prompt          # off | prompt | always
  use_tmsh_transactions_when_possible: prompt
  ha_awareness:
    enabled: true
    refuse_push_to_standby: true
    auto_config_sync_after: false
  max_parallel_devices: 5
  per_device_command_timeout_s: 30
  long_running_commands:
    "save sys ucs": 300
    "load sys config": 600

block_patterns:                          # hard fail at validation
  - "^\\s*reboot\\b"
  - "^\\s*halt\\b"
  - "^\\s*shutdown\\b"
  - "^\\s*tmsh\\s+load\\s+sys\\s+config\\s+default\\b"
  - "^\\s*load\\s+sys\\s+config\\s+default\\b"
  - "^\\s*delete\\s+sys\\s+management-ip\\b"
  - "^\\s*tmsh\\s+install\\s+sys\\s+software\\b"
  - "^\\s*run\\s+sys\\s+software\\b"
  - "^\\s*rm\\s+-rf\\b"
  - "^\\s*dd\\s+if=.*of=/dev/"
  - "^\\s*mkfs\\b"
  - "^\\s*iptables\\s+-F\\b"

confirm_patterns:                        # require explicit operator ack
  - "^\\s*modify\\s+net\\s+self\\b"
  - "^\\s*modify\\s+net\\s+vlan\\b"
  - "^\\s*modify\\s+net\\s+route\\b"
  - "^\\s*modify\\s+sys\\s+ntp\\b"
  - "^\\s*modify\\s+sys\\s+dns\\b"
  - "^\\s*modify\\s+cm\\s+device-group\\b"
  - "^\\s*modify\\s+sys\\s+global-settings\\s+mgmt-dhcp\\b"
  - "^\\s*restart\\s+sys\\s+service\\b"
  - "^\\s*modify\\s+sys\\s+db\\b"
  - "^\\s*delete\\s+(ltm|net|sys|gtm|cm)\\b"
  - "^\\s*run\\s+cm\\s+config-sync\\b.*\\bforce-full-load-push\\b"
  - "^\\s*load\\s+sys\\s+ucs\\b"

syntax_sanity:
  reject_empty: true
  reject_unbalanced_quotes: true
  reject_heredoc_in_tmsh_context: true
  reject_command_substitution_in_tmsh_context: true   # $(...) and backticks
  warn_on_multipartition_without_cd: true

error_patterns:                          # output regex => severity
  - { pattern: "^[0-9A-Fa-f]{8}:[0-5]:", severity: "error" }
  - { pattern: "^Syntax Error:", severity: "error" }
  - { pattern: "^Error:", severity: "error" }
  - { pattern: "unexpected argument", severity: "error" }
  - { pattern: "not found", severity: "warning" }
```

**Citations for the block/confirm list rationale:**
- `load sys config default` — K13127, K6887: factory-reset of running config.
- `modify net self`/`vlan`/`route` — data-plane reachability hazard, BIG-IP TMOS Operations Guide K23913901.
- `modify sys global-settings mgmt-dhcp` — K48087397: documented as wiping DHCP-configured mgmt routes.
- `run cm config-sync ... force-full-load-push` — K63470472 documents overwriting newer peer config.
- `restart sys service` — daemon restart = traffic interruption.

The policy file is the security team's contract — the engine does nothing not described by the policy. Operators may not edit the policy from the GUI without an explicit "Edit policy" admin gate that records who changed what.

### 9.2 Validation flow

```
RunRequest
  → for each command:
      syntax_sanity()
      check block_patterns       → if match: REJECT (cannot be overridden in this run)
      check confirm_patterns     → if match: require ack (collected once, applies to all matched commands)
      check F5-context heuristics (multi-partition, tmsh vs bash switches)
  → produce ValidationReport (printable to console / GUI)
  → operator must explicitly approve the report before execution
```

`--dry-run` runs validation and prints the per-device command stream that *would* be sent, including the order, the credential name to be used, the transport, and the proxy. It never opens a connection.

### 9.3 F5 error parser (`execution/f5_safety.py`)

After every command, scan the captured output against `error_patterns` from the policy. Populate `ExecutionResult.detected_errors`. **F5 tmsh exit codes are unreliable** (cite: DevCentral thread https://community.f5.com/discussions/technicalforum/tmsh-error-handling--exit-codes/66479 — F5 publishes no exit-code contract); the parser is the source of truth for success/failure, not the exit code. The result aggregator must treat any error-severity match as failure regardless of exit code.

---

## 10. F5-specific execution safety (all MVP — operator can disable per-policy)

### 10.1 Pager disable on every session

First command sent on every plink session: `modify cli preference pager disabled display-threshold 0`. (Netmiko's `f5_tmsh` driver already does this; do not double-send.) Cite: https://clouddocs.f5.com/cli/tmsh-reference/latest/modules/cli/cli_preference.html

### 10.2 Pre-change UCS backup (toggle: `pre_change_ucs_backup`)

If enabled and the validated command stream contains any `modify`/`create`/`delete`, prepend:
```
save /sys ucs /var/local/ucs/pre-f5fleet-<run-id>-<UTC-timestamp>.ucs no-private-keys
```
The `no-private-keys` option is included by default per K4423 for safer handling; allow policy override to omit it when full restore fidelity is required. Cite: https://clouddocs.f5.com/cli/tmsh-reference/v16/modules/sys/sys_ucs.html

### 10.3 Optional tmsh transactions (toggle: `use_tmsh_transactions_when_possible`)

When enabled and **all** commands in the batch are transaction-eligible (configuration `create`/`modify`/`delete` — NOT `run`, `save`, `load`, `show`, `reboot`, `install`), wrap with:
```
create cli transaction
<commands…>
submit cli transaction
```
On any error-severity match during the inner commands, send `delete cli transaction` and abort the session for that device. Per F5 docs: "If any command fails, the system does not apply any of the commands to the running configuration." Cite: https://clouddocs.f5.com/cli/tmsh-reference/v16/modules/cli/cli_transaction.html

A `submit cli transaction validate-only` form is available for true dry-run-on-device; expose this as `--device-validate` (sends to the box but does not commit).

### 10.4 Persistence reminder (toggle: `enforce_persistence_check`)

If the batch contained any `create`/`modify`/`delete` and the operator did not include `save sys config`, the engine will (depending on policy):
- `off`: silent.
- `warn`: prepend a yellow warning to the report and prompt at session end.
- `auto-save`: append `save sys config` automatically; logged as auto-injected.
- `block`: refuse to start the run unless `save sys config` is present.

Note: pre-21.0 BIG-IP requires explicit save for durability; 21.0+ introduces auto-persistence. Default policy assumes pre-21.0 (the safer assumption). Cite: https://techdocs.f5.com/en-us/bigip-21-0-0/big-ip-release-notes/big-ip-new-features.html

### 10.5 HA awareness (toggle: `ha_awareness`)

Before executing the user's commands on each device:
1. `show /cm failover-status` — parse Active/Standby/Forced Offline.
2. `show /cm sync-status` — parse In Sync / Awaiting Initial Sync / Changes Pending / Disconnected.

Policy actions:
- If device is Standby and `refuse_push_to_standby: true`, skip with a clear report entry. Operator can override per-device with explicit `--force-standby`.
- If sync-status is anything other than "In Sync", surface a warning in the validation report; require ack to proceed.
- If `auto_config_sync_after: true` and the batch made any config changes, after success run `run /cm config-sync to-group <device-group>`. The device group name must be configured per device or queried via `list /cm device-group` — query path is preferred. **Never** include `force-full-load-push` automatically (K63470472).

Cite: K08452454 (failover-status), https://clouddocs.f5.com/cli/tmsh-reference/latest/modules/cm/cm_sync-status.html, K14856 (config-sync best practice), K63470472 (force-full-load-push danger).

### 10.6 Banner / MOTD handling

F5 emits configured pre/post-login banners that interleave with the first prompt. The plink transport must strip banner text by anchoring on the tmos prompt regex (`r"\(tmos[^\)]*\)#\s*$"`). Netmiko's driver handles this implicitly. Use a per-command echo-marker pattern in plink (`echo F5FLEET-MARK-<uuid>; <cmd>; echo F5FLEET-END-<uuid>`) ONLY if the command is bash-context; do not inject markers inside tmsh context — instead rely on prompt-anchoring + the `tmsh -c "<cmd>"` one-shot form when feasible. Cite: K6068, K71515276.

### 10.7 Partition awareness

If commands reference multiple partitions (path begins with `/PartitionName/...`) without explicit `cd /Partition`, raise a warning per `syntax_sanity.warn_on_multipartition_without_cd`. Cite: https://clouddocs.f5.com/cli/tmsh-reference/v16/_downloads/13b00f5d3041bf8c55b30af98042c034/tmsh_16.0.0.pdf

---

## 11. Execution engine

- Sequential per HA pair (devices that share a device group), parallel across pairs.
- Global concurrency cap: `max_parallel_devices` from policy.
- Per-device timeout: `per_device_command_timeout_s` from policy, overridable per command via the `long_running_commands` map.
- Each device session is isolated: a hang on one device must not block others (asyncio or thread-pool with hard process kill on plink subprocess timeout).
- Run state machine per device: `pending → preflight (HA, banner consume, pager disable) → ucs_backup (if enabled) → transaction_begin (if enabled) → command_loop → transaction_submit_or_discard → save_config (if injected) → post_check (sync if enabled) → done`.
- On `Ctrl+C` (CLI) or "Stop" (GUI): mark all in-flight devices as cancelled, send `delete cli transaction` to any device in transaction state, close sessions cleanly, write the audit record with `status: "cancelled"`.

---

## 12. Logging, audit, reporting

### 12.1 Run audit log (`reporting/audit.py`)

Append-only JSONL at `%APPDATA%\f5fleet\audit\<YYYY-MM>.jsonl`. One line per significant event:
```json
{"ts": "2026-05-27T14:33:12Z", "run_id": "...", "operator": "<OS-user>",
 "event": "command.sent", "device": "10.0.0.1", "transport": "plink",
 "credential_name": "prod-f5-admin", "command": "modify cli preference pager disabled display-threshold 0",
 "stdout_sha256": "...", "exit_code": 0, "detected_errors": [], "duration_ms": 184}
```
Stdout/stderr full text is stored alongside under `audit/runs/<run-id>/<device>.log` (referenced by hash from the JSONL). All values pass through `redact()`.

### 12.2 Session report (`reporting/session_report.py`)

At end of run, generate both:
- `report-<run-id>.txt` — terminal-friendly summary.
- `report-<run-id>.html` — per-device collapsible transcript with success/warning/error coloring; standalone (no external assets).

Report contents:
- Run metadata: operator, timestamp, transport, proxy, policy file hash.
- Per-device row: hostname, HA role, commands attempted/succeeded/failed, duration, validation warnings acknowledged.
- Per-device transcript with redacted output.
- Validation report (what was blocked / what required confirmation / what was approved).
- Aggregate counts and a top-level PASS / PARTIAL / FAIL banner.

### 12.3 Redaction

`redact(s: str) -> str` strips:
- Any value previously yielded by `vault.get_secret()` (track them in a per-process set).
- The contents of any `-pwfile` temp file (track filenames, replace contents in output).
- `ProxyPassword` values pulled during PuTTY import.
- Common F5 secret tokens in output (`auth-password`, `passphrase`, `encrypted` blocks).
All logging adapters wrap their formatter with `redact()`. Tests must include a "secret leak detector" that runs the full integration test suite and greps every produced log/report for known plaintext secrets — fail the build on any hit.

---

## 13. CLI specification (`cli/app.py`, Typer)

```
f5fleet run
  --devices PATH | --device IP [--device IP ...]
  --commands PATH | --command STR [--command STR ...]
  --transport plink|netmiko|auto         (default: plink)
  --credential NAME                       (default credential for any device without explicit binding)
  --proxy socks5://HOST:PORT | --from-putty-session NAME | --proxy none
  --policy PATH                           (default: bundled POLICY.yaml in %APPDATA%)
  --dry-run                               (validation + print plan, no connections)
  --device-validate                       (uses submit cli transaction validate-only on device)
  --max-parallel N
  --accept-new-hostkey                    (pin unknown hosts during this run)
  --accept-changed-hostkey                (override changed-key abort; logged loudly)
  --save-config off|warn|auto|block
  --ucs-backup off|always
  --transactions off|auto
  --ha-check off|warn|enforce
  --json                                  (machine-readable progress + result on stdout)
  --report-dir PATH

f5fleet validate ...                       (validation only; same args minus execution toggles)
f5fleet history list
f5fleet history show <run-id>
f5fleet history replay <run-id> --devices PATH ...
f5fleet vault list
f5fleet vault create --name NAME --kind password|ssh-key|key-passphrase --username USER
f5fleet vault delete --name NAME
f5fleet vault rename --from OLD --to NEW
f5fleet vault test --name NAME --device IP
f5fleet putty list-sessions
f5fleet putty import-proxy --session NAME --as-credential NAME
f5fleet hostkeys list
f5fleet hostkeys remove --host HOST
```

Exit codes: `0` all success; `2` partial success; `3` validation rejected; `4` aborted by operator; `5` configuration/setup error; `6` transport unavailable. Documented in `--help`.

---

## 14. GUI specification (PySide6)

Single main window, dockable panes. All long-running work happens on QThread workers; the UI thread never touches plink/Paramiko directly.

**Layout (default).**
- Left dock — **Inventory** pane: tree of saved device sets + ad-hoc list, add/remove, import from file, per-device credential picker, HA group label.
- Center top — **Commands** pane: multi-line editor with live validation underlining (block = red, confirm = yellow, warn = blue), load-from-file button, "Send to validation" button.
- Center bottom — **Live execution log**: tabbed per device, color-coded lines, auto-scroll toggle, copy-to-clipboard (redacted only).
- Right dock — **History/Library** pane: list of past command batches with timestamp, success rate, "Replay against current inventory" action, label/favorite toggle.
- Bottom status bar — transport, proxy, credential default, policy file path + hash, host-key store stats.
- Settings (modal): transport picker, proxy picker (with "Import from PuTTY..."), credential vault manager, host-key store viewer, policy file picker and admin-edit gate.

**Confirmation modal** (after validation, before any connection): shows the full plan — devices × commands matrix, what was blocked, what requires confirmation (with checkboxes per confirm category), what F5 safety steps will be auto-injected. Two buttons: "Abort" and "Run". No "Run anyway" shortcut from the editor.

**Host-key change modal:** full-width red banner, old vs new fingerprint side by side, accept requires typing the device IP.

---

## 15. File formats

### 15.1 `devices.txt`
```
# lines starting with # are comments
# format: <host>[:port] [credential=<name>] [hagroup=<name>]
10.0.0.1
10.0.0.2:22 credential=prod-f5-admin hagroup=prod-pair-a
ltm-dr-01.example.internal credential=dr-admin
```
Parser tolerates trailing whitespace and blank lines. Rejects malformed lines with a precise error.

### 15.2 `commands.txt`
```
# one tmsh (or bash) command per line; comments allowed
# lines beginning with #! select context: #!tmsh (default) or #!bash
modify cli preference pager disabled display-threshold 0
show /cm failover-status
list ltm pool /Common/my-pool
```
Multi-line commands are not supported in MVP. (Phase 2 may add `\` line-continuation.)

### 15.3 `POLICY.yaml`
See §9.1. Versioned via `version: 1`; loader must reject unknown major versions.

### 15.4 `history.jsonl`
One JSON object per past run: `{run_id, ts, operator, commands[], devices_count, success_count, failure_count, labels[], notes}`. Stored at `%APPDATA%\f5fleet\history.jsonl`.

### 15.5 Host-key store, audit log, vault metadata — see §6, §12, §8.

---

## 16. Testing requirements

- **Unit tests:**
  - Validator: every block_pattern matches what it claims and nothing else; every confirm_pattern matches; syntax sanity catches each bad case.
  - Redactor: known secrets in known strings are scrubbed; passes a fuzz pass with random secret-shaped strings.
  - PuTTY import parser: fixtures of exported `.reg` files exercise every ProxyMethod value including unsupported ones.
  - Host-key store: pin, match, mismatch, atomic-write under simulated crash.
  - F5 error parser: parameterized over fixture outputs (must be real, see below).
  - Vault: round-trip create/get/delete for both backends; metadata-only listing reveals no secrets.
- **Integration tests** (`tests/integration/`, gated behind `--integration` pytest marker):
  - Spin a containerized SSH server (`linuxserver/openssh-server`) and a SOCKS proxy (`microsocks` or `dante-server`).
  - Plink transport: connect through SOCKS using `-proxycmd "<bundled connect helper>"`; verify command execution and host-key pinning.
  - Netmiko transport: connect through SOCKS via PySocks; verify same.
  - Both transports against the same simulated server must produce identical `ExecutionResult` shape.
- **F5-output fixtures:** under `tests/fixtures/f5_outputs/`. Ship empty placeholders with `# TODO: capture from lab device <model> <version>`. **Do not fabricate.** Tests that require real F5 output must be marked `pytest.mark.requires_lab_fixture` and skipped when the fixture is the empty placeholder. Document in README how to capture.
- **Secret-leak detector:** post-test script that greps every file written under the test run directory for any known plaintext secret loaded via test fixtures; fails the suite on hit.
- **GUI tests** (`pytest-qt`): smoke-test the main window opens, the validation modal renders, the host-key-change modal blocks until input.

---

## 17. Packaging

```
pyinstaller --noconfirm --windowed --onedir \
            --name f5fleet \
            --icon resources/f5fleet.ico \
            src/f5fleet/__main__.py
```
Bundle a copy of `plink.exe` (PuTTY 0.84+) into `resources/bin/` and ensure `PlinkTransport` looks there. Verify the PuTTY redistribution license terms before shipping — link to the upstream as the source.

Output: `dist/f5fleet/` folder (~80 MB), runs on clean Win10/11 with no Python. README explains: copy folder to user-writable location, run `f5fleet-gui.exe` or `f5fleet.exe`. Authenticode signing is recommended (mention in README; not required for build).

LGPLv3 compliance:
- `--onedir` (NOT `--onefile`) so Qt DLLs are user-replaceable.
- Ship `LICENSES/` directory with all third-party licenses (PySide6, PyInstaller bootloader, plink/PuTTY, netmiko, paramiko, cryptography, argon2-cffi, PySocks, typer, pydantic, keyring).
- Provide a written offer for Qt source in the README.

---

## 18. Phase 2 (design hooks now, do not implement)

- Template commands: define a `TemplateCommand(raw: str, variables: list[VariableSpec])` model. A `VariableResolver` interface is invoked per device before validation. Reserve `<UPPER_SNAKE>` syntax. Known initial variables: `<SELF_IP>`, `<FLOAT_IP>`, `<HOSTNAME>`, `<PARTITION>`, `<DEVICE_GROUP>`. Resolver queries are tmsh `list` commands — document the tmsh queries with K-article references when implementing.
- Curated command library: a read-only YAML in `resources/library/` shipped with the app, each entry tagged `safe`, `requires_confirm`, or `destructive` and citing the F5 doc URL that describes it.
- iControl REST transport: implement the `Transport` interface backed by `requests` against the device's REST endpoint. Same proxy/cred/vault plumbing applies.

---

## 19. Acceptance criteria

A build is acceptable when:
1. All unit tests pass; secret-leak detector reports zero hits.
2. Integration suite passes end-to-end through a containerized SOCKS proxy for both transports.
3. `f5fleet --dry-run --devices sample.txt --commands sample.txt --from-putty-session test` prints a coherent per-device plan with F5 safety steps annotated, without opening any network connection.
4. `f5fleet vault create/test/delete` round-trips on both keyring and file backends.
5. GUI launches on a clean Windows 10/11 VM from the `--onedir` build; main window, validation modal, host-key-change modal all render and behave per §14.
6. README explains: install plink path vs netmiko path, vault setup, policy customization, host-key model, LGPL obligations.
7. No `TODO` left in source without a tracking comment of the form `# TODO(phase2): ...` or `# UNVERIFIED: ...`.
8. Policy file ships with the conservative defaults shown in §9.1 and is parsed cleanly.
9. Zero hardcoded credentials, IPs, or hostnames anywhere outside `tests/`.

---

## 20. Source citations to verify before coding

Before you write a line of code that depends on any of these, open the URL and verify the claim. If a URL is unreachable, find the equivalent on an official mirror; if no source confirms, mark the dependent code `# UNVERIFIED:` and gate it behind a test that XFAILs until verified.

**PuTTY / plink:**
- Plink option index, batch, hostkey, proxycmd, load, -m, -pw/-pwfile, -i, session logging: https://www.chiark.greenend.org.uk/~sgtatham/putty/0.84/htmldoc/ (Chapter 3, §3.11.3 subsections; Chapter 4 §4.16 Proxy)
- Mirror for offline reference: https://wa2l-wintools.sourceforge.net/chm/PuTTY/html/
- FAQ "Where does PuTTY store its data?": https://wa2l-wintools.sourceforge.net/chm/PuTTY/html/faq-settings.html
- Latest release: https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

**F5 BIG-IP:**
- tmsh cli preference (pager): https://clouddocs.f5.com/cli/tmsh-reference/latest/modules/cli/cli_preference.html
- tmsh `-c` and `-q`: https://my.f5.com/manage/s/article/K13530510
- tmsh exit-code unreliability: https://community.f5.com/discussions/technicalforum/tmsh-error-handling--exit-codes/66479
- tmsh transactions: https://clouddocs.f5.com/cli/tmsh-reference/v16/modules/cli/cli_transaction.html
- `load sys config verify` (and HA caveat): https://my.f5.com/manage/s/article/K15491 and https://my.f5.com/manage/s/article/K69327411
- Failover status: https://my.f5.com/manage/s/article/K08452454
- Sync status: https://clouddocs.f5.com/cli/tmsh-reference/latest/modules/cm/cm_sync-status.html
- Config-sync best practice: https://my.f5.com/manage/s/article/K14856
- `force-full-load-push` danger: https://my.f5.com/manage/s/article/K63470472
- UCS archive: https://clouddocs.f5.com/cli/tmsh-reference/v16/modules/sys/sys_ucs.html and https://my.f5.com/manage/s/article/K4423
- `load sys config default` (factory reset): https://my.f5.com/manage/s/article/K13127 and https://my.f5.com/manage/s/article/K6887
- BIG-IP TMOS Operations Guide: https://my.f5.com/manage/s/article/K23913901
- Banners: https://my.f5.com/manage/s/article/K6068 and https://my.f5.com/manage/s/article/K71515276
- 21.0 persistence change: https://techdocs.f5.com/en-us/bigip-21-0-0/big-ip-release-notes/big-ip-new-features.html
- tmsh reference PDF (partitions, route domains): https://clouddocs.f5.com/cli/tmsh-reference/v16/_downloads/13b00f5d3041bf8c55b30af98042c034/tmsh_16.0.0.pdf

**Netmiko / Paramiko / PySocks:**
- F5 tmsh driver source: https://github.com/ktbyers/netmiko/blob/develop/netmiko/f5/f5_tmsh_ssh.py
- `sock=` parameter: https://github.com/ktbyers/netmiko/blob/develop/netmiko/base_connection.py
- Paramiko proxy docs: https://docs.paramiko.org/en/stable/api/proxy.html
- PySocks: https://pypi.org/project/PySocks/

**PySide6 / PyInstaller:**
- PySide6 PyPI: https://pypi.org/project/PySide6/
- Qt for Python deployment: https://doc.qt.io/qtforpython-6/deployment/deployment-pyinstaller.html
- QThread reference: https://doc.qt.io/qtforpython-6/PySide6/QtCore/QThread.html
- PyInstaller LGPL onefile caveat: https://github.com/orgs/pyinstaller/discussions/5499

---

## Final instruction to Codex

Produce a small first vertical slice before building out the whole tree:

1. `core/models.py`, `core/redact.py`, `transport/base.py`, `transport/plink.py` (minimum viable: connect, send one command, return result, redact secrets).
2. A CLI `f5fleet run --device <ip> --command "<cmd>" --credential <name> --transport plink` that goes end-to-end against a containerized SSH server with no proxy.
3. Unit tests for redact + plink command construction (no network).

Stop, run the tests, and confirm green. Then proceed with the validation engine (§9), then proxy + credentials, then Netmiko transport, then F5 safety layer, then GUI, then packaging. Each slice ends with passing tests before the next begins. Keep commits small and focused.

When you encounter ambiguity not resolved by this brief or the cited docs: stop and ask, do not guess.
