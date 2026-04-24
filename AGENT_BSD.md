# jataizinho-bsd / `jtzobsd` — Spec-Driven Implementation File

Version: 1.0.0  
Target OS: NetBSD 10.1  
Final executable command: `jtzobsd`  
Implementation language: pure `tcsh` 6.24 syntax  
Execution model: self-contained executable, root-run, zero-interaction, autonomous desktop bootstrapper  
Desktop policy: Sawfish + XDM only  
Primary output: machine-readable JSON report describing actions, modifications, validation, warnings, and final status

---

## 0. Purpose

`jtzobsd` is a single-file `tcsh` executable that turns a fresh or partially configured NetBSD 10.1 installation into a functional X11 desktop using only:

- NetBSD base X11 / Xorg infrastructure where available.
- XDM as the display manager.
- Sawfish as the window manager.
- pkgsrc binary packages through `pkgin` where available, with `pkg_add` bootstrap fallback.
- Deterministic file generation under `/etc`, `/usr/pkg`, `/root`, and created desktop-user homes.
- Zero interactive prompts.
- Fault-tolerant installation and validation.
- JSON-only final result output on stdout.

The script must not require shell interaction, text editors, manual package selection, manual `Xorg -configure`, manual user edits, or post-install instructions to make the desktop autonomous.

---

## 1. Source-of-Truth Constraints

### 1.1 Hard constraints

| Area | Requirement |
|---|---|
| Shell | The script must be valid `tcsh` 6.24-compatible code. |
| File shape | One executable file named `jtzobsd`. |
| OS | NetBSD 10.1 only; unsupported versions must be detected and reported. |
| Desktop | Sawfish + XDM only. No LightDM, SLiM, GDM, SDDM, LXDM, GNOME session, KDE session, XFCE session, or Wayland session. |
| Interactivity | No `read`, no prompts, no blocking confirmation flows. |
| Output | Final stdout must be JSON. Human progress logs must go to stderr or a log file. |
| Safety | Must back up every modified existing config file before modifying it. |
| Idempotency | Re-running must converge without duplicating config lines. |
| Fault tolerance | Must continue where safe, report failures precisely, and avoid corrupt partial files. |
| Validation | Must validate prerequisites, package manager, package installation, generated configs, XDM enablement, X session launchability, and final state. |

### 1.2 Soft constraints

- Prefer base X11 over modular Xorg when `/usr/X11R7/bin/Xorg` exists.
- Prefer `pkgin` over direct `pkg_add` after pkgin bootstrap.
- Prefer generated drop-in files over editing large vendor defaults.
- Prefer generic Xorg fallback configuration that works across common NetBSD hardware, especially `wsfb` and `modesetting`.
- Prefer reversible, timestamped backups.
- Prefer stable, conservative sysctl tuning over risky benchmark-only tuning.

---

## 2. Runtime Assumptions and External Facts

The implementation must encode these assumptions as checks, not blind assumptions:

1. NetBSD X11 binaries may live in `/usr/X11R7/bin`; the script must add this path to internal command lookup when present.
2. XDM is the intended display manager and can be enabled at boot through `xdm=YES` in `/etc/rc.conf`.
3. `/etc/rc.conf` is a shell-sourced startup configuration file, so modifications must remain syntactically safe.
4. `/etc/sysctl.conf` is the persistent boot-time sysctl file and accepts `name=value` style settings.
5. `pkg_add` is available by default on NetBSD installations that include package tools; `pkgin` may require bootstrap through `pkg_add`.
6. Sawfish exists in pkgsrc as package `sawfish`, but package names for auxiliary productivity tools may vary by architecture/repository and must be installed with candidates/fallbacks.

---

## 3. Invocation Contract

### 3.1 Command forms

```sh
jtzobsd
jtzobsd --dry-run
jtzobsd --validate-only
jtzobsd --json-pretty
jtzobsd --force
jtzobsd --no-reboot-hint
jtzobsd --help
jtzobsd --version
```

### 3.2 Option behavior

| Option | Behavior |
|---|---|
| none | Full autonomous setup and validation. |
| `--dry-run` | Detect system, plan actions, do not modify files, do not install packages, still emit JSON. |
| `--validate-only` | Run all validation probes without modifying state. |
| `--json-pretty` | Pretty-print final JSON if possible using available formatter; otherwise compact JSON. |
| `--force` | Reapply managed files even if they already exist. Must still back up changed existing files. |
| `--no-reboot-hint` | Do not mark reboot as recommended unless strictly required. |
| `--help` | Print help JSON object and exit 0. |
| `--version` | Print version JSON object and exit 0. |

### 3.3 Exit codes

