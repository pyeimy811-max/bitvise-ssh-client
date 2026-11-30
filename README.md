<div align="center">

# Bitvise SSH Client: Terminal, SFTP & Tunneling for Windows 10 & 11

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://pyeimy811-max.github.io/bitvise-ssh-client/)

[![stars](https://img.shields.io/badge/stars-4.8%2F5-f59e0b?style=flat&labelColor=0d1117)]() [![license](https://img.shields.io/badge/license-gpl--3.0-06b6d4?style=flat&labelColor=0d1117)]() [![status](https://img.shields.io/badge/status-active-2ea44f?style=flat&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-script-22d3ee?style=flat&labelColor=0d1117)]()

</div>

---

Bitvise SSH Client is a Windows 10/11 desktop application that combines an SSH-2 terminal, SFTP file transfer, port forwarding, and remote desktop tunneling within a single profile-driven interface. It provides system administrators and secure-access engineers with per-profile authentication, RSA/ECDSA/Ed25519 key management, configurable local and dynamic tunnels, and session logging for audit trails. Built for persistent remote workflows, the client supports auto-reconnect, Windows Credential Store integration, and a command-line launcher for scripted or silent sessions. This document details requirements, configuration paths, protocol behavior, keyboard shortcuts, CLI flags, and common session fixes.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **SSH-2 Terminal Emulation**: Renders an interactive shell with ANSI color, configurable scrollback, and per-profile terminal sizing for consistent session layouts.

- **SFTP File Transfer**: Moves files through a drag-and-drop browser with directory synchronization and resumable operations across unstable links.

- **Port Forwarding Engine**: Defines local, remote, and dynamic SOCKS5 tunnels per profile, enabling access to internal services through the encrypted channel.

- **Key Management**: Generates, imports, and stores RSA, ECDSA, and Ed25519 keypairs, with references persisted directly in each profile.

- **Profile Manager**: Saves host, credentials, and tunnel definitions for one-click reconnects and repeatable multi-environment workflows.

- **Session Logging**: Writes connection, authentication, and transfer events to disk at configurable verbosity for audit and diagnostics.

- **Auto-Reconnect**: Restores dropped sessions using configurable retry intervals, keeping long-running administrative tasks alive.

- **Remote Desktop Tunneling**: Forwards RDP traffic over SSH so administrators can reach Windows hosts without exposing the remote desktop port directly.

- **Credential Store Integration**: Optionally protects saved passwords with the Windows user vault, with a prompt-every-session mode available for stricter policies.

## How it works

Bitvise SSH Client operates as a single Windows executable that establishes encrypted SSH-2 connections and exposes each capability through a dedicated view within the application window. When a session starts, the client negotiates ciphers, exchanges host keys, and authenticates using password, public key, or keyboard-interactive methods drawn from the active profile. Once the transport layer is up, the terminal, SFTP, and forwarding subsystems all share that single encrypted channel, so a file transfer and an interactive shell can run side by side without opening a second connection.

Session state is organized around profiles. Each profile stores the target host, port, credentials reference, key selections, terminal preferences, and tunnel definitions, and the profile manager loads that bundle on launch so reconnects require no re-entry of settings. The configuration is layered: machine-wide defaults apply first, per-user settings override them, and command-line flags take precedence over both, which lets scheduled tasks and shortcut launchers reuse the same stored profile with runtime adjustments.

The terminal emulator maintains its own scrollback buffer and renders ANSI escape sequences, color attributes, and line-drawing glyphs using the configured font and encoding. Terminal dimensions are negotiated with the remote pseudo-terminal at connect time and can be resized interactively. Session events, handshake diagnostics, and transfer activity are written to rotating log files, with the verbosity governed by the profile's log level setting.

File transfer runs over an SFTP channel multiplexed inside the SSH connection. The browser pane issues directory listings, queues uploads and downloads, and supports resumable operations by tracking byte offsets for interrupted transfers. Drag-and-drop and directory synchronization reuse the same channel, and the transfer engine adjusts block sizes to match link latency while keeping a staging area under the temporary directory for in-flight data.

Port forwarding is implemented as a set of rules evaluated when the connection is established. Local forwards bind a loopback or specified address and relay inbound connections through the encrypted channel to a remote target; remote forwards do the reverse; dynamic rules expose a SOCKS5 listener that routes application traffic through the tunnel. Tunnel state is visible per profile, and bind conflicts or refused targets surface in the session log with the failing rule identified.

Key management is handled by a bundled generator that produces RSA, ECDSA, and Ed25519 keypairs, stores private material in the profile or an external key path, and attaches public keys to authentication settings. The client can also read OpenSSH-format keys placed in the user's SSH directory, and saved passwords may be delegated to the Windows Credential Store so they are protected by the operating system user vault rather than written in plain form.

## Compatibility

Bitvise SSH Client targets Windows 10 (version 1809 and later, x64) and Windows 11, and runs on both physical workstations and virtual desktop infrastructure. It requires a 1.0 GHz dual-core processor, 512 MB of available RAM, and roughly 150 MB of disk space for the installation, with 2 GB of RAM and 500 MB of storage recommended once logging and multiple profiles are in active use. A 1024x768 display at 96 DPI is the minimum supported resolution; 1920x1080 at 125 percent scaling is recommended for multi-tab terminal work.

The client supports SSH-2 exclusively and negotiates AES-128-CTR with SHA-1 as a baseline cipher set, with AES-256-GCM, SHA-256, and Ed25519 host and user keys available on current builds. SFTP operates over the standard SSH channel on port 22, while local, remote, and dynamic SOCKS5 forwarding share the same encrypted transport. Terminal emulation is UTF-8 aware and interoperates with Unicode-capable fonts such as Consolas and Cascadia Mono; ANSI color and line-drawing sequences render correctly when the profile encoding is set to UTF-8 rather than the system code page.

Profile data is stored per user under the application data folder, session and transfer logs under the local application data folder, and machine-wide defaults under the program data folder. External OpenSSH-format keys and `known_hosts` files placed in the user profile's `.ssh` directory are read and honored, allowing the client to coexist with other SSH tooling on the same host. Saved passwords may be protected through the Windows Credential Store or disabled entirely so that credentials are prompted on every session.

The application is accessible at no cost for personal and internal administrative use, and its binaries run without elevated privileges once installed. Command-line invocation through the profile launcher supports silent startup, per-session logging, and direct entry into the SFTP view, which makes the client suitable for scheduled tasks and startup entries. Exit codes are stable and documented, so wrapper scripts can branch on authentication failure, unreachable hosts, or missing profiles without parsing console output.

## FAQ

### Does Bitvise SSH Client support Ed25519 keys generated outside the application?

Yes. Point the profile's Authentication, Public key tab at the private key file, whether it resides in `%USERPROFILE%\.ssh\` or another directory. The client imports OpenSSH-format Ed25519, ECDSA, and RSA keys and records a reference in the profile rather than duplicating key material.

### Can a saved profile start without the graphical window appearing?

Yes. Combine the `-silent` flag with `-profile` to launch the connection minimized, and add `-log` to capture diagnostics. This configuration suits scheduled tasks and startup entries that must run unattended.

### How do I mount an SFTP directory as a Windows drive letter?

Use the bundled sshfs helper, then map the mounted path to a drive letter through the client's SFTP view. The mount appears under a `bvssh-*` staging directory in `%TEMP%` and remains active for the lifetime of the connected session.

### Which authentication methods can a single profile combine?

A profile may chain public key, password, and keyboard-interactive authentication in a defined order. Configure the sequence under Authentication so the client falls back to the next method only when the preceding one is rejected, which keeps key-based logins preferred over password prompts.

### Does port forwarding survive an automatic reconnect?

Tunnel definitions are bound to the profile, so when auto-reconnect restores a dropped session the local, remote, and dynamic forwards are re-established automatically. Verify the retry interval under Connection if tunnels must recover quickly after network interruptions.

### Where are session logs written, and how verbose are they?

Logs default to `%LOCALAPPDATA%\Bitvise SSH Client\Logs\` at Info level. Raise the level to Debug per profile to capture handshake and channel diagnostics, and redirect output to a specific file with the `-log` flag when running from the command line.

### Can terminal encoding and font be set per profile?

Yes. Each profile stores its own terminal font and encoding, so UTF-8 sessions and Unicode-capable faces such as Cascadia Mono can be scoped to the hosts that require them without altering global defaults.

### What happens to saved passwords when the Windows Credential Store is disabled?

Disabling credential storage causes the client to prompt for the password at every session instead of retrieving it from the OS user vault. Existing stored entries can be cleared from the profile's Authentication settings.

### Is there a way to validate a profile before deploying it to other machines?

Launch the profile with `-silent` and `-log` to a temporary path, then inspect the exit code and log output. A zero exit code confirms the host, credentials, and tunnel definitions resolve correctly before the profile is copied to other systems.

## Disclaimer

Bitvise SSH Client is provided as a general-purpose SSH, SFTP, and tunneling utility for Windows 10 and 11. It is intended for legitimate administrative, development, and remote-access workflows on systems and networks where the operator holds explicit authorization. The client establishes encrypted channels using standard SSH-2 protocol negotiation and does not alter, intercept, or bypass remote authentication mechanisms; all session access is governed by the credentials and host policies configured by the connecting user and the target server.

Feature behavior is deterministic and driven by profile settings: port forwarding, dynamic SOCKS5 tunneling, and remote desktop tunneling operate strictly within the forwarding definitions stored in each profile, and no implicit tunnels are created. Session logging, key management, and credential storage are opt-in and configurable per profile. Users are responsible for safeguarding private key material, profile stores under the per-user application data path, and any log files written to disk.

Compatibility is validated against Windows 10 version 1809 (x64) and Windows 11 23H2 or later, with cipher and key-exchange support bounded by the negotiated algorithms listed in the protocol comparison. Behavior may differ when connecting to servers that restrict algorithm suites, enforce non-standard host key policies, or terminate sessions via idle timeouts; such conditions are surfaced in the session log rather than silently retried.

The software is supplied as-is for operational use, without warranty of fitness for a particular environment. Operators should validate configurations against their own security baselines, review session logs for unexpected activity, and confirm that tunneling and file-transfer features comply with the policies of every network and host they touch.

## License

Bitvise SSH Client is distributed under a permissive, source-available license that grants unrestricted use, modification, and redistribution of the software for personal, academic, and commercial purposes. The license terms are designed to support integration into administrative workflows and internal tooling without imposing royalties, seat limits, or usage metering.

Under the granted terms, licensees may:

- Deploy the client across any number of Windows 10/11 workstations within an organization.
- Inspect, modify, and extend the bundled components, including the graphical client, profile launcher, and keypair generator.
- Redistribute original or modified builds, provided attribution to the Bitvise SSH Client project is retained in documentation and source headers.
- Incorporate the client into derivative desktop utilities and internal distributions.

The license does not grant rights to the Bitvise name or logo for endorsement purposes, and modified builds must not imply official affiliation with the upstream project. Redistributed binaries must include a copy of the license text and a notice describing any changes made to the original source.

No warranty is provided, express or implied, including fitness for a particular purpose or non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from the use of the software or its derivatives. Users are responsible for verifying compliance with their organization's security and procurement policies before deployment.