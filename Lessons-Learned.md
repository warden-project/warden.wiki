# Lessons learned

The real incidents and known upstream gotchas that shaped Warden's
safety design. The first two are confirmed incidents; the other two are
documented upstream/systemd behaviour worth knowing about in advance,
not mistakes made in practice.

## Root-drive unlock: all seven actions now real-hardware validated, and two real bugs found finishing the job

Disable was the last action left to prove for real. First attempt: ran
it through a detached `tmux` session started from a one-shot,
non-interactive SSH command (the same pattern used successfully for
every earlier action this session). It appeared to hang partway
through the first `clevis luks unbind` call and the whole `tmux`
server vanished ("no server running"). Root cause, confirmed via
`journalctl`: the `claude` user's systemd session had `Linger=no`.
`tmux new-session -d` forks a detached daemon in the traditional Unix
sense, but on a modern systemd host each pane still lives inside a
`tmux-spawn-*.scope` unit nested under that specific SSH login's
`session-N.scope` -- and once that one-shot SSH command's session
closed, systemd-logind waited its grace period ("Waiting for processes
to exit") and then killed everything still in that scope, tmux server
included, regardless of the process being daemonized. `loginctl
enable-linger claude` did NOT fix this -- linger only protects the
user's persistent slice from being torn down when the *last* session
ends, not an individual session's own scope when *that* session ends.
The reliable fix for this specific pattern (driving a long interactive
TUI flow via SSH without a human at the keyboard) was to stop using
detached `tmux` from ephemeral one-shot SSH commands entirely, and
instead drive the whole flow through a single, unbroken, foreground
`ssh -tt` session via `pexpect` (Python) that stays open for the
operation's full duration. Nothing was corrupted by the kill: LUKS2
metadata writes are atomic, so `luksDump` confirmed the half-finished
unbind had left the existing slot completely intact.

Second attempt, using the persistent-session approach: `bin/warden`
itself crashed silently right after issuing the same `clevis luks
unbind` call, dropping straight back to a shell prompt with no error
shown (consistent with `set -euo pipefail` killing the script on an
unhandled nonzero exit, with no whiptail screen in between to make
that visible). Running the *exact* same `clevis luks unbind` command
directly (no `tmux`, no attached interactive terminal) completed
instantly. The real, general bug this pointed to -- and the reason it
was written up as its own fix in `lib/core/exec.sh` rather than
patched only at this call site -- is that `run_cmd` never redirected
the stdin of anything it ran. `bin/warden` always runs attached to a
live terminal (whiptail requires one), so every subprocess `run_cmd`
invokes inherited that same live terminal as its own stdin. Something
in `clevis luks unbind`'s call chain for a tang-pinned slot attempts a
stdin read that returns instantly with a harmless "Nothing to read on
input" notice when stdin is already closed/EOF (as it always is for a
plain non-interactive SSH command), but blocks forever waiting for a
keypress nobody will ever type when stdin is a live, open terminal.
Unbinding a *tpm2* slot earlier in the very same testing session never
hit this, which is exactly why it wasn't obvious as a universal risk
until it was -- fixed once, in `run_cmd` itself, since every mutating
command in the whole tool already routes through it.

With both fixed, Disable ran cleanly end to end -- unbind, initramfs
backup, `apt-get remove clevis-initramfs`, `update-initramfs -u`, all
succeeding -- and a real reboot afterward came back up at a plain
interactive LUKS passphrase prompt with automatic unlock completely
gone, confirmed at the console. Combined with everything validated
earlier in this same session (same-host-Tang refusal, Rotate, Status's
drift check, Snapshot, and Add/Remove generally), every one of the
seven menu 13 actions is now real-hardware proven, not just
unit-tested.

## Warden's TPM2 bindings were never actually PCR-sealed -- a design worry that didn't apply