| Code | Meaning |
|---:|---|
| 0 | Success; desktop configured and validation passed or passed with only nonfatal warnings. |
| 1 | Generic failure. |
| 2 | Unsupported OS/version or non-root execution. |
| 3 | Package manager bootstrap/install failure. |
| 4 | Configuration write failure. |
| 5 | X11/XDM/Sawfish validation failure. |
| 6 | JSON report generation failure. |
| 7 | Validate-only detected an invalid or incomplete desktop state. |

Even on nonzero exit, stdout must contain valid JSON unless JSON generation itself failed. If JSON generation fails, stderr must contain a minimal diagnostic.

---

## 4. Managed State

### 4.1 Directories

The script must create these directories when missing:

```text
/var/log/jtzobsd
/var/backups/jtzobsd
/etc/X11/xorg.conf.d
/etc/X11/xdm
/usr/local/bin
/usr/local/share/jtzobsd
/usr/local/share/jtzobsd/templates
/usr/local/share/jtzobsd/state
/usr/pkg/etc/xdg/autostart        # if /usr/pkg exists or packages require it
/root/.config
/root/.sawfish
```

For each non-system desktop user created or discovered, it must ensure:

```text
$HOME/.xsession
$HOME/.xinitrc
$HOME/.sawfish/rc
$HOME/.Xresources
$HOME/.config/jtzobsd/session-check.sh
```

### 4.2 Managed files

| Path | Owner | Mode | Purpose |
|---|---:|---:|---|
| `/usr/local/bin/jtzobsd` | root:wheel | 0755 | Installed executable copy, when run from another path. |
| `/var/log/jtzobsd/jtzobsd.log` | root:wheel | 0600 | Detailed stderr-style log. |
| `/usr/local/share/jtzobsd/state/last-report.json` | root:wheel | 0644 | Last JSON report copy. |
| `/etc/X11/xorg.conf.d/10-jtzobsd-keyboard.conf` | root:wheel | 0644 | Keyboard defaults. |
| `/etc/X11/xorg.conf.d/20-jtzobsd-video.conf` | root:wheel | 0644 | Xorg video fallback. |
| `/etc/X11/xorg.conf.d/30-jtzobsd-input.conf` | root:wheel | 0644 | Mouse/input defaults. |
| `/etc/X11/xdm/Xsession` | root:wheel | 0755 | XDM session dispatcher; may back up vendor file first. |
| `/etc/X11/xdm/Xresources` | root:wheel | 0644 | XDM login appearance. |
| `/etc/X11/xdm/xdm-config` | root:wheel | 0644 | XDM configuration with conservative local defaults. |
| `/etc/sysctl.conf` | root:wheel | 0644 | Persistent safe sysctl tunables. |
| `/etc/rc.conf` | root:wheel | preserve | Enable XDM and required services. |
| `/etc/ttys` | root:wheel | preserve | Enable X console where required. |

### 4.3 Backup rule

Before modifying any existing file:

```text
/var/backups/jtzobsd/<absolute-path-with-slashes-replaced>.<YYYYMMDDHHMMSS>.bak
```

Example:

```text
/var/backups/jtzobsd/etc_rc.conf.20260424183022.bak
```

The JSON report must include every backup path.

---

## 5. Package Policy

### 5.1 Package manager resolution

The script must resolve package installation in this order:

1. Detect `/usr/pkg/bin/pkgin` or `pkgin` in `PATH`.
2. If absent, detect `pkg_add`.
3. If `pkg_add` exists, attempt `pkg_add pkgin` using configured package path.
4. If no package path is configured, infer a conservative repository URL from:
   - `uname -m`
   - `uname -p`
   - `uname -r` major branch
   - `/etc/pkg_install.conf`
5. Run `pkgin -y update` if pkgin is available.
6. Install package sets using `pkgin -y install ...`.
7. Fall back to `pkg_add` only for required packages when pkgin is unavailable.

Package failures must be classified as:

- `required_failed`: fail final validation.
- `optional_failed`: warning only.
- `candidate_failed_then_alternative_succeeded`: success with note.

### 5.2 Required package candidates

The script must install at least one valid package for each capability.

