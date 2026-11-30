# **Tonal V1 Rooting & On-Device Setup Runbook (Zero External Hardware)**

Complete Guide to Rooting Tonal V1 (`tonal-freedom`), Blocking OTA Updates, and Installing the On-Device `swonal-ui` Stack

# **Hardware & High-Force Motor Safety Warnings**

1. **Unplug Power Before Opening:** Always switch off the Tonal's main power breaker and unplug the AC cord before removing the service cover.  
2. **USB VBUS Triggers Motor Initialization:** Even with the Android tablet being flashed, applying 5V USB VBUS to the internal motor controller can cause initialization and sudden arm movement. Keep the Tonal's main AC power **OFF** while flashing the MediaTek board over micro-USB if your board powers up from your laptop's USB port in BROM mode.  
3. **If BROM Needs the Tonal Switched On, Treat the Machine as Live:** On the Tonal V1 units reported so far, the MediaTek board does **not** come up on USB power alone (no USB device appears with AC off, across several cables). BROM is then reached by starting `mtkclient` first and **switching the Tonal on** while it waits, which also powers the motor controller. Before switching on: close and secure the service door with the micro-USB cable routed out (no high voltage exposed), fold both arms in, keep hands and body clear, and keep your laptop outside the cabinet. Switch the Tonal off as soon as each `mtkclient` command finishes.  
4. **Never Lose Your Original Dump:** Do not flash anything until your virgin `boot.bin` and partition backups are verified (exact sizes and SHA-256 checksums, see Phase 1 step 3) and copied off the flashing machine.

# **Prerequisites**

