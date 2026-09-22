# Troubleshooting / FAQ

This page grows alongside the feature set. Covers every menu item —
install through Danger Zone and uninstall/revert — plus Phase 0's
scaffolding.

## "warden: must be run as root"

Warden requires root up front rather than elevating per command, so
that privilege is a single, visible, consciously-granted precondition
rather than a series of `sudo` prompts scattered through a wizard. Run
it with `sudo bin/warden`.

## Where's the session log?

`/var/log/warden/warden-<timestamp>-<pid>.log`, one per run. It records
every command considered (including ones skipped in dry-run mode), its
output, and any file diffs from crypttab/fstab edits.

## Where are file backups kept?

`/var/backups/warden/`, timestamped per file per edit. Nothing is ever
edited in place without one being taken first.

## The status dashboard says a Tang server is "unreachable" but I can `curl` it fine manually

Check you're testing the exact same URL Warden is: the dashboard tests
the URL(s) actually embedded in existing Clevis bindings, read from
`clevis luks list`, not a separately-configured list (menu 3, which
builds that list, doesn't exist yet). If a binding was made with a
Tailscale address and you're testing from a machine that isn't on the
tailnet, that's the expected result, not a bug.

## The status dashboard shows "Clevis bindings: (clevis not installed)"

That's the literal state — no packages are auto-inferred as installed.
This exact class of "assumed it was there" gap is why `clevis-systemd`
being missed was a real incident; see [[Lessons Learned]].

## The binding wizard says an address "might be Tailscale" and asks me to confirm

That happens when the `tailscale` CLI isn't available on this host to
check automatically, and the address you entered falls in
`100.64.0.0/10` — the CGNAT range Tailscale uses. It's flagged as a
guess deliberately: that range isn't exclusively Tailscale's, so
Warden asks rather than assuming.

## Why does menu 3 default the SSS threshold to "any 1 pin" instead of "all required"?

Availability usually matters more than strictness for boot-time
unlock — you generally want the drive to unlock if *any* trusted path
works, not to fail because one of several redundant paths is down. The
one exception the wizard calls out explicitly is when one of the pins
is this host's own local Tang server: see [[NBDE Explained]] for why
that specific combination is worth reconsidering.

## Where does menu 3 save its trust configuration?

`/etc/warden/tang-bindings.json`, with the previous version backed up
before each overwrite, same as every other file Warden edits.

## Why do I have to type "FORMAT `<8 characters>`" instead of just confirming yes/no?

The 8 characters are read directly off the device identifier shown on
screen at that exact moment (a UUID fragment, or the device path for a
brand-new blank device). A fixed word or a y/n answer can be given from
habit without re-checking the target; this can only be typed correctly
by actually reading what's currently on screen. See [[Lessons
Learned]] for the near-miss this specifically guards against.

## My device didn't show up in the LUKS enrolment wizard's list

Two possible reasons: it's already in `/etc/crypttab` (check the status
dashboard, menu 8), or it's been excluded because it is or backs this
system's root filesystem, `/boot`, or `/boot/efi`. The second case is
deliberate, not an oversight: root's own device is handled by a
structurally separate menu (13, Root-drive unlock), never reachable
from the general enrolment wizard, on purpose — see that menu's own
usage doc.

## The bind succeeded but the test-unlock failed — is the device broken?

No. The Clevis binding was added to the LUKS header, but the wizard's
own test-unlock (into a throwaway mapper name, cleaned up immediately)
didn't succeed — usually a Tang reachability problem, not device
corruption. Check the Tang server status on the dashboard (menu 8) and
the session log before rebooting anything relying on this binding.

## Is there a CI pipeline?

No, by design. `shellcheck` and the full `bats tests/bats/` run are
both run locally before every push, as a hard discipline rather than
an automated gate. An earlier CI setup ran `shellcheck` only, on a
shared, non-ephemeral runner — never the full bats suite, since that
installs `tang`/`clevis`/`clevis-luks` and runs real
`cryptsetup`/`losetup`, a different risk profile than the
disposable-sandbox/VM testing this project is otherwise built around.
That was removed rather than kept partial; run `bats tests/bats/` as
root locally, or on a dedicated disposable test VM, to exercise the
root-gated tests for real.