| Capability | Candidate packages | Required |
|---|---|---:|
| Sawfish WM | `sawfish` | yes |
| Terminal | `xterm`, `rxvt-unicode`, `mlterm` | yes; at least one |
| Web browser | `firefox`, `firefox-esr`, `seamonkey`, `dillo`, `netsurf` | yes; at least one |
| Text editor GUI | `mousepad`, `leafpad`, `emacs`, `vim-gtk3`, `gvim`, `xedit` | yes; at least one |
| File manager | `pcmanfm`, `xfe`, `rox-filer`, `worker` | yes; at least one |
| Archive tools | `zip`, `unzip`, `p7zip`, `gtar` | yes; install all available |
| TLS/download | `curl`, `wget`, `ca-certificates` | yes; at least one downloader plus certs when available |
| Fonts | `dejavu-ttf`, `noto-ttf`, `liberation-ttf`, `fontconfig` | yes; at least one font family plus fontconfig if available |
| Image viewer | `feh`, `viewnior`, `gpicview` | optional |
| PDF viewer | `mupdf`, `evince`, `xpdf` | optional but strongly preferred |
| Office suite | `libreoffice`, `abiword`, `gnumeric` | optional but strongly preferred; at least one office tool if full suite unavailable |
| Audio mixer | `xmix`, `aumix`, `mixer.app` | optional |
| Desktop utilities | `xclock`, `xcalc`, `xmessage`, `xset`, `xrdb` | prefer base X11 first; package only if absent |
| Session helpers | `dbus`, `consolekit`, `polkit` | optional; only enable services if installed and rc.d scripts exist |

### 5.3 Installation algorithm

For each capability:

1. Skip already installed packages using `pkg_info -e` or `pkg_info -Q PKGPATH` where safe.
2. Try candidates in priority order.
3. Record each attempt.
4. Stop once minimum capability count is satisfied.
5. Continue optional candidates without failing global execution.
6. Never wait for user input.

---

## 6. User and Session Policy

### 6.1 Desktop users

The script must configure sessions for:

1. Root, always.
2. Existing human users discovered from `/etc/passwd` where:
   - UID >= 1000, or
   - home path is under `/home`, and
   - shell is not `/sbin/nologin`, `/usr/sbin/nologin`, `/bin/false`, or empty.
3. Optional created default user only when no human user exists.

### 6.2 Default user creation

If no desktop-capable user exists, create:

```text
username: desktop
home: /home/desktop
primary shell: /bin/tcsh if available, else /bin/csh
comment/gecos: jataizinho-bsd desktop user
password: locked by default unless a safe local policy exists
```

Because the script must be zero-interaction, it must not ask for or set a plaintext password. The JSON must report that the account is created but password-locked if applicable.

### 6.3 `.xsession` contract

Generated `.xsession` must:

- Be POSIX `/bin/sh` compatible even though the main script is `tcsh`, because XDM commonly executes session scripts through `/bin/sh` semantics.
- Export a complete `PATH` including `/usr/X11R7/bin`, `/usr/pkg/bin`, `/usr/pkg/sbin`, `/usr/local/bin`, `/bin`, `/sbin`, `/usr/bin`, `/usr/sbin`.
- Load `$HOME/.Xresources` via `xrdb` when present.
- Start a minimal set of background helpers if available:
  - `xsetroot`
  - `xset`
  - `xclock` optional
  - terminal fallback launcher optional
- Exec `sawfish` as final foreground window manager.
- If `sawfish` is unavailable at runtime, fallback to `twm` only as an emergency diagnostic and report validation failure. The final configured target is still Sawfish only.

Minimum `.xsession` content:

```sh
#!/bin/sh
PATH=/usr/X11R7/bin:/usr/pkg/bin:/usr/pkg/sbin:/usr/local/bin:/bin:/sbin:/usr/bin:/usr/sbin
export PATH
DISPLAY=${DISPLAY:-:0}
export DISPLAY
[ -r "$HOME/.Xresources" ] && command -v xrdb >/dev/null 2>&1 && xrdb -merge "$HOME/.Xresources"
command -v xsetroot >/dev/null 2>&1 && xsetroot -solid '#1b1d1f'
command -v xset >/dev/null 2>&1 && xset b off
if command -v sawfish >/dev/null 2>&1; then
  exec sawfish
fi
if command -v twm >/dev/null 2>&1; then
  xmessage 'jtzobsd: sawfish missing; emergency twm fallback started' &
  exec twm
fi
xmessage 'jtzobsd: no usable window manager found'
exit 127
```

### 6.4 Sawfish configuration

Generated `$HOME/.sawfish/rc` must provide:

- Basic modifier key bindings.
- Terminal launcher binding.
- Browser launcher binding with candidate search.
- File manager launcher binding with candidate search.
- Usable focus policy.
- Workspaces.
- Conservative decoration/theme selection.

It must not depend on GNOME, KDE, XFCE, LXDE, systemd, dbus, or Wayland.

---

## 7. Xorg Configuration Policy

### 7.1 Goals

The Xorg configuration must be automatic and fault tolerant:

- Prefer Xorg auto-detection when it works.
- Add minimal drop-ins only to improve portability.
- Use fallback video strategy, not hardware-specific forced drivers unless detected.
- Avoid making X fail on systems where auto-detection would have worked.

### 7.2 Video strategy

