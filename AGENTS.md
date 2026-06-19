# Project Instructions

## Default Target Host

This project is about working on the remote KylinOS host.

- Treat `solitude@192.168.25.129` as the default machine for system inspection, troubleshooting, package/service operations, log analysis, and command execution.
- Do not assume ordinary shell commands run on the remote host automatically. Prefix remote commands with SSH, for example:

```powershell
ssh solitude@192.168.25.129 "whoami; hostname; pwd"
```

- The local Windows workspace is only for notes, generated documents, diagrams, and other local artifacts unless the user explicitly asks to operate locally.
- Do not install Codex on the remote host. Use SSH from this local machine to operate on the remote host.
- If a task could affect the remote system state, first inspect the current state and then make the smallest necessary change.
- Never request or store the remote user's password. Use the configured SSH key.

## Passwordless Power Commands

The remote host has been configured and verified to allow `solitude` to run these power-management commands without an interactive sudo password prompt:

```text
/usr/bin/systemctl reboot
/usr/bin/systemctl poweroff
/usr/bin/systemctl suspend
/usr/sbin/reboot
/usr/sbin/poweroff
/usr/sbin/shutdown
```

Use `sudo -n` for these commands so failures return immediately instead of waiting for password input. For reboot and poweroff, use the exact commands below. Do not probe or try alternate reboot or poweroff commands first.

```powershell
ssh solitude@192.168.25.129 "sudo -n /usr/sbin/reboot"
ssh solitude@192.168.25.129 "sudo -n /usr/sbin/poweroff"
ssh solitude@192.168.25.129 "sudo -n /usr/bin/systemctl suspend"
```

Hard rules for future sessions:

- To reboot, use exactly: `ssh solitude@192.168.25.129 "sudo -n /usr/sbin/reboot"`
- To power off, use exactly: `ssh solitude@192.168.25.129 "sudo -n /usr/sbin/poweroff"`
- To suspend, use exactly: `ssh solitude@192.168.25.129 "sudo -n /usr/bin/systemctl suspend"`
- Do not use `systemctl reboot --dry-run` or `systemctl poweroff --dry-run` as verification. Dry-run does not prove that a real reboot or poweroff command worked.
- Do not test reboot or poweroff by trying multiple real commands. If the exact command fails, report the failure and inspect `sudo -n -l` before attempting another path.
- For non-destructive verification, use `sudo -n -l /usr/sbin/reboot`, `sudo -n -l /usr/sbin/poweroff`, or `sudo -n -l /usr/bin/systemctl suspend`.

Do not assume the host can be powered on through SSH after it has been shut down. Power-on requires a separate mechanism such as Wake-on-LAN, hypervisor control, or physical access.