Root-unlock's design carried a "must-fix" rule from day one: install
`clevis-initramfs` and regenerate the initramfs *before* binding a
TPM2 pin, never after, because regenerating could change what gets
measured into the PCRs a PCR-sealed binding relies on, silently
invalidating it. Real-hardware testing during Rotate/Status/Snapshot
validation surfaced a fresh tpm2 slot getting bound, followed (by test
sequencing, not by design) with a manual `update-initramfs -u` run
afterward -- the exact "wrong" order the rule exists to prevent.
Nothing broke, which prompted checking why: decoded the actual bound
JWE token's protected header via `cryptsetup token export`, and it
contains only `{"hash":"sha256","key":"ecc"}` under `clevis.tpm2` --
no `pcr_bank`, no `pcr_ids`, anywhere. `build_tpm2_pin_config` always
passes clevis literally `{}`, and per `clevis-encrypt-tpm2`'s own man
page, PCR sealing is opt-in via those two config keys, not a default.
Without them, the tpm2 pin just wraps a key using the TPM chip itself
-- there's nothing measuring initramfs content to invalidate.

Net effect: the sequencing rule was never actually load-bearing for
any binding Warden itself creates, though it's kept anyway (free, and
would matter immediately if `pcr_ids` support is ever added). More
concretely, the drift check's own status message had been overclaiming
this risk -- it warned that drift could "silently invalidate a
PCR-sealed binding" whenever a tpm2 pin was present, which was simply
false for Warden's own bindings. Fixed to say what's actually true:
drift means the recovery kit is stale, not that any binding is at
risk. General lesson: a real-hardware test surfacing "nothing broke"
in a scenario expected to be risky is itself worth investigating, not
just relieving -- it can mean the danger was avoided, or it can mean
the danger was never real to begin with, and only checking the actual
generated artifact (here, the bound token, not just the design doc's
reasoning) tells you which.

## LAN-Tang root unlock proven live -- and a false "it's bricked" alarm on the way there

The last open technical question in the root-unlock design (see
Future Work) was whether `clevis-initramfs`'s automatic DHCP bring-up
actually works inside the initramfs, before the real OS's network
stack starts, without an explicit `ip=` GRUB kernel parameter. Settled
conclusively: used menu 13's Add to bind a Tang pin against the first
VM's Tang server (a genuine cross-host address, `192.168.86.41:7591`),
then used Remove to delete the existing TPM2 binding entirely -- so
nothing could fall back and mask the result -- leaving Tang as the
*only* binding on the device. Rebooted. It came back up fully
automatically: `uptime` showed a fresh boot, `clevis luks list` still
showed only the Tang slot throughout. No console, no passphrase. LAN-
Tang for root is now equally trusted as TPM2, at least for a plain
single-NIC DHCP LAN. The TPM2 binding was re-added afterward via Add,
restoring the VM's dual-pin state.

Along the way there was a real scare that turned out to be nothing:
after the *first* reboot (with both TPM2 and Tang bound, before
Remove), the VM was unreachable at its previously-known IP and via SSH
for about 8 minutes -- long enough to genuinely worry this was the
"unbootable machine" failure mode the whole feature's design was
built to avoid. It wasn't: DHCP had simply handed the VM a new address
on reboot (`.144` -> `.146`), and polling kept hitting the stale one.
The console the whole time showed a normal login prompt. Two practical
fixes came out of this: (1) don't treat "unreachable at the last known
IP" as equivalent to "stuck at a LUKS prompt" -- check the console
first; (2) for future reboot testing, connect via hostname through a
`ProxyCommand` that resolves via the LAN router's own DNS at connect
time (`dig @<gateway> +short <hostname>`) rather than a fixed IP --
this particular router happens to register DHCP client hostnames, so
this made reconnecting after further reboots immune to the same
confusion.

## Escape on a purely informational dialog crashed the entire tool

