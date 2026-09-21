# Warden wiki

Warden is a menu-driven TUI for managing Network-Bound Disk Encryption
(NBDE) — Tang, Clevis, TPM2, and ZFS — on Ubuntu Server hosts.

- [[NBDE Explained]] — how crypttab, fstab, and the late-boot unlocker
  actually fit together, written for future reference rather than
  assuming prior NBDE knowledge.
- [[Troubleshooting FAQ]]
- [[Lessons Learned]] — the real incidents and upstream gotchas that
  shaped Warden's safety design, and what each one changed.

See the [repository README](https://github.com/warden-project/warden#readme)
for the full feature list, safety model, and philosophy behind the
project.

## Status

All fourteen menu items are implemented and real-hardware validated —
not just unit-tested against loop devices:

- **Install & configure** — Tang, Clevis, TPM2 support, ZFS, and
  Tailscale, each offered as an independent optional component.
- **Enrol & unlock secondary drives** — new or existing LUKS devices,
  Tang (including over Tailscale), TPM2, or Shamir's Secret Sharing
  across several servers, with a guided setup wizard and an enrolment
  wizard for drives that already exist.
- **Root-drive unlock** — the same automatic unlock for the machine's
  *own* root filesystem, not just secondary drives, via TPM2 and/or a
  LAN-only Tang server, with its own recovery kit generated before any
  change is made.
- **ZFS pool support** — a LUKS-encrypted device can hold a single-disk
  ZFS pool instead of a plain filesystem, auto-imported and mounted on
  unlock with no `/etc/fstab` entry needed.
- **Ongoing lifecycle** — a status dashboard, add/remove/rotate a
  binding, LUKS header backup, Tang server key rotation, uninstall, and
  a structurally separate Danger Zone for cryptographic erase.
- **Health check** — one pass/fail pass across everything above,
  interactively (menu 14) or non-interactively (`warden check`,
  cron-friendly: exits non-zero if anything needs attention).

Menus 4, 5, and 11 route through the same destructive-confirmation
guard (lsblk display, root/boot/efi refusal with a typed override, then
a typed `<ACTION> <fragment>` confirmation bound to the exact device on
screen) — 11 additionally wraps the whole flow in the Danger Zone's
distinct visual banner, and is the single most irreversible action in
the tool. Menu 8's rotate action uses the same bind-verify-then-unbind
sequencing so a binding is never replaced with an unproven one; menu
12's device-unbind action shares that same hard non-Clevis-slot gate,
so neither can touch a bare passphrase or keyfile slot. Menu 12 shares
no code path with menu 11 at all — checked directly, not just assumed
— so uninstalling can never reach the erase flow. Menu 13 (root-drive
unlock) is structurally separate again, for the same reason: menu 8's
device list deliberately excludes root, so root can never be reached
from the general enrolment/binding menus by accident.

## Scope

Ubuntu Server hosts only. A Tang server running elsewhere (e.g. as a
Docker container on a separate NAS) is managed through that platform's
own tooling and is out of scope — where an Ubuntu host runs Tang
itself as a native systemd service, that *is* in scope.
