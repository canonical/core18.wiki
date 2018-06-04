This wiki outlines the status of core18 as a bootable base snap.

## Hacking
The core18 snap is build using snapcraft, e.g. via sudo snapcraft,
the resulting snap can be side-loaded on a regular "Ubuntu Core 16"
system (available in http://cdimage.ubuntu.com/ubuntu-core/16/stable/current/).

The core18 snap is build by taking the minimal bionic base tarfile from cdimage
and tweaking it using a set of "hook" scripts in the "hooks/" directory. This
means installing some extra packages like openssh, removing some unneeded packages
like dpkg and tweaks/cleanups to make the snap work in the ubuntu core environment.

## Testing

After booting the ubuntu core image the core18 snap must be installed. Either
by sideloading or via `snap install --edge core18 snapd`. Then the bootloader must
be updated:
```
$ sudo grub-editenv /boot/grub/grubenv set snap_mode=try snap_try_core=core18_$(readlink /snap/core18/current).snap
```
with that the next reboot will boot into the core18 snap. Because the core18
snap cannot yet mark the boot as successful the next boot will happen in the "old" core (useful for testing).

With the installed `snapd` snap it is now possible to experiment a bit:
```
/snap/snapd/current/usr/lib/snapd/snapd
```
(this will complain that the bootloader cannot be found which we need to fix).

And once snapd is running in a different terminal its not possible to run `/snap/snapd/current/usr/bin/snap list` etc.


## Open tasks

* sensible version numbers for core18, e.g. (version: 18-$(date?), 18-$(seq-number))?
* look at hooks/16-ensure-bootloaders and see if we can create mount units here instead of doing this mounting in the initramfs code (cf. github.com/snapcore/core-build/initramfs/scripts/ubuntu-core-rootfs:265). Maybe/probably not as we want to be able to e.g. use grub from on arm as well but worth thinking about.
* look into why travis CI so frequently fails running the tests due to dpkg lockfile (on the infra) - is there something we can do about it?
* compare/port core hooks
* grub boot menu shows "Ubuntu Core 16" right now, must show "Core 18" or something [in-progress https://github.com/snapcore/pc-amd64-gadget/pull/7 and https://github.com/snapcore/pc-i386-gadget/pull/5]
* add xdg-open from previous core to core18 snap *or* consider a different way to inject it [in-progress https://github.com/snapcore/core18/pull/18/files]
* check ssh/sshd systemd units and ensure there is no confusion there
* add console-conf back (done) and make it work [TODO!]
* add a way to enable swap
* try to shrink the image again, we started with 28Mb and are at ~40Mb again
* get rid of all "synced" paths in /etc/system-image/writable-paths (too confusing, too many subtle bugs)
* rename /etc/system-image/writable-paths (needs initramfs tweaks so that it looks for both names)
* cleanup /etc,/lib and shrink as small as we can
* ensure /writable from core16 is compatible (enough) with core18 to provide a clean upgrade (and if possible downgrade!)
* ensure `systemctl --failed` is clean - currently clean but we need to constantly keep an eye on that

### initramfs related
* tweak initramfs to mount snapd snap into the right place(s) once we have a snapd snap
* (not directly core18) make intiramfs code more robust and fallback to core snaps if snap_core is wrong (c.f. screenly)

### snapd initial work
* snapd must become a snap (skeleton: https://github.com/snapcore/snapd/compare/master...mvo5:snapcraft-yaml?expand=1)
* snapd must know how what base to boot from and set snap_core= accordingly
* snapd could use "base: core18" and we can then build using go1.10
* A fresh ubuntu core 18 image must be able to bootstrap somehow, i.e. initramfs must mount snapd snap or something  to trigger seeding (generator?)
* tweak re-exec when snapd is a snap
* interfaces that are added by core need to be added to core18 now

### Image creation
* the model assertion with ubuntu core 18
* make ubuntu-image work with core18