Found live while exercising menu 13's new actions interactively for
the first time: sent `13` then `Enter` via tmux to jump to the new
Root-drive unlock menu, but whiptail's menu widget resolved the
keystrokes as two separate accelerator lookups (`1` then `3`), landing
on menu 1 instead. While backing out of menu 1's info screens, Escape
was used to dismiss a plain message box -- and the whole `bin/warden`
process vanished instead of returning to the previous screen.

Root cause: `warden_msg`/`danger_msg`/`danger_textbox` all called
`whiptail --msgbox`/`--textbox` unguarded. Those dialogs only have one
button (OK, exit 0), but whiptail still exits 1 if dismissed via
Escape instead -- and `bin/warden` runs under `set -euo pipefail`, so
that unguarded nonzero exit killed the entire running script the
instant Escape was pressed on what was meant to be a harmless,
read-only screen. This was a latent bug present since day one of the
project, not something introduced by menu 13 -- it just happened to
be what an ordinary navigation mistake surfaced first. Fixed by adding
`|| true` to all three; `warden_yesno` was deliberately left alone,
since its exit status is the actual yes/no signal callers depend on.

Practical takeaway for future manual/tmux-driven testing: don't type
multi-digit whiptail menu selections as a single burst of keystrokes
sent together with Enter -- send one digit, confirm the highlight
landed correctly via `tmux capture-pane`, then Enter. And avoid Escape
entirely until a screen is confirmed not to be one of the (formerly)
unguarded info dialogs.

## The /var/db/tang fix landed in one place but missed its sibling