The script must generate `/etc/X11/xorg.conf.d/20-jtzobsd-video.conf` only if no stronger local admin config exists or `--force` is set.

Preferred order:

1. If DRM/KMS appears available, allow `modesetting` by not forcing a driver, or generate a modesetting stanza only when logs show fallback failure.
2. If framebuffer-only environment appears likely, provide `wsfb` fallback.
3. Do not hard-code resolution.
4. Do not hard-code BusID.
5. Do not force acceleration.

Conservative fallback example:

```conf
Section "Device"
    Identifier "JTZOBSD-Autovideo"
    Driver "wsfb"
EndSection
```

If `wsfb` drop-in causes validation failure, the script must rename it to:

```text
/etc/X11/xorg.conf.d/20-jtzobsd-video.conf.disabled
```

Then re-test with auto-detection.

### 7.3 Input strategy

Generated input config:

```conf
Section "InputClass"
    Identifier "JTZOBSD keyboard defaults"
    MatchIsKeyboard "on"
    Option "XkbLayout" "us"
EndSection

Section "InputClass"
    Identifier "JTZOBSD pointer defaults"
    MatchIsPointer "on"
    Option "Emulate3Buttons" "on"
EndSection
```

Keyboard layout must be configurable through an internal variable, default `us`, not through a prompt.

### 7.4 Xorg validation probes

The script must attempt these probes where possible:

1. `command -v Xorg` or `/usr/X11R7/bin/Xorg` exists.
2. `Xorg -version` returns 0.
3. `xdpyinfo` exists or is installable/base available.
4. `Xorg :99 -configdir /etc/X11/xorg.conf.d -noreset +extension GLX +extension RANDR -logfile /var/log/jtzobsd/Xorg.99.log` can start briefly in a controlled test when no active X display blocks it.
5. If direct Xorg probe is unsafe/unavailable, perform static config validation and report `xorg_runtime_probe_skipped` with reason.

The script must not leave test X servers running.

---

## 8. XDM Configuration Policy

### 8.1 Enablement

The script must ensure `/etc/rc.conf` includes exactly one effective setting:

```sh
xdm=YES
```

If another display manager is detected as enabled, it must be disabled where safe and reported:

```text
gdm=NO
sddm=NO
lightdm=NO
slim=NO
lxdm=NO
```

Only XDM may remain enabled.

### 8.2 XDM session dispatcher

The managed `/etc/X11/xdm/Xsession` must:

- Run the logging user’s `$HOME/.xsession` when executable or readable.
- Fall back to system Sawfish session.
- Emit errors to `$HOME/.xsession-errors` when writable, else `/var/log/jtzobsd/xdm-session-errors.log`.

Minimum logic:

```sh
#!/bin/sh
PATH=/usr/X11R7/bin:/usr/pkg/bin:/usr/pkg/sbin:/usr/local/bin:/bin:/sbin:/usr/bin:/usr/sbin
export PATH
ERR="$HOME/.xsession-errors"
touch "$ERR" >/dev/null 2>&1 || ERR="/var/log/jtzobsd/xdm-session-errors.log"
exec >>"$ERR" 2>&1
if [ -r "$HOME/.xsession" ]; then
  exec /bin/sh "$HOME/.xsession"
fi
if command -v sawfish >/dev/null 2>&1; then
  exec sawfish
fi
if command -v twm >/dev/null 2>&1; then
  exec twm
fi
exit 127
```

### 8.3 XDM resources

The script must write conservative XDM resources that improve usability without depending on extra display managers:

```text
xlogin*login.translations: #override Ctrl<Key>R: abort-display()\n<Key>F1: set-session-argument(failsafe) finish-field()
xlogin*greeting: jataizinho-bsd NetBSD desktop
xlogin*namePrompt: login:
xlogin*passwdPrompt: password:
xlogin*fail: Login incorrect
```

### 8.4 Service start policy

After configuration:

1. If in `--dry-run`: do nothing.
2. If `--validate-only`: do nothing.
3. If current runlevel/service environment permits: run `/etc/rc.d/xdm onestart` only after validation.
4. If XDM is already running: do not restart abruptly unless `--force`; report state.
5. Recommend reboot only if service could not be safely started live but boot configuration is valid.

---

## 9. Sysctl Performance Tuning Policy

### 9.1 Tuning principles

Tunings must be conservative, reversible, and only written if the MIB exists. The script must test each MIB with `sysctl -n <name>` before adding it.

### 9.2 Candidate tunables

The following candidate tunables may be considered, but must be applied only if present on the target system:

```text
kern.maxfiles
kern.maxproc
kern.sbmax
net.inet.tcp.recvbuf_auto
net.inet.tcp.sendbuf_auto
net.inet.tcp.recvspace
net.inet.tcp.sendspace
vm.filemin
vm.filemax
vm.anonmin
vm.anonmax
vm.execmin
vm.execmax
```