## Can menu 10 accidentally remove my recovery passphrase or a keyfile slot?

No — by construction, not just by convention. The Remove and Rotate
actions only ever operate on slots that `clevis luks list` reports,
and a bare LUKS passphrase or keyfile slot has no Clevis token, so it
never appears in that list in the first place. On top of that, Warden
independently re-checks the target slot against `cryptsetup
luksDump`'s own token metadata — a second, separate source — before
ever running `clevis luks unbind`, and refuses outright if that slot
isn't Clevis-managed. Both checks would have to fail at once for a
non-Clevis slot to be touched.

## Menu 10's "rotate" option didn't remove the old binding

That's by design if the new binding's test-unlock failed. Rotation
only offers to remove the old slot(s) once the new one has proven it
actually works — if verification fails, the old binding is left
completely alone so the device isn't left worse off than before you
started. Check Tang reachability and the session log, fix the
underlying issue, and try again.

## Menu 12 says it can't find the Tang key rotation helper

Warden looks for upstream Tang's bundled `tangd-rotate-keys` script at
a couple of conventional paths (`/usr/libexec/`, `/usr/lib/tangd/`)
and falls back to a `PATH` lookup. Confirmed on real hardware
(Ubuntu 24.04): this script *is* shipped, but by the `tang-common`
package (a dependency of `tang`), not by `tang` itself — checking
`dpkg -L tang` alone won't show it. If your install genuinely doesn't
have it anywhere, set `WARDEN_TANGD_ROTATE_KEYS_CANDIDATES` (space
separated paths); if it's missing everywhere, Warden falls back to
reimplementing the same manual procedure from `man tang`'s KEY
ROTATION section directly (see [[Lessons Learned]]), rather than
refusing outright.

## Menu 12 rotated keys in the wrong directory

Confirmed on real hardware: Ubuntu's `tangd@.service` actually uses
`/var/lib/tang` as its key database directory, not `/var/db/tang` —
the path upstream's own documentation examples use. Warden's default
now matches the real path; override with `WARDEN_TANG_DB_DIR` if a
given host differs.

## Why is the Danger Zone's erase confirmation still just an 8-character fragment, not the full UUID?

This was discussed explicitly during design: a full 36-character UUID
is long enough that people tend to paste it from the screen without
re-reading it, which defeats the point. An 8-character fragment read
directly off the device identifier shown at that exact moment achieves
the same goal (can't be given from memory or habit for the wrong
device) without being onerous enough to invite blind copy-paste. The
root/boot/efi override step — a distinct, rarer situation — still uses
the full identifier, since overriding a safety refusal is meant to be
a deliberately harder bar than a normal destructive confirmation.

## Is there any way to accidentally reach the Danger Zone from Uninstall, or vice versa?

No. This was checked directly rather than left to convention: `grep`
confirms `lib/features/uninstall.sh` contains zero references to
anything in `lib/features/danger_erase.sh` (no shared functions, no
sourcing), and both menus are reachable only from `bin/warden`'s flat,
independent dispatch on the menu number you pick. There is no code
path from one into the other.

## Uninstall's "unbind Clevis from a device" removed nothing — is that a bug?

Check the session log. If every slot on that device turned out to have
no Clevis token attached, the same hard gate menu 10 uses (cross-checked
against `cryptsetup luksDump`, independent of `clevis luks list`)
would have refused each one rather than silently succeeding — this
should be unreachable in practice, since the device only appeared in
the picker because it had at least one Clevis binding, but if you're
seeing it, treat it as worth investigating rather than assuming it's
fine.

## More FAQ entries land as each feature phase ships.

See the repository README for current phase status, and
[[Lessons Learned]] for the incidents behind Warden's safety design.