Found while re-exercising menu 2 for an unrelated reason (reconfiguring
the first test VM's Tang port to prepare it as a LAN-Tang test target
for root-unlock). `tang_rotate.sh` was correctly fixed a while back to
use `/var/lib/tang` (the real Ubuntu path, confirmed against
`tangd@.service`'s own `ExecStart`) instead of `/var/db/tang` (the
path used in upstream's own documentation examples) — but menu 2's own
"Tang server configured" completion message, in a completely different
file (`tang_server.sh`), still told people to back up `/var/db/tang/`.
Same wrong assumption, same fix needed, just never applied to the
sibling location. Exactly the "audit every caller once one assumption
is found wrong" lesson from the ZFS/binding_rotate incident — this
time the miss surfaced from ordinary re-use of the tool, not a
dedicated bug hunt.

## Menu 2 never checked for a port collision

Also raised during that same re-exercise, as a question rather than an
observed failure: `is_valid_port` only ever validated the requested
port number was in the 1-65535 range — there was no check for whether
something else was already listening on it. Configuring tangd for an
occupied port would likely fail outright, or interfere with whatever
was already using it, with nothing warning about it beforehand (only
the existing post-change `verify_tang_local` check would eventually
have caught the failure, after already restarting the socket). Fixed
with `is_port_in_use`/`describe_port_listener` (names the actual
process via `ss -tlnp`, which needs root — Warden always has it),
confirmed live: pointing the port picker at 22 correctly named `sshd`
and required an explicit "proceed anyway?" before doing anything.

## Root's LUKS device can never be live test-unlocked -- there's no workaround

The most fundamental version yet of the "device already open" bug
class, found on the very first real-hardware test of root-drive
unlock. Every other enrolment path in Warden proves a new Clevis
binding works by opening a second, throwaway-named mapping of the
device (`test_unlock_and_cleanup`) — and for a ZFS-backed device,
where the device is only *sometimes* already open, an export/close/
reopen dance around that check can work around the conflict
(`test_unlock_and_cleanup_zfs`).

Root has no such escape hatch. Warden itself runs from the booted OS,
which is running *on* the very device being bound — so root's LUKS
device is always, unconditionally, already open every single time
this code can possibly run. There's no state where it's ever safe to
even attempt a second mapping: you cannot unmount a running system's
own root filesystem to test it, full stop.

The fix was to stop trying: `root_unlock_action_enable` doesn't call
any test-unlock function at all. `clevis luks bind`'s own successful
exit is the only automated signal available, and the completion
message says so explicitly — this is a strictly weaker guarantee than
every other binding path in Warden gives, and pretending otherwise
would be worse than admitting it plainly.

The upside: the actual TPM2 path was then confirmed for real. Sealed
the binding immediately after installing `clevis-initramfs` and
running `update-initramfs -u` (per the ordering fix below), rebooted,
and `systemd-cryptsetup` reported the volume "already active" by the
time the real OS started -- meaning the initramfs-stage Clevis unlock
had already succeeded, with nobody touching a console. First real
proof this design's riskiest claim actually holds.

## The same "device already open" bug hid in a second place: menu 8's rotate

Found by auditing menu 8 (add/remove/rotate a binding) right after
finishing the ZFS feature, rather than by testing menu 8 directly
first — a reminder to re-check every caller of a shared helper once
one caller's assumption turns out to be wrong. `binding_action_rotate`
called the generic `test_unlock_and_cleanup` unconditionally, exactly
like `complete_enrolment` did before being fixed for menus 4/5: a
ZFS-backed device is already open under its real mapper name (the
pool is imported there), so cryptsetup's "Cannot use device ... which
is in use" refusal would have made *every* rotation attempt on a
ZFS-backed device report "New binding did not verify" — not because
the new binding was actually bad, but because the verification step
itself couldn't run.

Confirmed via a real rotation on the test VM: created a ZFS device
with a known passphrase, rotated its binding through menu 8's real
TUI, and it correctly reported "New binding verified successfully"
this time (it would have failed before the fix), with the pool still
imported and mounted throughout.

General lesson: when a bug's root cause is "function X assumes
condition Y, which is false for case Z," don't just fix the one call
site that was actually tested — grep for every other caller of X and
check whether Y holds there too.

## An existing ZFS pool's name isn't a free choice, unlike a new one's

The last piece of ZFS support (menu 5, enrolling an *existing*
LUKS+ZFS device) surfaced a design wrinkle menu 4 never had to deal
with. Menu 4 creates a brand-new pool and can freely choose the mapper
name, then reuse that same name as the pool name — one prompt, not
two. Menu 5's device already has a pool with its own name, chosen
whenever it was first created, possibly under a completely different
mapper name, or even on a different host after a drive move. Since
`warden-zfs-import@.service`'s template assumes mapper name == pool
name (see the "needed its own dedicated unit" entry above), the mapper
name here can't be a free choice either — it has to match whatever the
pool is already called.

A second, more basic problem: a closed LUKS device gives no visibility
into what's inside it at all. There's no way to know "is this already
a ZFS pool member" without actually opening the device first — which
needs the passphrase. So the passphrase prompt had to move earlier in
the wizard (before asking anything else), and the device gets opened
under a throwaway probe name purely to inspect it, before the wizard
even knows which enrolment path to take.

Confirmed via a real reboot: created a pool named `mytank` under a
mapper named `origname`, exported and closed everything, wiped
crypttab, then used menu 5's real TUI. It correctly discovered the
real pool name (`mytank`, not `origname`), required the mapper name to
match it, imported the pool under its own existing mountpoint (no
mountpoint prompt at all — it's already set), and after a reboot the
device auto-unlocked, the pool auto-imported and auto-mounted, with a
marker file's content intact. No manual steps at any point.

## unit_state doesn't work for template-instantiated systemd units

Found by actually opening the status dashboard (menu 7) after
enrolling a real ZFS device, not by running bats: the new ZFS status
line reported `state: not present` for a `warden-zfs-import@tank1`
unit that was very clearly enabled, with an imported, mounted pool
sitting right below it in the same screen.

`unit_state`'s existence check relies on `systemctl list-unit-files
<unit>`, which only ever matches a unit *file* on disk — for a
template-instantiated unit like `warden-zfs-import@tank1.service`,
the only file that actually exists is the template itself
(`warden-zfs-import@.service`); `list-unit-files` never expands or
matches a specific instance name against it. So this check reports
"not present" for any template instance, correct or not, regardless
of its real state.

The fix didn't need `unit_state` at all in this call site: the caller
already knows the unit exists (that's exactly what the preceding
`is_systemd_unit_enabled` check just confirmed), so it now calls
`systemctl is-active` directly instead. General lesson: `unit_state`
as written is only valid for plain, non-template units — treat any
future use against a `foo@bar.service`-style name as suspect.

A second, smaller bug found in the same screen: `zfs list`'s default
output is tab-separated, and whiptail's textbox renders literal tabs
as visually cramped, near-invisible field separators rather than
aligned columns. Piped through `tr '\t' ' '` for a plain single-space
separator instead — worse alignment, but actually readable.

Neither of these was something the existing bats tests (which stub
`unit_state`/`describe_zfs_pool_status` rather than exercising the
real systemd/zfs behaviour) could have caught on their own — both were
only found by looking at the actual rendered screen.

## ZFS pool import needed its own dedicated unit, not a drop-in on a shared one

Building ZFS pool support (single-disk pools, menu 4) needed a device's
zpool to import/mount only after its LUKS device unlocks at boot. Two
approaches were tried and rejected, in this order, before landing on
one that actually works — confirmed via real reboot tests each time,
not just reasoning about the units on paper.

**Attempt 1:** assume the stock `zfs-import-cache.service` (ships
`After=cryptsetup.target`) just works, since Warden's crypttab entries
are part of the generic crypttab machinery. A real reboot showed the
pool was never imported — journal timestamps showed
`zfs-import-cache.service` finishing *before* the device's
`systemd-cryptsetup@` unit had even started.

Root cause turned out to be a second, independent, pre-existing bug
(see below) — `_netdev` routes the unit through the disabled-by-default
`remote-cryptsetup.target`, not `cryptsetup.target` — so
`zfs-import-cache.service`'s ordering promise never applied to it at
all.

**Attempt 2:** with that fixed, add a drop-in ordering
`zfs-import-cache.service`/`zfs-import-scan.service`
`After=remote-cryptsetup.target` (or even the one specific
`systemd-cryptsetup@<mapper>.service` unit). This produced a genuine
systemd ordering cycle — `remote-cryptsetup.target`'s own
`After=remote-fs-pre.target` chain loops back, on a system with
`snapd` installed, through `local-fs.target` → `snapd.mounts.target` →
`zfs-mount.service` → `zfs-import.target` → `zfs-import-cache.service`.
Systemd's cycle-breaker silently deleted the added edge to resolve it
— **the "fix" did nothing, with only a journal line to notice**, which
is a genuinely dangerous failure mode: it looks like success right up
until the next reboot doesn't do what you configured.

**What worked:** don't touch the shared `zfs-import-*` units at all.
Create a dedicated per-device template unit
(`warden-zfs-import@.service`) ordered only against that one device's
own `systemd-cryptsetup@` unit, with no edges back into the shared ZFS
machinery — and target `multi-user.target`, not `local-fs.target` (the
first version of this unit targeted `local-fs.target` "to mount as
early as possible" and hit the exact same cycle class, for the same
underlying reason). See `docs/future-work.md` for the actual unit file
and the full reasoning.

The general lesson: on this project's real hardware, `local-fs.target`
and `network`/`remote-fs`-related targets already have unusual mutual
dependencies (via `snapd`, in this case) — anything ordered `After=` a
`_netdev`-tagged unit and also `Before=local-fs.target` is at risk of
re-entering that loop. Prefer a narrow, dedicated unit with minimal
edges over widening an existing shared unit's ordering.

## Enrolling a ZFS device broke its own test-unlock step

A quieter follow-on to the ordering-cycle saga above. Menu 4/5's
shared enrolment logic proves a Clevis binding actually works by
opening a *second*, throwaway-named mapping of the device via `clevis
luks unlock`. For a ZFS device, the device is already open under its
*real*, final mapper name by this point (`create_zfs_pool` leaves the
pool imported there) — and cryptsetup refuses a second mapping of the
same underlying device outright: `Cannot use device ... which is in
use (already mapped or mounted)`, exit 5. Every ZFS enrolment reported
"test-unlock failed" even though the bind itself had succeeded.

Fixed with a ZFS-specific wrapper (`test_unlock_and_cleanup_zfs`):
export the pool and close the real mapping first, run the normal
test-unlock, then reopen the mapper and re-import the pool — leaving
the operator's session in the exact state it would have been in
without the test running at all. Confirmed via the real interactive
TUI: the wizard's own completion message correctly said "test-unlock
succeeded" afterward, and the pool was genuinely still
imported/mounted/writable immediately after.

## A device with no fstab mountpoint silently never unlocked at boot

The most serious gap found in this whole project, and only caught by
actually rebooting real hardware rather than trusting a successful
test-unlock. Every crypttab entry Warden creates (`build_crypttab_line`
in `lib/features/luks_enroll.sh`) includes the `_netdev` option, since
a device's Tang server(s) may need networking (including Tailscale) to
be reachable before it can unlock.

What wasn't understood until reboot-testing this directly: `_netdev`
makes systemd route that device's `systemd-cryptsetup@` unit
*exclusively* through `remote-cryptsetup.target` — not the plain
`cryptsetup.target` — and `remote-cryptsetup.target` is **disabled by
default** on Ubuntu. A device enrolled *with* an fstab mountpoint still
unlocked correctly regardless, because systemd's fstab-generator wires
a direct dependency from that specific mount unit onto the specific
`systemd-cryptsetup@` unit, bypassing `remote-cryptsetup.target`
entirely. But a device enrolled with mountpoint "none" — an explicitly
offered, supported option in menus 4/5 — had nothing else in the whole
boot graph that would ever pull its cryptsetup unit in. It just
silently never attempted to unlock. No error, no log entry, nothing:
`clevis-luks-askpass.path` was enabled and correct, the binding was
correct, and the device still never unlocked, because the unit asking
for a password never even started.

This was found while scoping ZFS support (ZFS pools never have an
fstab entry at all, so every ZFS-backed device would have hit this),
but it affects the *existing*, already-shipped ext4/no-mountpoint case
identically. Confirmed the fix with a real reboot: `systemctl enable
remote-cryptsetup.target` is enough on its own, and it's a completely
safe, no-downside idempotent operation regardless of whether a given
device needs it. `complete_enrolment` now runs it unconditionally for
every enrolment (not gated on mountpoint being "none" — the fix
shouldn't depend on correctly predicting every case that needs it),
and menu 6 (late-boot unlocker) re-asserts it too, to cover anything
enrolled before this fix existed.

## The EFI partition near-miss

An EFI boot partition was almost run through `cryptsetup luksFormat` by
mistake, while operating from a wiki page of hand-typed commands. The
operator was confident about the command — just wrong about which
device it was pointed at. A plain "are you sure? y/n" would not have
caught this, because the operator *was* sure.

This is why Warden's root/boot/EFI guard:

- always re-resolves the current root/`/boot`/`/boot/efi` backing
  devices fresh, immediately before a destructive operation — never
  from a cached or earlier-in-session value
- refuses by default, with no override via a simple keystroke
- requires a distinct typed-confirmation step bound to the specific
  device on screen, so the check verifies "did you read what's in front
  of you right now," not "do you feel confident"

## The missing `clevis-systemd` package

`clevis` and `clevis-luks` were installed, but `clevis-systemd` was
not, and the gap was silent. Everything about the binding was correct;
late-boot unlock simply never worked, because nothing was listening for
the password-agent request `clevis luks unlock` needed to answer (see
[[NBDE Explained]]). The mistake was assuming a related package would
"ride in" with the others.

This is why Warden checks every required package explicitly and
individually with `dpkg -s`, never inferring one package's presence
from another's, and why the late-boot-unlocker menu item verifies
`clevis-systemd` specifically before reporting success.

## Multi-pin SSS timeout behaviour

When a binding uses an SSS pin combining a LAN Tang address and a
Tailscale address for the *same* physical Tang server, and one of the
two is unreachable, Clevis does not fail over quickly — the unreachable
pin can take several minutes to time out before falling through to the
one that works. This is documented upstream Clevis behaviour, not a
Warden bug, but it's easy to mistake for a hang if you don't know to
expect it. Warden surfaces this caveat in the binding wizard before the
person commits to that combination.

## Real-hardware testing surfaced a whole bug class the dev sandbox couldn't

The original development sandbox had no root access and lacked
`clevis`/`tang`/`cryptsetup`/`systemd`, so a disposable Ubuntu 24.04
VM was set up specifically to test against real packages. That
testing found several bugs invisible in the sandbox:

- **`set -e` + bare command-substitution assignment silently kills the
  whole program.** `existing="$(some_getter)"` (not inside `if`/`&&`/
  `||`/`while`) propagates `some_getter`'s exit code to the enclosing
  script under `bin/warden`'s `set -euo pipefail`. Several "getter"
  functions used a `[[ -f "$file" ]] && cat "$file"` pattern that
  returns non-zero exit 1 whenever the file legitimately doesn't exist
  yet (a very common, non-error state) — `clevis luks list` on a
  device with zero bindings, or `tailscale status` when Tailscale
  isn't running, behave the same way. Each of these silently crashed
  the entire TUI mid-menu with no error message. Fixed by adding an
  explicit `return 0` after the fallible call in every such getter.
  This bug class is invisible to `bats` by default, since bats test
  bodies never run under `set -e` themselves — the regression tests
  added for this specifically wrap the call in `bash -c "set -euo
  pipefail; ..."` to reproduce the real failure mode.
- **udev/blkid caching lag right after `cryptsetup luksFormat`.** The
  new device's UUID can read back empty for a brief window immediately
  after a successful format (reproduced 5/5 trials). Fixed with an
  explicit `udevadm settle` after every `luksFormat`.
- **`lsblk -r` (raw mode) silently misparses blank disks.** An empty
  FSTYPE column is rendered as two adjacent spaces; naive
  whitespace-split parsing (e.g. plain `awk`) collapses that run and
  shifts every later field left by one, which made every genuinely
  blank candidate disk look like it had an unrecognised type and get
  excluded. Fixed by switching to `lsblk --json` and parsing with
  `python3` instead of hand-rolled field splitting.
- **A systemd socket unit doesn't pick up a config change while
  already active.** Changing tangd's port and doing the idempotent
  "ensure active" dance (`daemon-reload` + start-if-not-active) is a
  no-op if `tangd.socket` was already active from before the change —
  it has to be explicitly `restart`ed to actually rebind on the new
  port.

## Tang key rotation: real path and helper script corrections

Two assumptions made before real-hardware testing turned out to be
wrong:

- The Tang key database directory is `/var/lib/tang` (owned by
  `_tang:_tang`, mode 750) on Ubuntu, not `/var/db/tang` as used in
  upstream's own documentation examples — confirmed directly from
  `tangd@.service`'s `ExecStart`.
- The `tangd-rotate-keys` helper script *is* packaged for Ubuntu, but
  by `tang-common` (a dependency of `tang`), not by `tang` itself —
  checking `dpkg -L tang` alone gives a false negative. The real
  script was read in full and confirmed to implement exactly the
  documented `man tang` KEY ROTATION procedure (new ES512 signing key
  + new ECMR exchange key via `jose jwk gen`, then hide old keys with
  a leading dot rather than deleting them), which validated Warden's
  own from-scratch manual fallback for hosts where the script truly
  can't be found.

## The root/boot/EFI guard missed the whole-disk device itself

Found while interactively driving menu 4 (LUKS setup wizard) against
the real test VM: its device picker listed `/dev/vda` itself as a
formattable candidate, on a machine whose root, `/boot`, and
`/boot/efi` all live on partitions of that exact disk.

Root cause was two compounding bugs:

- `is_system_critical` only compared the target device directly
  against each critical mountpoint's *immediate* backing device (e.g.
  is target == the exact partition backing `/boot/efi`). A whole disk
  is never itself equal, by path or UUID, to one of its own
  partitions — so the disk device escaped detection entirely, even
  though formatting it destroys the partition table and everything on
  it. Fixed by checking whether the critical device appears anywhere
  in the target's full descendant subtree (`lsblk -rno PATH`, which
  walks straight through LVM/dm layers), not just at the target
  itself.