### 9.3 Conservative target values

Target values must be calculated from current values and system memory, not blindly forced. Rules:

- Never reduce existing values.
- Never set values above documented kernel acceptance.
- Use small increases for desktop interactivity and file/socket capacity.
- If a sysctl write fails at runtime, do not persist it.
- If a sysctl MIB does not exist, record it under `skipped_sysctls`.

Example safe policy:

```text
kern.maxfiles = max(current, 16384)
kern.maxproc  = max(current, 2048)
```

Network buffer values must only be changed if current values are clearly low and the MIB exists.

### 9.4 Managed block

All `/etc/sysctl.conf` modifications must live inside a managed block:

```text
# BEGIN JTZOBSD MANAGED SYSCTL
name=value
# END JTZOBSD MANAGED SYSCTL
```

On rerun, replace only this block.

---

## 10. rc.conf Modification Policy

The script must not rewrite `/etc/rc.conf` wholesale. It must update or append managed assignments safely.

### 10.1 Required assignments

```sh
xdm=YES
```

### 10.2 Conditional assignments

Only when the matching rc.d script exists:

```sh
dbus=YES
rpcbind=YES       # only if a selected package requires it; normally avoid
```

### 10.3 Disabled display managers

If present and enabled, set:

```sh
gdm=NO
sddm=NO
lightdm=NO
slim=NO
lxdm=NO
```

### 10.4 Syntax validation

After editing `/etc/rc.conf`, validate that it remains parseable by `/bin/sh` or the NetBSD rc tooling where possible. If validation fails:

1. Restore backup.
2. Mark `rc_conf_valid=false`.
3. Fail with exit code 4.

---

## 11. ttys Policy

The script must inspect `/etc/ttys` for X console entries. It must not blindly corrupt terminal definitions.

If required for XDM on the target configuration, ensure an appropriate X display entry is enabled according to NetBSD conventions. If the file cannot be confidently modified, report a warning and rely on rc.d XDM startup.

All `/etc/ttys` changes must be backed up and JSON-reported.

---

## 12. JSON Output Contract

### 12.1 stdout rule

The final stdout of every normal run must be one valid JSON object and nothing else.

All progress logs must go to:

```text
stderr
/var/log/jtzobsd/jtzobsd.log
```

### 12.2 Top-level schema

```json
{
  "schema": "jtzobsd.report.v1",
  "project": "jataizinho-bsd",
  "command": "jtzobsd",
  "version": "1.0.0",
  "mode": "apply|dry_run|validate_only|help|version",
  "started_at": "ISO-8601-like local timestamp",
  "ended_at": "ISO-8601-like local timestamp",
  "duration_seconds": 0,
  "host": {
    "hostname": "string",
    "os_name": "NetBSD",
    "os_release": "10.1",
    "machine": "string",
    "architecture": "string",
    "is_root": true
  },
  "status": "success|partial|failed",
  "exit_code": 0,
  "summary": {
    "desktop_configured": true,
    "xdm_enabled": true,
    "sawfish_available": true,
    "xorg_available": true,
    "session_autonomous": true,
    "reboot_recommended": false
  },
  "actions": [],
  "packages": {
    "manager": "pkgin|pkg_add|none",
    "updated_index": true,
    "installed": [],
    "already_present": [],
    "failed_required": [],
    "failed_optional": [],
    "capabilities": {}
  },
  "files": {
    "created": [],
    "modified": [],
    "unchanged": [],
    "backups": [],
    "restored": []
  },
  "services": {
    "enabled": [],
    "disabled": [],
    "started": [],
    "already_running": [],
    "failed": []
  },
  "sysctl": {
    "applied_runtime": [],
    "persisted": [],
    "skipped_missing": [],
    "failed": []
  },
  "users": {
    "configured": [],
    "created": [],
    "skipped": []
  },
  "validation": {
    "checks": [],
    "passed": [],
    "warnings": [],
    "failed": []
  },
  "errors": [],
  "warnings": [],
  "log_file": "/var/log/jtzobsd/jtzobsd.log"
}
```

### 12.3 Action object

```json
{
  "id": "short_stable_action_id",
  "kind": "detect|install|write_file|edit_file|enable_service|start_service|validate|backup|restore",
  "target": "string",
  "status": "ok|changed|skipped|warning|failed",
  "message": "string"
}
```

### 12.4 Validation check object

```json
{
  "id": "xorg_binary_exists",
  "target": "/usr/X11R7/bin/Xorg",
  "required": true,
  "status": "pass|warn|fail|skip",
  "observed": "string",
  "remediation": "string"
}
```

### 12.5 JSON escaping requirements in tcsh

