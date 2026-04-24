# jataizinho-bsd / `jtzobsd` — Spec-Driven Implementation File

Version: 1.1.0  
Target OS: NetBSD 10.1  
Final executable command: `jtzobsd`  
Implementation language: pure `tcsh` 6.24 syntax  
Execution model: self-contained executable, root-run, zero-interaction, autonomous desktop bootstrapper  
Required CLI operands: `<target_user>` and `<keyboard_layout>` on every operational invocation  
Desktop policy: Sawfish + XDM only  
Primary output: machine-readable JSON report describing actions, modifications, validation, warnings, and final status

---

## 0. Purpose

`jtzobsd` is a single-file `tcsh` executable that turns a fresh or partially configured NetBSD 10.1 installation into a functional X11 desktop using only:

- NetBSD base X11 / Xorg infrastructure where available.
- XDM as the display manager.
- Sawfish as the window manager.
- pkgsrc binary packages through `pkgin` where available, with `pkg_add` bootstrap fallback.
- Deterministic file generation under `/etc`, `/usr/pkg`, `/root`, and target-user home.
- Zero interactive prompts.
- Fault-tolerant installation and validation.
- JSON-only final result output on stdout.

The script must not require shell interaction, text editors, manual package selection, manual `Xorg -configure`, manual user edits, or post-install instructions to make the desktop autonomous. The only user-supplied runtime inputs are the two mandatory CLI operands: target user and keyboard layout.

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
| CLI operands | Every operational run must include exactly one target user and exactly one keyboard layout as positional CLI arguments. |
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

### 3.1 Mandatory operands

`jtzobsd` has two required positional operands for every operational mode:

```text
jtzobsd <target_user> <keyboard_layout> [options]
```

| Operand | Required | Meaning | Validation |
|---|---:|---|---|
| `<target_user>` | yes | Existing local NetBSD account that will receive the Sawfish/XDM desktop session. | Must match a safe local username pattern, exist in `/etc/passwd`, have a real home directory, and not use a disabled login shell. |
| `<keyboard_layout>` | yes | XKB layout code to write into Xorg keyboard configuration. | Must match a conservative XKB layout token pattern such as `us`, `br`, `latam`, `de`, `fr`, or a comma-separated XKB list such as `us,br`; no shell metacharacters. |

The script must never infer, prompt for, or silently default either operand. Missing, empty, malformed, or extra positional operands are fatal argument errors.

The target user is the only non-root desktop user configured. Root may receive emergency/session diagnostics only when explicitly needed by implementation internals, but `session_autonomous=true` must be based on the configured target user.

### 3.2 Command forms

Valid operational forms:

```sh
jtzobsd <target_user> <keyboard_layout>
jtzobsd <target_user> <keyboard_layout> --dry-run
jtzobsd <target_user> <keyboard_layout> --validate-only
jtzobsd <target_user> <keyboard_layout> --json-pretty
jtzobsd <target_user> <keyboard_layout> --force
jtzobsd <target_user> <keyboard_layout> --no-reboot-hint
```

Metadata forms are intentionally argument-free and must not modify the system:

```sh
jtzobsd --help
jtzobsd --version
```

`--help` and `--version` are the only allowed invocations without both operands. They exist solely to let operators discover the mandatory syntax and must return JSON.

### 3.3 Option behavior

| Option | Behavior |
|---|---|
| none | Full autonomous setup and validation for `<target_user>` with `<keyboard_layout>`. |
| `--dry-run` | Validate operands, detect system, plan actions, do not modify files, do not install packages, still emit JSON. |
| `--validate-only` | Validate the current desktop state for `<target_user>` and `<keyboard_layout>` without modifying state. |
| `--json-pretty` | Pretty-print final JSON if possible using available formatter; otherwise compact JSON. |
| `--force` | Reapply managed files for the same target user/layout even if they already exist. Must still back up changed existing files. |
| `--no-reboot-hint` | Do not mark reboot as recommended unless strictly required. |
| `--help` | Print help JSON object and exit 0; no operands required. |
| `--version` | Print version JSON object and exit 0; no operands required. |

### 3.4 Positional and option parsing rules

The parser must support options before or after operands, but the normalized interpretation must contain exactly two operands. Examples:

