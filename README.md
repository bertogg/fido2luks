# fido2luks

This is an initramfs-tools extension to unlock LUKS-encrypted
volumes at boot time using a FIDO2 token (YubiKey, Nitrokey, ...).

`fido2luks` is designed for scenarios where a FIDO2 token has been
enrolled into a LUKS volume using `systemd-cryptenroll --fido2-device`,
but systemd itself is not used in the initramfs.

This has been successfully tested with Debian bookworm and trixie.

## Installation

Here's how to install `fido2luks` if it's not already available on
your distro:

- Dependencies: you need `initramfs-tools`, `fido2-tools` and `jq` on
  your system. You also need `setsid` (provided by `util-linux` or
  `busybox`) to collect the FIDO2 PIN. If you boot with a graphical
  (Plymouth) splash, the PIN is requested through it; the original
  terminal prompt cannot be used because the splash hides it and
  receives the keystrokes.

- Install `fido2luks` using one of these options:
  - Download a `.deb` package from the GitHub
    [releases](https://github.com/bertogg/fido2luks/releases) page.
  - Build your own package using the provided scripts by running
    `fakeroot debian/rules binary`.
  - Simply run `make install` (this won't generate or install any
    `.deb` package).

## How to use it

- ⚠️ **Warning**: this can render your system unbootable, so make sure
  that you have a backup of your files or a working initramfs that you
  can use as a fallback in case things go wrong.

- Enroll your FIDO2 token into the LUKS volume, for example:
  - `systemd-cryptenroll --fido2-device=auto --fido2-with-client-pin=true --fido2-with-user-presence=true /dev/XXX`
  - After that, if you run `cryptsetup luksDump /dev/XXX` you should be
    able to see the `systemd-fido2` token data.

- Edit `/etc/crypttab` and add `keyscript=/usr/lib/fido2luks/keyscript.sh`
  to the options of the volume that you want to unlock.

- Generate a new initramfs with `update-initramfs -u`.

That's it. Next time you boot the system `fido2luks` should detect if
your FIDO2 token is inserted and use it to unlock the LUKS volume. If
the token is not detected then it will fall back to using a regular
passphrase as usual.

If you have multiple tokens you can enroll all of them, and
`fido2luks` will detect which one to use at boot time.

If the token is connected but not detected during boot make sure that
the initramfs contains the necessary drivers. Check your
`initramfs.conf` and set `MODULES=most` or add the necessary modules
manually.

## How this works

If you are not interested in the technical details you can skip this
section.

When systemd enrolls a FIDO2 token into a LUKS volume it uses an
extension called hmac-secret, supported by many hardware tokens.

In a nutshell, the token calculates an HMAC using a secret that never
leaves the device and a salt provided by the user. The result is sent
back to the user and is used to unlock the LUKS volume.

Since nothing is stored on the hardware token itself the user needs to
provide some data that is kept on the LUKS header:

- A credential ID (previously generated during the enrollment process).
- A _relying party_ ID (`io.systemd.cryptsetup` in this case).
- The aforementioned salt (which should be random and different for
  each LUKS volume).
- Some settings such as whether to require a PIN or presence
  verification (usually physically touching the USB key).

Check out the scripts in the examples/ directory to see how to
generate your own credentials and secrets. See also the
`fido2-cred(1)` and `fido2-assert(1)` manpages for more details.

## Credits and license

fido2luks was written by Alberto Garcia.

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or (at
your option) any later version.