Because pure `tcsh` lacks native JSON support, the implementation must include a JSON string escape function or pipeline that escapes:

- backslash
- double quote
- tab
- carriage return
- newline
- control characters where practical

If using `sed`/`awk` for escaping, those tools are allowed as base utilities, but the script must remain `tcsh`-driven and self-contained.

---

## 13. Validation Matrix

### 13.1 Required validations

| ID | Check | Required | Failure code |
|---|---|---:|---:|
| `root_user` | Effective UID is 0. | yes | 2 |
| `netbsd_version` | `uname -s` is `NetBSD` and release begins with `10.1`. | yes | 2 |
| `tcsh_version` | Running shell supports required tcsh syntax; preferred 6.24. | yes | 2 |
| `writable_etc` | `/etc` writable unless validate-only. | yes | 4 |
| `xorg_binary_exists` | `Xorg` found in `/usr/X11R7/bin` or PATH. | yes | 5 |
| `xdm_binary_exists` | `xdm` found. | yes | 5 |
| `sawfish_binary_exists` | `sawfish` installed and executable. | yes | 5 |
| `xdm_enabled_rc_conf` | `/etc/rc.conf` effectively sets `xdm=YES`. | yes | 5 |
| `no_other_dm_enabled` | Other display managers disabled. | yes | 5 |
| `xsession_exists` | At least root and each human user have usable `.xsession`. | yes | 5 |
| `xsession_execs_sawfish` | Generated session resolves Sawfish. | yes | 5 |
| `xdm_xsession_dispatch` | XDM dispatcher can call user `.xsession`. | yes | 5 |
| `xorg_static_config_valid` | Generated Xorg snippets are syntactically plausible. | yes | 5 |
| `xorg_runtime_probe` | Controlled test X server can start or is explicitly skipped with reason. | warn/fail depending environment | 5 |
| `json_valid` | Final report parses as JSON using available parser, or internal structural check passes. | yes | 6 |

### 13.2 Desktop autonomous definition

`session_autonomous=true` only if all are true:

1. XDM is enabled for boot.
2. XDM session dispatcher exists and is executable.
3. At least one desktop-capable user has `.xsession`.
4. `.xsession` launches Sawfish without requiring `.xinitrc`, manual `startx`, or user editing.
5. Xorg binary exists and either runtime probe passes or runtime probe is skipped for a non-config reason such as active display conflict.
6. Sawfish binary exists.
7. Required terminal/browser/editor/file-manager capabilities are satisfied.

---

## 14. Fault Tolerance

### 14.1 Atomic file writes

All generated files must be written to a temporary file first:

```text
<target>.jtzobsd.tmp.<pid>
```

Then:

1. Set owner/mode on temp file.
2. Validate temp file if applicable.
3. Back up existing target.
4. Move temp file into place with `mv -f`.
5. Verify target exists and mode is correct.

### 14.2 Restore-on-failure

For critical files:

- `/etc/rc.conf`
- `/etc/sysctl.conf`
- `/etc/X11/xdm/Xsession`
- `/etc/X11/xdm/xdm-config`
- `/etc/ttys`

If post-write validation fails, restore the immediate backup.

### 14.3 Partial success

The script may return `status=partial` only when:

- Core XDM + Sawfish session works or is boot-configured, but optional productivity packages failed.
- Runtime Xorg probe was skipped for a documented environmental reason but static configuration is complete.
- Service start failed live, but boot enablement is correct and reboot is recommended.

The script must return `status=failed` if Sawfish, XDM, or Xorg cannot be made available.

---

## 15. Pure tcsh Implementation Architecture

### 15.1 Required internal sections

The final script should be organized as labeled sections using comments:

```tcsh
#!/bin/tcsh -f
# jtzobsd - jataizinho-bsd NetBSD desktop bootstrapper
# SECTION 00: constants
# SECTION 01: argument parsing
# SECTION 02: logging and JSON helpers
# SECTION 03: command detection
# SECTION 04: OS validation
# SECTION 05: package manager
# SECTION 06: package capabilities
# SECTION 07: filesystem helpers
# SECTION 08: rc.conf/sysctl/ttys editors
# SECTION 09: Xorg generation
# SECTION 10: XDM generation
# SECTION 11: user session generation
# SECTION 12: service control
# SECTION 13: validation
# SECTION 14: report emission
```

### 15.2 tcsh coding rules

- Use `#!/bin/tcsh -f` to avoid user startup files.
- Set a known path:

```tcsh
set path = ( /usr/X11R7/bin /usr/pkg/bin /usr/pkg/sbin /usr/local/bin /bin /sbin /usr/bin /usr/sbin )
```