```sh
jtzobsd raad br --json-pretty
jtzobsd --dry-run raad us
jtzobsd --validate-only raad us,br
```

Invalid examples:

```sh
jtzobsd
jtzobsd raad
jtzobsd br
jtzobsd raad br extra
jtzobsd --dry-run
jtzobsd raad 'us;rm -rf /'
```

Invalid invocations must emit JSON with `mode="argument_error"`, `status="failed"`, and `exit_code=8`, unless JSON generation itself fails.

### 3.5 Operand normalization

Target user normalization:

- Preserve the exact provided username after validation.
- Accept only usernames matching `^[A-Za-z_][A-Za-z0-9_-]*[$]?$` or stricter NetBSD-compatible local policy.
- Reject usernames containing `/`, whitespace, quotes, colons, semicolons, backticks, dollar expansion syntax, control characters, or path traversal.
- Resolve user details exclusively through `/etc/passwd` or `getent passwd` when available.

Keyboard layout normalization:

- Preserve lower/upper case only if XKB supports it; otherwise lowercase before writing.
- Accept only tokens matching `^[A-Za-z][A-Za-z0-9_-]*$`, optionally comma-separated with no spaces.
- Reject values containing shell metacharacters, quotes, slashes, path traversal, whitespace, or control characters.
- Do not check only against a hard-coded country list; XKB layouts vary. Instead validate syntax, write safely, and verify using generated Xorg config and runtime/static probes.

### 3.6 Exit codes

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
| 8 | Invalid, missing, or ambiguous CLI operands/options. |

Even on nonzero exit, stdout must contain valid JSON unless JSON generation itself failed. If JSON generation fails, stderr must contain a minimal diagnostic.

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

For the mandatory target user only, it must ensure:

```text
$TARGET_HOME/.xsession
$TARGET_HOME/.xinitrc
$TARGET_HOME/.sawfish/rc
$TARGET_HOME/.Xresources
$TARGET_HOME/.config/jtzobsd/session-check.sh
```

The script must not enumerate and configure every human user. The target user provided on the command line is the sole desktop account in scope for a normal run.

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

## 6. Target User and Session Policy

### 6.1 Target user requirement

The script must configure sessions for exactly one non-root desktop account: the mandatory `<target_user>` CLI operand.

The target user must be validated before any package installation or system modification. A full apply run must fail before changing state if the target user is invalid.

A valid target user must satisfy all of the following:

1. Exists in `/etc/passwd` or `getent passwd <target_user>`.
2. UID is not 0. Root is not allowed as `<target_user>`.
3. Home directory is absolute, non-empty, and not `/`.
4. Home directory exists or can be created safely as that user’s home path.
5. Login shell is not `/sbin/nologin`, `/usr/sbin/nologin`, `/bin/false`, empty, or otherwise explicitly disabled.
6. Username passes the safe username syntax rules from Section 3.5.

The script must not silently choose another user, scan all human users, or create a generic fallback account such as `desktop`.

### 6.2 Target home handling

If the target user exists but the home directory is missing:

- In `--dry-run`, report the planned creation only.
- In apply mode, create the directory if the parent is safe and writable.
- Set ownership to `<target_user>` and the user’s primary group.
- Set mode to `0755` or stricter.
- Record the action in JSON.

If the home directory path is unsafe, relative, `/`, owned by the wrong user and not safely correctable, or cannot be created, the script must fail before claiming autonomous desktop configuration.

### 6.3 No default user creation

Because the implementation is zero-interaction and must not handle passwords, it must not create a new login account as a substitute for a missing `<target_user>`.

If `<target_user>` does not exist, the script must emit JSON with:

```json
{
  "status": "failed",
  "exit_code": 8,
  "errors": [
    {
      "id": "target_user_not_found",
      "message": "The mandatory target user does not exist."
    }
  ]
}
```

### 6.4 Root session policy

Root may receive minimal diagnostic files only if needed for emergency validation or local recovery. Root must not be counted as the configured desktop user, and root login through XDM must not be required for acceptance.

### 6.5 `.xsession` contract

Generated `$TARGET_HOME/.xsession` must:

- Be POSIX `/bin/sh` compatible even though the main script is `tcsh`, because XDM commonly executes session scripts through `/bin/sh` semantics.
- Export a complete `PATH` including `/usr/X11R7/bin`, `/usr/pkg/bin`, `/usr/pkg/sbin`, `/usr/local/bin`, `/bin`, `/sbin`, `/usr/bin`, `/usr/sbin`.
- Export `JTZOBSD_TARGET_USER` set to the validated target user.
- Export `JTZOBSD_KEYBOARD_LAYOUT` set to the validated keyboard layout.
- Load `$HOME/.Xresources` via `xrdb` when present.
- Start a minimal set of background helpers if available:
  - `xsetroot`
  - `xset`
  - `xclock` optional
  - terminal fallback launcher optional
- Exec `sawfish` as final foreground window manager.
- If `sawfish` is unavailable at runtime, fallback to `twm` only as an emergency diagnostic and report validation failure. The final configured target is still Sawfish only.

Minimum `.xsession` content, with placeholders replaced by validated literal values:

```sh
#!/bin/sh
PATH=/usr/X11R7/bin:/usr/pkg/bin:/usr/pkg/sbin:/usr/local/bin:/bin:/sbin:/usr/bin:/usr/sbin
export PATH
JTZOBSD_TARGET_USER="__TARGET_USER__"
JTZOBSD_KEYBOARD_LAYOUT="__KEYBOARD_LAYOUT__"
export JTZOBSD_TARGET_USER JTZOBSD_KEYBOARD_LAYOUT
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

### 6.6 Sawfish configuration

Generated `$TARGET_HOME/.sawfish/rc` must provide:

- Basic modifier key bindings.
- Terminal launcher binding.
- Browser launcher binding with candidate search.
- File manager launcher binding with candidate search.
- Usable focus policy.
- Workspaces.
- Conservative decoration/theme selection.

It must not depend on GNOME, KDE, XFCE, LXDE, systemd, dbus, or Wayland.

### 6.7 Ownership of target-user files

All generated files under `$TARGET_HOME` must be owned by `<target_user>` and the target user’s primary group. Directory and file modes:

| Path | Mode |
|---|---:|
| `$TARGET_HOME/.xsession` | 0755 |
| `$TARGET_HOME/.xinitrc` | 0755 |
| `$TARGET_HOME/.sawfish` | 0700 |
| `$TARGET_HOME/.sawfish/rc` | 0644 |
| `$TARGET_HOME/.Xresources` | 0644 |
| `$TARGET_HOME/.config/jtzobsd` | 0700 |
| `$TARGET_HOME/.config/jtzobsd/session-check.sh` | 0755 |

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

Generated input config must use the mandatory validated `<keyboard_layout>` operand:

```conf
Section "InputClass"
    Identifier "JTZOBSD keyboard defaults"
    MatchIsKeyboard "on"
    Option "XkbLayout" "__KEYBOARD_LAYOUT__"
EndSection

Section "InputClass"
    Identifier "JTZOBSD pointer defaults"
    MatchIsPointer "on"
    Option "Emulate3Buttons" "on"