- `uuid_for_device`'s `lsblk -no UUID <dev>` (without `-d`, i.e.
  "no-deps") on a disk with partitions returns the *whole descendant
  tree's* UUIDs, in an order that put a child's filesystem UUID first
  rather than the disk's own (correctly empty) UUID. This had actually
  been masking the guard gap above by accident in the specific case
  tested first (root on LVM) — the disk's UUID lookup coincidentally
  "matched" the root LV's UUID — while leaving other, equally real
  cases (e.g. a disk with a plain non-LVM root partition) genuinely
  unguarded. Fixed by adding `-d`.

Both bugs are now covered by dedicated regression tests
(`core_device.bats`) that build a real loop-backed disk with an actual
partition and filesystem, rather than relying only on comparing
against whatever the test machine's own root device happens to look
like — the original gap was invisible to the existing tests precisely
because the sandbox's root device structure didn't exercise the
whole-disk case.

The confirmation gate itself (`confirm_destructive_device_action`,
which every destructive menu routes through) was never bypassable once
triggered — this was purely about whether the guard triggered at all
for a whole-disk target.

## Danger Zone erase left a boot-hang hazard with no way to clean it up

Found while interactively driving menu 11 against the real test VM:
after erasing a device's LUKS header (all keyslots destroyed), its
`/etc/crypttab` entry was still sitting there — and that entry has no
`nofail` option (see `build_crypttab_line` in
`lib/features/luks_enroll.sh`), so systemd would try to unlock it at
the next boot with no possible correct answer, risking an indefinite
boot hang.