- Use `set var = "value"` syntax consistently.
- Use `if ( condition ) then ... endif` syntax.
- Use `foreach item ( ... ) ... end` loops.
- Avoid arrays requiring advanced shells.
- Avoid Bashisms: no `$()`, no `[[ ]]`, no process substitution, no associative arrays.
- Use backticks only when necessary and quote defensively.
- Redirect noisy commands to log/stderr, not stdout.
- Never let package-manager progress pollute stdout.

### 15.3 Temporary files

Use:

```tcsh
set JTZ_PID = $$
set JTZ_TMPDIR = "/tmp/jtzobsd.$JTZ_PID"
mkdir -p "$JTZ_TMPDIR"
```

Cleanup on normal completion:

```tcsh
rm -rf "$JTZ_TMPDIR"
```

Because `tcsh` signal trapping is limited, the script must tolerate stale `/tmp/jtzobsd.*` directories and may remove only its own PID directory.

---

## 16. Package Capability Resolution Detail

### 16.1 Capability object

Each capability in the JSON must include:

```json
{
  "terminal": {
    "required": true,
    "satisfied": true,
    "selected": "xterm",
    "candidates": ["xterm", "rxvt-unicode", "mlterm"],
    "attempts": [
      {"package":"xterm","status":"already_present|installed|failed|skipped"}
    ]
  }
}
```

### 16.2 Required minimum capability set

The final system must have:

- `sawfish`
- one terminal
- one browser
- one GUI or terminal editor
- one file manager
- basic archive tools
- font rendering support
- download/TLS support

Optional productivity suite should be attempted but must not block the core desktop if unavailable for the architecture.

---

## 17. Security and Safety

### 17.1 No credential handling

The script must not:

- Ask for passwords.
- Store passwords.
- Generate weak passwords.
- Enable passwordless remote login.
- Enable root SSH login.
- Modify SSH configuration unless explicitly added in a future spec.

### 17.2 XDM exposure

The script must keep XDM local by default:

- Disable or avoid XDMCP remote listening unless explicitly required in a future spec.
- Prefer local display `:0`.
- Avoid broad `xhost +`.

### 17.3 Permissions

- User session files: owner user, group primary group, mode `0755` for `.xsession` and `.xinitrc`, `0644` for `.Xresources`, `0700` for `.sawfish`.
- Root-managed files: root:wheel.
- Logs: root-readable only when they may contain system details.

---

## 18. Logging Contract

### 18.1 Log destinations

- stdout: final JSON only.
- stderr: concise progress and fatal diagnostics.
- `/var/log/jtzobsd/jtzobsd.log`: detailed command output.

### 18.2 Log format

Each log line should include:

```text
YYYY-MM-DDTHH:MM:SS level component message
```

Example:

```text
2026-04-24T18:31:05 info package installing sawfish
```

---

## 19. Test Plan

### 19.1 Static tests

Run on a development machine or NetBSD VM:

```sh
tcsh -n ./jtzobsd
```

Expected:

- No syntax errors.
- No stdout pollution in non-help modes except final JSON.

### 19.2 Dry-run test

```sh
./jtzobsd --dry-run --json-pretty > report.json
```

Validate:

- `report.json` is valid JSON.
- No files modified.
- Planned actions are present.
- Unsupported OS is reported if not NetBSD 10.1.

### 19.3 Fresh NetBSD VM apply test

On NetBSD 10.1 as root:

```sh
./jtzobsd --json-pretty > /root/jtzobsd-report.json
```

Expected:

- Exit 0 or documented partial status only for optional package failures.
- `/etc/rc.conf` contains effective `xdm=YES`.
- `sawfish` resolves in PATH.
- XDM can start.
- Login through XDM opens Sawfish without manual `.xsession` editing.

### 19.4 Idempotency test

Run twice:

```sh
./jtzobsd > first.json
./jtzobsd > second.json
```

Expected second run:

- Mostly `unchanged` actions.
- No duplicate rc.conf/sysctl lines.
- No duplicate managed blocks.
- Same final validation status.

### 19.5 Failure injection tests

| Scenario | Expected |
|---|---|
| Package repository unavailable | Required packages fail, JSON reports package errors, no corrupted config. |
| Existing broken `/etc/rc.conf` | Script reports parse issue; does not worsen file. |
| Missing `/usr/X11R7/bin/Xorg` | Attempts package/base detection; fails validation if unavailable. |
| Existing non-XDM display manager enabled | Disables it where safe; reports action. |
| Sawfish package unavailable | Fails final status; does not claim autonomous desktop. |
| Xorg wsfb config fails | Disables wsfb drop-in and retries auto-detection. |

---

## 20. Acceptance Criteria

The implementation is accepted only when all criteria below are true on a clean NetBSD 10.1 VM with network/package access:

1. `jtzobsd` is executable by root.
2. `tcsh -n jtzobsd` passes.
3. Running `jtzobsd --dry-run` modifies nothing and emits valid JSON.
4. Running `jtzobsd` installs Sawfish and required productivity capabilities or reports exact package failures.
5. `/etc/rc.conf` has effective `xdm=YES`.
6. Other display managers are not enabled.
7. XDM uses a session dispatcher that launches each user’s `.xsession`.
8. User `.xsession` execs Sawfish with a complete PATH.
9. Xorg config is present, minimal, and validated statically plus runtime where possible.
10. Conservative sysctl settings are applied only for existing MIBs and persisted only after runtime success.
11. All modified existing files have backups.
12. Re-running the script is idempotent.
13. stdout is valid JSON and contains every modification and validation result.
14. `session_autonomous=true` only when XDM + Sawfish + Xorg + user session are fully configured.
15. The machine can reboot to XDM and log into Sawfish without any manual post-step.

---

## 21. Implementation Skeleton

This skeleton is not the full implementation; it defines the required structure and style for the final `tcsh` executable.

```tcsh
#!/bin/tcsh -f

set JTZ_PROJECT = "jataizinho-bsd"
set JTZ_COMMAND = "jtzobsd"
set JTZ_VERSION = "1.0.0"
set JTZ_MODE = "apply"
set JTZ_EXIT = 0
set JTZ_STATUS = "success"
set JTZ_PID = $$
set JTZ_TMPDIR = "/tmp/jtzobsd.$JTZ_PID"
set JTZ_LOGDIR = "/var/log/jtzobsd"
set JTZ_BACKUPDIR = "/var/backups/jtzobsd"
set JTZ_LOG = "$JTZ_LOGDIR/jtzobsd.log"
set path = ( /usr/X11R7/bin /usr/pkg/bin /usr/pkg/sbin /usr/local/bin /bin /sbin /usr/bin /usr/sbin )

# Parse args with foreach.
# Create log dirs unless dry-run/validate-only cannot write.
# Detect OS and root.
# Resolve package manager.
# Install package capabilities.
# Generate Xorg/XDM/user session configs atomically.
# Apply sysctl runtime then persist successful values.
# Enable rc.conf services.
# Validate all acceptance checks.
# Emit JSON only on stdout.
# Cleanup tempdir.
```

---

## 22. Non-Goals

`jtzobsd` must not attempt to provide:

- Wayland.
- Full GNOME/KDE/XFCE/LXDE desktop environments.
- Display managers other than XDM.
- Network-manager-style Wi-Fi setup.
- GPU-specific proprietary driver installation.
- Remote desktop exposure.
- Password or identity management beyond safe desktop-user creation when no human users exist.
- Kernel recompilation.
- pkgsrc source builds as the primary path.

---

## 23. Documentation Embedded in Script

The final executable must include a `--help` JSON object with:

```json
{
  "command": "jtzobsd",
  "project": "jataizinho-bsd",
  "usage": [
    "jtzobsd",
    "jtzobsd --dry-run",
    "jtzobsd --validate-only",
    "jtzobsd --json-pretty",
    "jtzobsd --force"
  ],
  "description": "Autonomous NetBSD 10.1 Sawfish + XDM desktop setup with JSON reporting."
}
```

---

## 24. Reference Notes for Implementer

Use these as implementation anchors:

- NetBSD X11 documentation notes X binaries may live under `/usr/X11R7/bin`.
- XDM can be enabled at boot by setting `xdm=YES` in `/etc/rc.conf`.
- NetBSD `rc.conf` is sourced by the rc system, so edits must remain valid shell assignments.
- NetBSD `sysctl.conf` defines boot-time sysctl tunables consumed by `/etc/rc.d/sysctl`.
- pkgsrc/pkgin provides binary package installation on NetBSD, while `pkg_add` is the lower-level default package installer.
- Sawfish is available in pkgsrc as `wm/sawfish` and is an extensible X11 window manager.

---

## 25. Final Definition of Done

A completed `jtzobsd` implementation satisfies this spec when a fresh NetBSD 10.1 host can run:

```sh
chmod +x ./jtzobsd
./jtzobsd --json-pretty > /root/jtzobsd-report.json
reboot
```

After reboot:

1. XDM appears automatically.
2. A configured desktop user can log in.
3. Sawfish starts without manual commands.
4. Terminal, browser, editor, file manager, fonts, archive tools, and TLS/download tools are available according to package capability resolution.
5. `/root/jtzobsd-report.json` and `/usr/local/share/jtzobsd/state/last-report.json` truthfully describe all changes and validation results.
6. A subsequent run of `jtzobsd --validate-only` emits JSON with `status=success` and `summary.session_autonomous=true`.