* **A Linux or macOS Laptop** (Ubuntu/Debian works cleanly with `mtkclient` and `udev` rules).  
* **Micro-USB Data Cable** (verify it passes data, not just power) \+ **Phillips screwdriver / hex key** for the Tonal top/back service access panel.  
* **Files downloaded to your laptop:**  
  * `mtkclient` repository  
  * [`sedwardsnowden-hub/tonal-freedom`](https://github.com/sedwardsnowden-hub/tonal-freedom) repository (its `GUIDE.md` is the upstream teardown + root walkthrough this runbook follows)  
  * [`voided404/MagiskScripts`](https://github.com/voided404/MagiskScripts) `patcher.sh` (the boot-image patcher the upstream guide uses; downloads Magisk v27.0 itself if absent)  
  * **Magisk v27.0 APK** (`Magisk-v27.0.apk`) — only needed for the manual patch route or to manage root on-device  
  * **Termux APK** (Android 5/6 legacy compatible build — bundled in `packages/device-assets/` and auto-installed by `scripts/install-device.sh`)  
  * **Swonal Native Kiosk APK** (`swonal-kiosk.apk` from [GitHub Releases](https://github.com/brombomb/swonal-ui/releases) — includes built-in GeckoView browser engine & the embedded `:53013` Companion server; Firefox/Bromite are no longer required)

## **Choosing Your Flashing Machine (x86 PC vs. Raspberry Pi, Live USB)**

You can do this from a live USB on an ordinary x86 PC, from a Raspberry Pi, or from an installed Linux system. The two phases have different needs:

* **Backup & flash (`mtkclient`)** is architecture-independent — it is just Python over USB, so any x86 or ARM Debian/Ubuntu works. A **live USB** ("Try Ubuntu" without installing) is fine, with two caveats:
  * **Do not let the backup land in the live session's RAM filesystem.** The dump is ~30 GB (mostly `userdata`) and will exhaust RAM and fail. Write it to a *real mounted disk* — a second external USB drive or an internal partition — e.g. `python3 mtk.py rl /media/<you>/backupdrive/tonal-backup`. This backup is your only safety net, so it must outlive the session.
  * A non-persistent live USB forgets your `mtkclient` install and the ADB keypair on every reboot. A **persistent** live USB (or a throwaway SSD install) avoids re-doing setup. Either way, **stop ModemManager** first (`sudo systemctl stop ModemManager`) so it doesn't grab the BROM serial port, and install mtkclient's `udev` rules.
* **Boot-image patching (`patcher.sh`)** runs the **arm64-v8a** `magiskboot` binary *on the host*. This is the real reason the upstream guide recommends a **Raspberry Pi 4/5** (native ARM64, so it just works). On an **x86 PC** you have three options:
  1. Install `qemu-user-static` + binfmt so x86 can transparently run the arm64 binary: `sudo apt install qemu-user-static binfmt-support`.
  2. Skip `patcher.sh` and use the **manual patch route** in Phase 1 Step 4 (patch the `boot.bin` copy on an Android phone with Magisk v27.0), then finish the ADB/kiosk unlock by hand in Step 5.
  3. Run only the patch step on any ARM64 machine you have.

> [!TIP]
> Simplest end-to-end: a **Raspberry Pi 4/5** does both phases natively. On a Pi **5**, apply the 4 KB page-size fix in Phase 1 Step 4 (`kernel=kernel8.img`) or `magiskboot` segfaults. Only have an x86 PC? A live USB handles backup/flash cleanly; add `qemu-user-static` for the patch, or patch the boot image on a phone instead.

# **Phase 1: Dump Partitions & Root with `mtkclient` (`tonal-freedom`)**

## **1\. Power Down & Expose the MediaTek Service Port**

* Turn off the Tonal power switch and unplug the AC power cable from the wall.  
* Remove the service access cover to expose the main Android logic board. Locate the **micro-USB port** on the MediaTek board (do **not** unplug the internal USB serial cable going to the motor controller yet, or if you do, label its port).  
* Plug the micro-USB cable into the board and route it out of the cabinet so the door closes without pinching it. If your board needs the Tonal switched on for BROM (Safety Warning 3), close and secure the service door before plugging the AC cord back in, and leave the power switch off for now.

## **2\. Install `mtkclient` on Your Laptop**

```
git clone https://github.com/bkerler/mtkclient.git
cd mtkclient
pip install -r requirements.txt
```

## **3\. Enter BROM Mode & Back Up Your Stock Partitions**

* Start `mtkclient` in read-all/backup mode on your laptop so it waits for the device:

```
mkdir -p ~/tonal-backup
python3 mtk.py rl ~/tonal-backup
```

* Plug the micro-USB cable from your laptop into the Tonal's MediaTek board (following the `tonal-freedom` BROM pin/button sequence if your board revision doesn't auto-enter BROM on USB plug).  
* **If nothing happens on USB power alone** (common on Tonal V1): with `mtkclient` still waiting, **switch the Tonal on** (Safety Warning 3). `mtkclient` catches BROM within a few seconds (on Linux, `lsusb` shows `0e8d:2000 MediaTek MT65xx Preloader`) and the Tonal's screen stays dark. If no device appears, switch it off, wait about 10 seconds and switch it on again. `device not accepting address, error -71` in `dmesg` means a poor USB connection: reseat the cable or try another USB port. Switch the Tonal off when the command finishes: every `mtkclient` command needs its own *start command → switch on → switch off* cycle.  
* Wait for the full partition dump to finish. **It is slow:** about 30 GB, mostly `userdata` (~25 GiB), at roughly 3 MB/s, so plan for 2.5–3 hours. To get the small partitions safe first, you can dump everything except `userdata` (`python3 mtk.py rl ~/tonal-backup --skip userdata`, ~4 GB, ~25 min), then `userdata` on its own straight to an external drive (`python3 mtk.py r userdata /media/<drive>/userdata.bin`).  
* **Verification:**  
  1. Run `ls -lh ~/tonal-backup/boot.bin` and verify `boot.bin` exists and is 16MB. Better, save the partition table (`python3 mtk.py printgpt > ~/tonal-backup-gpt.txt`) and check that **every** file's size equals its partition's `Length` exactly.  
  2. Record checksums (`cd ~/tonal-backup && sha256sum -- *.bin > SHA256SUMS`), copy the entire `~/tonal-backup` folder (plus `userdata.bin`) to a second safe drive, and run `sha256sum -c SHA256SUMS` on the copy before continuing.  
  3. Prove reads are repeatable: read `boot` once more to a different path (`python3 mtk.py r boot ~/boot-check.bin`) and confirm its SHA-256 matches `boot.bin`.  
* **`userdata` is encrypted** (Android full-disk encryption), so `userdata.bin` looks like random data with no filesystem signature. That is expected. Its key lives in the crypto footer in the `metadata` partition: keep `metadata.bin` with it, and only ever restore the two together, to the same Tonal.  
* **Optional:** the eMMC boot areas (MediaTek preloader) are not part of `rl`. Read them with `mkdir -p ~/tonal-boot-areas` and then `python3 mtk.py rf ~/tonal-boot-areas/boot1.bin --parttype boot1` (and the same with `boot2`). Keep them, but **never write them back**.

## **4\. Patch `boot.bin` with Magisk v27.0**

* Copy `~/tonal-backup/boot.bin` to a working copy (`cp ~/tonal-backup/boot.bin ~/boot-to-patch.img`) — never touch your original backup.  
* **Recommended (matches the upstream [`tonal-freedom`](https://github.com/sedwardsnowden-hub/tonal-freedom) guide):** patch with voided404's `patcher.sh` (from [`voided404/MagiskScripts`](https://github.com/voided404/MagiskScripts)), run as root from a Debian/Ubuntu machine in a folder containing your `boot.bin` (or a copy named `boot.img`). It downloads **Magisk v27.0** if not already present, patches the image, and writes **`boot.patched.img`** plus a `start.adb.sh` helper (see Step 5). Flash `boot.patched.img` instead of `magisk_patched.img` below if you use this route. The patched image is built for `arm64-v8a` / SDK 23 and keeps dm-verity and forced encryption, so your `userdata` stays encrypted.
  - This patched image does more than plain Magisk: at boot it injects your ADB public key (so you usually skip the on-screen "Allow USB debugging?" prompt), clears the device-owner/kiosk-launcher policy that locks the tablet into the stock app, and sets **SELinux permissive**. The upstream guide recommends restoring SELinux to enforcing once your setup is complete; Swonal's own boot scripts do not require permissive mode.
* **Alternative (manual):** patch `boot-to-patch.img` on an Android phone with Magisk v27.0 installed ("Select and Patch a File"), which outputs `magisk_patched.img`. This installs Magisk only — it does **not** inject an ADB key or clear the kiosk lock, so expect to finish by hand (Step 5, "If the Tonal still boots into the normal Tonal app").  
* **Patching on a Raspberry Pi 5:** its default kernel uses 16 KB memory pages and Magisk's tools crash (`Segmentation fault ./magiskboot unpack`). Add `kernel=kernel8.img` under `[all]` in `/boot/firmware/config.txt`, reboot, and check `getconf PAGESIZE` prints `4096` before patching.  
* Re-connect in BROM mode (the same way as for the backup) and flash the patched boot image to the `boot` partition:

```
python3 mtk.py w boot ~/magisk_patched.img
```

* **If the patched boot fails** (boot loop or black screen), restore your original the same way: enter BROM and run `python3 mtk.py w boot ~/tonal-backup/boot.bin`. `w` looks `boot` up in the partition table and writes only within that partition; BROM lives in the chip's ROM, so a failed or interrupted write can simply be repeated. Consider rehearsing this once **before** flashing the patch: write your original `boot.bin` back (identical bytes), read it back with `python3 mtk.py r boot ~/boot-check.bin`, and confirm the SHA-256 still matches. That proves the restore path works on your unit.  
* **Do not run `python3 mtk.py wl ~/tonal-backup` on the backup folder as-is.** `wl` writes each file to the partition named after it, and the folder also holds `gpt.bin` / `gpt_backup.bin` (written at address 0, over the partition table) and other non-partition files. For a multi-partition restore, copy only the images you mean to restore into a new folder, and never include the boot areas.

## **5\. Boot Up, Unlock Kiosk Mode & Enable Persistent ADB**

* If you used the AC-on flow (Safety Warning 3), **flip the power switch off and unplug the AC cord before opening the service door.** Unplug your laptop's micro-USB cable from the Tonal board, close and secure the service door, then plug the Tonal AC cord back in and flip the power switch on. With no `mtkclient` command waiting, the Tonal boots normally.  
* Once booted, reconnect your laptop via USB. If you patched with `patcher.sh`, run the `start.adb.sh` it generated: it exports `ADB_VENDOR_KEYS` pointing at the keypair embedded in your patched image and restarts the local ADB server, so the tablet authorizes your computer without an on-screen tap. The patched image's boot service also clears the device-owner kiosk lock and drops you to the launcher on its own. If any of that didn't happen (e.g. you used the manual Magisk route), do it by hand with the steps below — install the **Magisk v27.0 APK**, confirm the device-owner kiosk lock is gone, and enable **ADB over Wi-Fi** on port `5555`.  
* **If the Tonal still boots into the normal Tonal app:** on at least one Tonal V1 (Android 6.0 user build) the patch's `bypass_kiosk` service never starts (`dmesg` shows `cannot setexeccon('u:r:su:s0')`), so there is no kiosk bypass and no automatic ADB key. Magisk itself is installed; finish by hand:
  1. Switch the Tonal off and on once more. On the second boot Android shows **"Allow USB debugging?"** for your computer: tick **Always allow from this computer** and tap OK.
  2. `adb install Magisk-v27.0.apk`, open Magisk on the Tonal and accept its "additional setup" (it reboots).
  3. Run `adb shell su -c id` and grant the prompt on the Tonal. If the prompt ignores taps, the Tonal app's overlay is triggering Magisk's tapjacking protection: turn off *Magisk → Settings → Superuser → Tapjacking protection*, grant, then turn it back on. If `su` is refused instantly, an earlier timed-out prompt saved a *deny*: switch **Shell** on in Magisk's Superuser tab.
* **Approve your computer's ADB key over USB before switching to Wi-Fi.** Restarting `adbd` (which `adb tcpip 5555` also does) can leave even already-approved computers stuck as `unauthorized` until the next reboot. With the key approved and saved, restart `adbd` as root from a small script started with `nohup`, so the restart isn't cut off when `stop adbd` ends your shell (Magisk can end background work when the `su` session closes; if a plain `stop adbd && start adbd` is cut off after `stop`, ADB stays off until a reboot):

```
adb install Magisk-v27.0.apk
printf 'setprop service.adb.tcp.port 5555\nstop adbd\nsleep 2\nstart adbd\n' > wifi-adb.sh
adb push wifi-adb.sh /data/local/tmp/wifi-adb.sh
adb shell "su -c 'nohup sh /data/local/tmp/wifi-adb.sh >/dev/null 2>&1 &'"
```

* **Verification:** Disconnect the USB cable and run `adb connect <TONAL_LAN_IP>:5555` followed by `adb shell "su -c id"`. Confirm it returns `uid=0(root)`.
* **Why Wi-Fi ADB doesn't survive a reboot by itself:** the V1's `/data` is encrypted (`ro.crypto.state=encrypted`), and `adbd` starts before it is unlocked. Early in each boot `adbd` therefore sees neither your saved keys (you may see the "Allow USB debugging?" prompt again) nor `persist.*` properties, so `setprop persist.adb.tcp.port 5555` has no effect. Restarting `adbd` once boot has completed fixes both; the Phase 3 installer's boot script does exactly that.

# **Phase 2: Freeze Tonal OTA Updates & Verify Motor Firmware**

## **1\. Disable Tonal's Automatic OTA Updater**

To prevent Tonal from silently overwriting your patched `boot` partition or flashing an unverified motor-controller firmware over Wi-Fi, disable the updater packages via root shell:

```
adb shell "su -c 'pm list packages | grep -iE \"tonal|innocomm|riptlabs\"'"
```

There is no `com.tonal.ota` on a Tonal V1. What updates a V1, and what else runs as a system app:

| Package | What it does | Suggested |
|---|---|---|
| `com.innocomm.otaupdate` | **System OTA** ("AOSPUpdater"): downloads `/cache/update.zip` and installs it through recovery, which would replace your patched `boot` | disable |
| `com.tonal.apkupdater` | Updates Tonal's apps | disable |
| `com.tonal.fieldservice` | Remote support; holds `RECOVERY` and `INSTALL_PACKAGES`, so it can install updates too | disable |
| `com.tonal.mcb.client.firmwareclient` | Motor-board firmware updater | disable once you've read your board's firmware (step 2) |
| `com.tonal.apps.machineclient2.beta` | The stock Tonal app | keep for Stock Mode |
| `com.riptlabs.mcb.service` | Stock motor service (owns `/dev/ttyACM0`) | the daemon takes it over in Phase 3 |
| `com.tonal.tonallauncher` | Launcher and **Device Owner** with the `wipe-data` policy: it can factory-reset the Tonal, which erases `/data` (Magisk app, boot scripts, Swonal's database) | keep; back up Swonal data off the device |

```
adb shell "su -c 'pm disable com.innocomm.otaupdate; pm disable com.tonal.apkupdater; pm disable com.tonal.fieldservice'"
adb shell "su -c 'pm list packages -d'"          # confirm
# Undo any of them: pm enable <package>
```

The stock Tonal app still opens with these disabled.

(Optional Defense-in-Depth): Add a router/DNS block rule (or block outbound WAN traffic for the Tonal's MAC address while allowing LAN access to your home server and Spotify) so the Tonal can still talk to your local server and Spotify without ever reaching Tonal's OTA servers. If your router can't do per-device blocking, the same can be done on the Tonal itself: an `iptables`/`ip6tables` chain hooked into Android's (empty, OEM-reserved) `oem_out` chain that allows your LAN subnet and multicast and rejects everything else, applied from a Magisk `service.d` script. Use `iptables -w`: Magisk runs `service.d` while `netd` is still building its chains, and without `-w` rules can silently fail to apply. Note that blocking the internet also blocks Spotify, Swocial (Nostr) and the one-time voice-model download.

## **2\. Verify `/dev/ttyACM0` & Motor Firmware `5.2.18.0`**

Before installing the daemon, confirm the serial node exists and stop the stock Tonal app temporarily to inspect the motor controller announcement:

```
adb shell "su -c 'ls -l /dev/ttyACM0'"
```

* **Verification:** Confirm `/dev/ttyACM0` is present (`crw-rw---- 1 system system` or `root`).

You can read your motor board and firmware without touching the motor link:

```
adb shell "cat /sys/bus/usb/devices/*/product"      # e.g. 500-0104_004 = part 500-0104, revision 004
adb shell "su -c 'ls /data/data/com.riptlabs.mcb.service/app_tonal-clientlogs-stream-firehose-cache/KinesisRecorder/'"
```

The stock motor service logs `MCB Device: <part>_rev<rev>  FW: <version>` at every start into that cache (base64-encoded JSON lines). It also contains your Tonal username and device serial numbers, so don't paste it anywhere public. Listening on `/dev/ttyACM0` instead only shows the firmware while the board is *unpaired*: the version announcement stops once the stock service (or the daemon) has paired with it. Reported so far: board `500-0104_rev004` with firmware `5.2.18.0` on two V1s.

# **Phase 3: Automated On-Device Swonal Installation (Recommended)**

Once Wi-Fi ADB (`:5555`) is active from Phase 1/2, you do **not** need a separate home server or manual Magisk scripts. Run the automated installer from your laptop:

```bash
./scripts/install-device.sh --target <TONAL_LAN_IP>:5555 --kiosk-apk /path/to/swonal-kiosk-vX.Y.Z.apk
```

*(Alternatively, copy the downloaded APK to `packages/device-assets/swonal-kiosk.apk` for automatic discovery without `--kiosk-apk`.)*

This automatically installs **Termux**, **Swonal Native Kiosk APK** (Standalone-First mode with embedded SQLite, `:53013` LAN Companion Web UI, and GeckoView ESR), **`librespot-aarch64`** (`99-swonal-librespot.sh`), and **`tonal-daemon`** (`98-swonal-daemon.sh`). Optionally pass `--server-url http://<SERVER_IP>:3000` only if pairing an external sync server.

The installer also grants the Swonal Kiosk **permanent root in Magisk** (no prompt). The kiosk uses it to hand the motor between Swonal and the stock app and for its in-app updater. On every boot the kiosk hands the motor to the daemon only if the daemon is installed and **Application Settings → Admin & System → Take over motor on boot** is on (the default); otherwise it leaves stock Tonal alone and shows a notice. To go back to stock later, follow *Going back to stock Tonal by hand* in [SECURITY.md](SECURITY.md) (setting off, daemon boot scripts removed, `pm enable com.riptlabs.mcb.service`, then reboot). Termux doesn't need a tap on the screen to finish its first-run setup: `adb shell am start -n com.termux/.app.TermuxActivity` starts it remotely.

---

# **Reference: Manual On-Device Installation (`swolectl` + `librespot` + `tonal-daemon`)**

*(Use these steps only to debug or customize what `install-device.sh` does. They reproduce its layout: the daemon lives in `/data/swonal/packages/tonal-daemon`, and its boot script is `/data/adb/service.d/98-swonal-daemon.sh`. Run commands from the repo root on your laptop unless a step says otherwise.)*

## **1\. Sideload Termux & the Kiosk**

```
adb install packages/device-assets/termux-android5-v0.119.0-beta.3.apk
adb install path/to/swonal-kiosk.apk
adb shell am start -n com.termux/.app.TermuxActivity   # first run bootstraps Termux; no tap needed
```

## **2\. Push `tonal-daemon` (with its bundled `swolectl`)**

`swolectl` ships inside the repo (`packages/tonal-daemon/swolectl/`), patched for Python 3.8, so it is **not** installed from pip.

```
adb shell mkdir -p /data/local/tmp/daemon-sync
adb push packages/tonal-daemon/src packages/tonal-daemon/swolectl \
  packages/tonal-daemon/start-daemon.sh packages/tonal-daemon/requirements-termux-py38.txt \
  /data/local/tmp/daemon-sync/
adb push packages/tonal-daemon/config.example.yaml /data/local/tmp/daemon-sync/config.yaml
adb shell "su -c 'mkdir -p /data/swonal/packages/tonal-daemon && cp -r /data/local/tmp/daemon-sync/. /data/swonal/packages/tonal-daemon/ && chown -R 0:0 /data/swonal && chmod 0600 /data/swonal/packages/tonal-daemon/config.yaml'"
```

Edit `/data/swonal/packages/tonal-daemon/config.yaml`. For a standalone install, set `daemon.host: "127.0.0.1"`. If you keep `0.0.0.0` so a home server can reach it, set `daemon.api_token`.

## **3\. Install the Python Dependencies Inside Termux**

Termux's Python on the V1 is 3.8.0. The pinned, pure-Python requirements avoid Rust and Cython builds on the device. Run them **as the Termux user**, not as root:

```
TUID=$(adb shell "su -c 'stat -c %u /data/data/com.termux/files'" | tr -d '\r')
adb shell "su $TUID -c 'PREFIX=/data/data/com.termux/files/usr HOME=/data/data/com.termux/files/home TMPDIR=/data/data/com.termux/files/usr/tmp LD_LIBRARY_PATH=/data/data/com.termux/files/usr/lib PATH=/data/data/com.termux/files/usr/bin:\$PATH \
  pkg install -y python && pip install --upgrade \"pip<25\" wheel && pip install --no-cache-dir --no-build-isolation -r /data/swonal/packages/tonal-daemon/requirements-termux-py38.txt'"
```

## **4\. Run the Read-Only `swolectl` Hardware Check**

Release the serial port from the stock motor service and the stock Tonal app (`com.tonal.apps.machineclient2.beta`), then listen for 5 seconds without sending anything:

```
adb shell
su
pm disable com.riptlabs.mcb.service
am force-stop com.riptlabs.mcb.service
am force-stop com.tonal.apps.machineclient2.beta
export PATH=/data/data/com.termux/files/usr/bin:$PATH LD_LIBRARY_PATH=/data/data/com.termux/files/usr/lib PYTHONHOME=/data/data/com.termux/files/usr
cd /data/swonal/packages/tonal-daemon
python3 -c "from swolectl.cli import main; main()" --port /dev/ttyACM0 --seconds 5
```

* **Verification:** Look for a line like `firmware=5.2.18.0 part=... serial=...`, followed by `type=0x....` frame counts. The board only announces its firmware while it is **unpaired** (see Phase 2, step 2). If you see frame counts but no `firmware=` line, the board is already paired; the firmware you read from the stock service's logs still applies. Compare the part number with your own Phase 2 reading. The USB product string (e.g. `500-0104_004`) and the part number in the announcement are not necessarily the same, and `config.example.yaml`'s `expected_board` is only an example.
* To give the motor back to stock Tonal afterwards, follow *Going back to stock Tonal by hand* in [SECURITY.md](SECURITY.md).

## **5\. Smart Handle / Bar MAC Addresses (Optional)**

There is no built-in handle scanner. Find the MAC addresses of your Smart Handles and Bar Control Module with any BLE scanner app on your phone (press a button on each one so it advertises), then fill in the `bluetooth:` section of `config.yaml` (`handle_left_mac`, `handle_right_mac`, `bar_control_mac`, `gatt_characteristic_uuid`). The BLE listener needs `bleak`, which isn't in the Termux requirements, so without it the daemon runs without handle buttons.

## **6\. `librespot` (Optional, for Tonal Speakers)**

```
adb push packages/device-assets/librespot-aarch64 /data/local/tmp/librespot
adb shell "su -c 'mkdir -p /data/local/bin /data/local/librespot-cache && mv /data/local/tmp/librespot /data/local/bin/librespot && chown 0:0 /data/local/bin/librespot && chmod 0755 /data/local/bin/librespot'"
```

You don't start `librespot` yourself. `tonal-daemon` supervises it (`--backend pipe`, advertised as **"Tonal Speakers"**) and streams audio to the kiosk once you pair Spotify in the kiosk. `install-device.sh` also installs the ALSA config (`/data/local/alsa`), a systemless Magisk DNS module (`/data/adb/modules/swonal-dns`) and `/data/adb/service.d/99-swonal-librespot.sh`, which sets up the multicast route for Spotify Connect discovery. If you need those pieces, rerun the installer with `--skip-daemon` rather than copying them by hand.

# **Phase 4: Auto-Start on Boot via Magisk `service.d`**

The repo's `start-daemon.sh` *is* the boot script. Install it under `service.d`:

```
adb shell "su -c 'cp /data/swonal/packages/tonal-daemon/start-daemon.sh /data/adb/service.d/98-swonal-daemon.sh && chown 0:0 /data/adb/service.d/98-swonal-daemon.sh && chmod 0700 /data/adb/service.d/98-swonal-daemon.sh'"
adb shell "su -c 'sh /data/adb/service.d/98-swonal-daemon.sh'"   # start it now without rebooting
```

At every boot it:

1. keeps Wi-Fi ADB on port `5555` and restarts `adbd` once boot has completed (see *Why Wi-Fi ADB doesn't survive a reboot by itself* in Phase 1)
2. disables and stops `com.riptlabs.mcb.service`, force-stops the stock Tonal app, and restricts `/dev/ttyACM0` to `root` (`0600`)
3. starts `python3 -m src.main` from `/data/swonal/packages/tonal-daemon`, logging to `/data/swonal/daemon.log` (rotated at 5 MB)

`install-device.sh` additionally installs `/data/adb/service.d/00-swonal-adbd.sh` and `/data/adb/post-fs-data.d/00-swonal-adbd.sh`, which keep Wi-Fi ADB alive and suppress the stock motor service earlier in boot. Remove all of these scripts when going back to stock (see [SECURITY.md](SECURITY.md)).

* **Verification:** Reboot (`adb reboot`), wait about 60 seconds, reconnect with `adb connect <TONAL_LAN_IP>:5555`, and run `adb forward tcp:8765 tcp:8765 && curl -s http://127.0.0.1:8765/health` on your laptop (this works even when the daemon listens only on `127.0.0.1`). Confirm it returns `"status": "ok"` and `"mock_mode": false`, and that the kiosk shows `TONAL CDC 30Hz`. If not, check `/data/swonal/daemon.log`.