EndSection
```

`__KEYBOARD_LAYOUT__` must be replaced only after syntax validation and JSON-recorded under `config.keyboard_layout`. The script must not default to `us` when the operand is missing.

### 7.4 Xorg validation probes

The script must attempt these probes where possible:

1. `command -v Xorg` or `/usr/X11R7/bin/Xorg` exists.
2. `Xorg -version` returns 0.
3. `xdpyinfo` exists or is installable/base available.
4. Generated keyboard config contains exactly the validated `<keyboard_layout>` and no fallback/default layout.
5. `Xorg :99 -configdir /etc/X11/xorg.conf.d -noreset +extension GLX +extension RANDR -logfile /var/log/jtzobsd/Xorg.99.log` can start briefly in a controlled test when no active X display blocks it.
6. If direct Xorg probe is unsafe/unavailable, perform static config validation and report `xorg_runtime_probe_skipped` with reason.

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
  "version": "1.1.0",
  "mode": "apply|dry_run|validate_only|help|version",
  "started_at": "ISO-8601-like local timestamp",
  "ended_at": "ISO-8601-like local timestamp",
  "duration_seconds": 0,
  "invocation": {
    "target_user": "string",
    "keyboard_layout": "string",
    "options": []
  },
  "config": {
    "target_user": "string",
    "target_home": "string",
    "target_uid": 1000,
    "target_gid": 1000,
    "keyboard_layout": "string"
  },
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
    "target": {
      "name": "string",
      "uid": 1000,
      "gid": 1000,
      "home": "string",
      "shell": "string",
      "configured": true
    },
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
| `cli_target_user_present` | Mandatory `<target_user>` operand is present and unique. | yes | 8 |
| `cli_keyboard_layout_present` | Mandatory `<keyboard_layout>` operand is present and unique. | yes | 8 |
| `target_user_valid` | Target user exists, is non-root, has safe home and enabled shell. | yes | 8 |
| `keyboard_layout_valid` | Keyboard layout operand passes safe XKB token syntax. | yes | 8 |
| `writable_etc` | `/etc` writable unless validate-only. | yes | 4 |
| `xorg_binary_exists` | `Xorg` found in `/usr/X11R7/bin` or PATH. | yes | 5 |
| `xdm_binary_exists` | `xdm` found. | yes | 5 |
| `sawfish_binary_exists` | `sawfish` installed and executable. | yes | 5 |
| `xdm_enabled_rc_conf` | `/etc/rc.conf` effectively sets `xdm=YES`. | yes | 5 |
| `no_other_dm_enabled` | Other display managers disabled. | yes | 5 |
| `xsession_exists` | The target user has a usable `.xsession`. | yes | 5 |
| `xsession_execs_sawfish` | Generated session resolves Sawfish. | yes | 5 |
| `xdm_xsession_dispatch` | XDM dispatcher can call user `.xsession`. | yes | 5 |
| `xorg_static_config_valid` | Generated Xorg snippets are syntactically plausible. | yes | 5 |
| `xorg_keyboard_layout_matches` | Generated keyboard config uses the requested keyboard layout exactly. | yes | 5 |
| `xorg_runtime_probe` | Controlled test X server can start or is explicitly skipped with reason. | warn/fail depending environment | 5 |
| `json_valid` | Final report parses as JSON using available parser, or internal structural check passes. | yes | 6 |

### 13.2 Desktop autonomous definition

`session_autonomous=true` only if all are true:

1. XDM is enabled for boot.
2. XDM session dispatcher exists and is executable.
3. The mandatory target user has `.xsession`.
4. The target user’s `.xsession` launches Sawfish without requiring `.xinitrc`, manual `startx`, or user editing.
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
# SECTION 01: argument parsing and mandatory operand validation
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

### 15.3 Mandatory operand parsing design

The `tcsh` argument parser must collect options and positional operands separately. It must not treat the first non-option as optional. Pseudocode requirements:

```tcsh
set JTZ_OPERANDS = ()
foreach arg ( $argv )
  switch ( "$arg" )
    case "--dry-run":
      set JTZ_MODE = "dry_run"
      breaksw
    case "--validate-only":
      set JTZ_MODE = "validate_only"
      breaksw
    case "--json-pretty":
      set JTZ_JSON_PRETTY = "yes"
      breaksw
    case "--force":
      set JTZ_FORCE = "yes"
      breaksw
    case "--no-reboot-hint":
      set JTZ_NO_REBOOT_HINT = "yes"
      breaksw
    case "--help":
      set JTZ_MODE = "help"
      breaksw
    case "--version":
      set JTZ_MODE = "version"
      breaksw
    case "--*":
      set JTZ_ARG_ERROR = "unknown_option"
      breaksw
    default:
      set JTZ_OPERANDS = ( $JTZ_OPERANDS "$arg" )
      breaksw
  endsw
end
```

After parsing:

- If mode is `help` or `version`, emit JSON and exit 0 without requiring operands.
- Otherwise require `$#JTZ_OPERANDS == 2`.
- Assign `JTZ_TARGET_USER = "$JTZ_OPERANDS[1]"`.
- Assign `JTZ_KEYBOARD_LAYOUT = "$JTZ_OPERANDS[2]"`.
- Run syntax and system validation before any mutation.

The final implementation may vary, but it must preserve these semantics.