Worse, there was no menu action anywhere to actually remove a
crypttab/fstab entry. Menu 12's "unbind" action only removes Clevis
bindings and reverts to manual passphrase unlock — which assumes a
working passphrase keyslot still exists, which an erased device no
longer has.

Fixed by adding a `remove_lines_matching` helper (`lib/core/backup.sh`,
mirroring `append_line_if_missing`'s backup-first idempotency for the
inverse case) and a new menu 12 action, "Remove crypttab/fstab entries
for a device," that uses it. The Danger Zone's own completion message
now also checks whether the erased device still has a crypttab entry
and, if so, says so explicitly and points to the new action — pure
informational text, not a code reference, so the erase and uninstall
menus still share zero code path (see the Troubleshooting/FAQ entry
confirming that separation via `grep`).

## Tailscale ordering gap

`network-online.target` means basic networking is up, not that
Tailscale has finished connecting — and ordering purely against
`tailscaled.service` isn't reliable either, since the service can be
running before the tailnet handshake completes. A Clevis unlock attempt
against a Tailscale-only Tang address can therefore run before the
tailnet is actually usable. Warden adds a `tailscale-online.target`
ordering drop-in on the relevant `systemd-cryptsetup@` unit whenever a
bound address is confirmed to be on the tailnet, applied by the LUKS
setup/enrolment wizards (menus 4/5) once they know which device's
mapper it applies to — see [[NBDE Explained]].