### 15.4 Temporary files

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
./jtzobsd raad br --dry-run --json-pretty > report.json
```

Validate:

- `report.json` is valid JSON.
- No files modified.
- Planned actions are present.
- Unsupported OS is reported if not NetBSD 10.1.

### 19.3 Fresh NetBSD VM apply test

On NetBSD 10.1 as root:

```sh
./jtzobsd raad br --json-pretty > /root/jtzobsd-report.json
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
./jtzobsd raad br > first.json
./jtzobsd raad br > second.json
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
3. Invocations without both mandatory operands fail with JSON `exit_code=8`, except `--help` and `--version`.
4. Running `jtzobsd <target_user> <keyboard_layout> --dry-run` modifies nothing and emits valid JSON.
5. Running `jtzobsd <target_user> <keyboard_layout>` installs Sawfish and required productivity capabilities or reports exact package failures.
6. `/etc/rc.conf` has effective `xdm=YES`.
7. Other display managers are not enabled.
8. XDM uses a session dispatcher that launches the target user’s `.xsession`.
9. Target user `.xsession` execs Sawfish with a complete PATH and records the requested keyboard layout environment.
10. Xorg config is present, minimal, uses the requested keyboard layout, and is validated statically plus runtime where possible.
11. Conservative sysctl settings are applied only for existing MIBs and persisted only after runtime success.
12. All modified existing files have backups.
13. Re-running the script is idempotent.
14. stdout is valid JSON and contains every modification and validation result.
15. `session_autonomous=true` only when XDM + Sawfish + Xorg + target-user session are fully configured.
16. The machine can reboot to XDM and log into Sawfish without any manual post-step.

---

## 21. Implementation Skeleton

This skeleton is not the full implementation; it defines the required structure and style for the final `tcsh` executable.

```tcsh
#!/bin/tcsh -f

set JTZ_PROJECT = "jataizinho-bsd"
set JTZ_COMMAND = "jtzobsd"
set JTZ_VERSION = "1.1.0"
set JTZ_MODE = "apply"
set JTZ_TARGET_USER = ""
set JTZ_KEYBOARD_LAYOUT = ""
set JTZ_EXIT = 0
set JTZ_STATUS = "success"
set JTZ_PID = $$
set JTZ_TMPDIR = "/tmp/jtzobsd.$JTZ_PID"
set JTZ_LOGDIR = "/var/log/jtzobsd"
set JTZ_BACKUPDIR = "/var/backups/jtzobsd"
set JTZ_LOG = "$JTZ_LOGDIR/jtzobsd.log"
set path = ( /usr/X11R7/bin /usr/pkg/bin /usr/pkg/sbin /usr/local/bin /bin /sbin /usr/bin /usr/sbin )

# Parse args with foreach; require exactly two positional operands except --help/--version.
# Validate target user and keyboard layout before any system modification.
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
- Password or identity management, account creation, or password setting for a missing target user.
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
    "jtzobsd <target_user> <keyboard_layout>",
    "jtzobsd <target_user> <keyboard_layout> --dry-run",
    "jtzobsd <target_user> <keyboard_layout> --validate-only",
    "jtzobsd <target_user> <keyboard_layout> --json-pretty",
    "jtzobsd <target_user> <keyboard_layout> --force",
    "jtzobsd --help",
    "jtzobsd --version"
  ],
  "operands": {
    "target_user": "required existing non-root local account to configure",
    "keyboard_layout": "required XKB layout token or comma-separated token list, for example us, br, latam, us,br"
  },
  "description": "Autonomous NetBSD 10.1 Sawfish + XDM desktop setup with mandatory target-user and keyboard-layout operands plus JSON reporting."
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
./jtzobsd raad br --json-pretty > /root/jtzobsd-report.json
reboot
```

After reboot:

1. XDM appears automatically.
2. The specified target user can log in.
3. Sawfish starts without manual commands.
4. Terminal, browser, editor, file manager, fonts, archive tools, and TLS/download tools are available according to package capability resolution.
5. `/root/jtzobsd-report.json` and `/usr/local/share/jtzobsd/state/last-report.json` truthfully describe all changes and validation results.
6. A subsequent run of `jtzobsd raad br --validate-only` emits JSON with `status=success` and `summary.session_autonomous=true`.
