# Swonal Beginner's Setup Guide (Zero Experience)

This is the plain-language, hand-holding version of installing Swonal on a rooted Tonal V1. It explains every step in everyday words and tells you exactly what to type and what you should see. For terse command references and deep troubleshooting, the companion [RUNBOOK](../RUNBOOK-Tonal%20V1%20Rooting%20&%20On-Device%20Setup%20Guide.md) is the source of truth — this guide points you to it where you need it.

---

## ⚠️ Please read this first — is this project right for you?

Let's be honest with each other before you spend a weekend on this.

This is **not** like installing a phone app. To get Swonal running you will:

1. **Open up your Tonal** with special screwdriver bits (there are dangerous high-voltage parts inside).
2. **Re-flash the tablet's startup software** from a laptop — if a step goes wrong, the tablet can stop turning on until you restore your backup.
3. **Control a motor that can pull up to 200 lb** with beta software that comes with *no warranty*.

None of this is impossible for a careful first-timer, but two parts are genuinely risky: **opening the cabinet** (high voltage) and **flashing** (you can temporarily "brick" the tablet). If either of those makes you nervous, it is completely reasonable to ask a tech-savvy friend to sit with you for Phases 2 and 3. Everything after that is safe and easy.

> [!CAUTION]
> **Motor safety — this never changes.** Always start with a light weight (5–15 lb). Before lifting anything heavy, test that the physical buttons on your handles work and that the on-screen **WEIGHT OFF** button instantly drops the resistance. Never leave weight engaged when you walk away. You are responsible for your own safety and your hardware.

> [!CAUTION]
> **Electrical safety.** The inside of a Tonal has high-voltage components. **Always switch the power off at the Tonal and unplug the wall cord before you open the cabinet.** Only touch the small Android tablet board on the door. If you are not sure, stop and get help.

**How long will this take?** Plan for a relaxed weekend. The single longest step is a ~3-hour backup that mostly runs by itself.

---

## What you are building (the big picture)

Your Tonal has a small Android tablet inside it that normally only runs Tonal's own locked-down app. You are going to:

- **Phase 1–2: "Root" the tablet.** This unlocks it so it can run other apps. You do this once, with a laptop plugged into the tablet.
- **Phase 3: Install Swonal.** One command from your laptop copies everything onto the tablet.
- **Phase 4: Set it up and work out.** Create your profile, test safety, done.

You'll use two devices throughout:

- **Your "helper computer"** — a laptop or Raspberry Pi running Linux. You only need this for the setup; once Swonal is installed it is no longer required.
- **Your Tonal** — the gym on your wall.

They talk to each other over a USB cable at first, then over your home Wi-Fi.

---

## A tiny bit of vocabulary (so the rest makes sense)

You don't need to understand these deeply — just recognize the words.

| Word | What it means in plain English |
|---|---|
| **Terminal** | A text window where you type commands instead of clicking buttons. We'll open one and paste things into it. |
| **Command** | A line of text you type (or paste) and press Enter to run. |
| **Root** | Full "owner" access to the tablet, so it can run your software instead of only Tonal's. |
| **Flash** | To write new startup software onto the tablet. |
| **Backup** | A complete copy of the tablet's original software, saved on a drive. **This is your undo button.** If anything breaks, you put this back and the Tonal returns to normal. |
| **ADB** | A tool that lets your helper computer send commands to the tablet. |
| **Boot USB** | A USB stick you start your helper computer from, so it runs Linux without changing the computer's normal setup. |

> [!TIP]
> Whenever this guide shows a box of text like `this`, that's something to type or paste into the Terminal, then press Enter. Copy it exactly.

---

## Shopping list

Gather these before you start. Links and exact model suggestions are in the [RUNBOOK Prerequisites](../RUNBOOK-Tonal%20V1%20Rooting%20&%20On-Device%20Setup%20Guide.md#prerequisites).

**Tools:**
- A **security Torx bit set** (the screws inside a Tonal need special star-shaped bits) and a screwdriver handle for them.
- A **micro-USB cable that carries data** (many charging cables are power-only and will not work — see the test in Phase 2).

**Your helper computer — pick one:**
- **Easiest: a Raspberry Pi 4 or 5** (a tiny $60–80 computer). It does *everything* in this guide with the fewest surprises.
- **Or: any Windows/Mac/Linux laptop**, which you'll temporarily boot from a USB stick (see the next section).

**USB sticks / drives:**
- One **USB stick, 8 GB or larger**, to turn into your "boot USB" (only if you're using a laptop, not a Pi).
- One **separate external drive** (USB stick or portable drive) with **at least 40 GB free**, to hold your backup. ⚠️ This must be a *different* drive from the boot USB.

**Downloads (your helper computer, later steps tell you when):**
- `swonal-kiosk.apk` — the Swonal app, from the [Releases page](https://github.com/brombomb/swonal-ui/releases).
- The rooting tools (`mtkclient`, `patcher.sh`, Magisk) — the guide fetches these when needed.

---

## Phase 0 — Set up your helper computer

You need a computer running **Linux** to do the rooting. Don't worry — you do not have to erase your normal computer. Pick the path that matches what you have.

### Path A — You have a Raspberry Pi (recommended, simplest)
Install **Raspberry Pi OS** using the official **Raspberry Pi Imager** (download it on any computer, it walks you through it with pictures). When the Pi boots to a desktop, open its Terminal and run the tool-install commands in **step B4 below** — they're identical on the Pi, so just skip the Ubuntu-only boot-USB steps B1–B3. Then go to Phase 1.

> [!NOTE]
> If you have a Raspberry Pi **5** specifically, you'll do a small "4 KB page-size" fix right before the patching step (it's spelled out in Phase 2, Step 2b), or one tool will crash.

### Path B — You have a regular laptop (make a "boot USB")
You'll start the laptop from a USB stick running Ubuntu Linux, just for the setup. Your laptop's own files and system are left completely untouched.

**B1. Download Ubuntu.** On your laptop, go to **ubuntu.com** and download **Ubuntu Desktop LTS** (a file ending in `.iso`). It's large; let it finish.

**B2. Flash Ubuntu onto the USB stick.** Download and install **balenaEtcher** (free, works on Windows/Mac/Linux, very beginner-friendly). Open it:
- Click **Flash from file** → pick the Ubuntu `.iso`.
- Click **Select target** → pick your 8 GB USB stick. ⚠️ Double-check you picked the stick, not your hard drive — this erases whatever you choose.
- Click **Flash** and wait.

**B3. Start the laptop from the USB stick.**
- Leave the stick plugged in and restart the laptop.
- As it turns on, tap the **boot-menu key** repeatedly. It's usually **F12**, sometimes **Esc**, **F11**, or **F9** — the startup logo often shows which. (On a Mac, hold the **Option** key instead.)
- A small menu appears. Choose the entry with your USB stick's name (often starting with **UEFI:**).
- When Ubuntu loads, choose **"Try Ubuntu"** (not "Install") so nothing on your laptop is changed.
- Connect to your Wi-Fi using the network icon in the top-right corner.

> [!TIP]
> If the USB stick doesn't appear in the boot menu, restart, enter "BIOS/Setup" (often **F2** or **Del** at startup), find **Secure Boot**, turn it **off**, save, and try again.

**B4. Open a Terminal and install the tools.** Open a Terminal (on Ubuntu, press the **Super key** — the Windows/⌘ key — and type `terminal`; on Raspberry Pi OS, click the terminal icon in the top bar). Paste these lines **one block at a time** (copy, paste, press Enter, wait for it to finish):

```bash
sudo apt update
sudo apt install -y git python3-pip libusb-1.0-0 android-tools-adb
```

(That installs `git`, Python's package tool, a USB library, and **`adb`** — the Android tool you'll use from Phase 2, Step 3 onward to talk to the tablet. If `android-tools-adb` isn't found, try `sudo apt install -y adb` instead.)

```bash
git clone https://github.com/bkerler/mtkclient --recursive
cd mtkclient
sudo pip install -r requirements.txt --break-system-packages
```

(There's no separate "install" step — you'll run the tool straight from this folder with `python3 mtk.py`.) Then install the rules that let your laptop see the Tonal, and switch off a background program that would otherwise grab the connection:

```bash
sudo cp Setup/Linux/*.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo systemctl stop ModemManager 2>/dev/null || sudo pkill -f ModemManager
```

> [!IMPORTANT]
> A "Try Ubuntu" stick **forgets everything when you restart it.** That's fine, but it means: (1) keep your Tonal **backup on the separate external drive**, never on this stick, and (2) if you have to restart, you'll redo step B4. To avoid that, you can make a "persistent" stick with a tool called **Rufus** (Windows) or **Ventoy** — optional, see the [RUNBOOK flashing-machine notes](../RUNBOOK-Tonal%20V1%20Rooting%20&%20On-Device%20Setup%20Guide.md#choosing-your-flashing-machine-x86-pc-vs-raspberry-pi-live-usb).

---

## Phase 1 — Open the Tonal and connect it

> [!CAUTION]
> Power **off** the Tonal and **unplug the wall cord** before opening it. There are high-voltage parts inside. Only the small tablet board on the door is safe to touch.

1. Turn the Tonal off and unplug it from the wall.
2. Using your security Torx bits, remove the service panel to reach the small Android tablet board. Go **slowly** so you don't strip the screws. (The upstream [tonal-freedom GUIDE](https://github.com/sedwardsnowden-hub/tonal-freedom) has photos of exactly where the panel and screws are on a V1.)
3. Find the **micro-USB port** on the tablet board and plug your data cable into it. Route the cable out of the cabinet so the panel can close later without pinching it.
4. Plug the other end into your helper computer.

Leave the Tonal's wall power **off** for now.

> [!IMPORTANT]
> **The "switch on while it waits" trick.** On most Tonal V1s, the tablet board does **not** wake up from the USB cable alone. In the next phase you'll start a command on your computer *first*, and only **then** switch the Tonal on — the command catches the tablet in the split second it powers up. Switching the machine on also powers the motor, so before you do: close and secure the service door (with the cable routed out), fold both arms fully in, and keep your hands and body clear of the arms. Switch the Tonal **off** again as soon as each command finishes.

---

## Phase 2 — Make your backup, then unlock the tablet

This is the careful part. Take it one step at a time. **Nothing is permanent until you flash in Step 2 — and even then, your backup undoes it.**

> [!NOTE]
> **About `mtk.py`:** the commands below use `python3 mtk.py`, the backup/flash tool you installed in Phase 0. Run them from inside the `mtkclient` folder you downloaded (type `cd ~/mtkclient` first if you opened a fresh Terminal).

### Step 1 — Back up everything (your undo button)
Plug in your **separate external drive**. First find out where it's **mounted** (the folder you reach its files through):

```bash
lsblk -o NAME,SIZE,LABEL,MOUNTPOINT
```

Find your drive by its **SIZE** and look at the last column, `MOUNTPOINT`:

- If it shows a path (for example `/media/ubuntu/Seagate Backup Plus Drive`, the drive used in the commands below), that's your mount point — use it below.
- If it's **blank**, the drive isn't mounted. Open the **Files** app and click the drive in the left sidebar once (that mounts it), then run the `lsblk` line again. Or mount it from the terminal — replace `sdb1` with your drive's entry from the `NAME` column:
  ```bash
  udisksctl mount -b /dev/sdb1
  ```
  It prints `Mounted /dev/sdb1 at /media/ubuntu/...` — the path after "at" is your mount point.

> [!IMPORTANT]
> Use the **mount point** (a path like `/media/ubuntu/Seagate Backup Plus Drive`), not the device name (`sdb1`). Pointing the backup at a device name fails with "No such file or directory".

> [!IMPORTANT]
> **The commands below are written for a mount point that contains spaces** (`/media/ubuntu/Seagate Backup Plus Drive`), so the whole path is wrapped in **double quotes** — this is required whenever a path has spaces, or the command breaks into pieces. If your own mount point has **no** spaces, the quotes do no harm; keep them or remove them, your choice. If it *does* have spaces, always quote it.

Now start the backup, replacing `/media/ubuntu/Seagate Backup Plus Drive` with your own mount point if it differs (don't create the `tonal-backup` folder yourself — the tool makes it):

```bash
python3 mtk.py rl "/media/ubuntu/Seagate Backup Plus Drive/tonal-backup"
```

- The tool will print that it is **waiting for the device**. *Now* switch the Tonal **on** (arms folded in, door closed — see the warning above). Within a few seconds it catches the tablet and starts copying. The Tonal's screen stays dark; that's normal.
- This backup is **big (~30 GB) and slow (about 3 hours)**. Let it run. It's mostly your saved workout data.
- If nothing happens, switch the Tonal off, wait ~10 seconds, and switch it on again while the command is still waiting.

**Verify the backup is good (please don't skip — a bad backup you trust is worse than none):**

```bash
ls -lh "/media/ubuntu/Seagate Backup Plus Drive/tonal-backup/boot.bin"
```

That file should exist and be **16 MB**. Then make checksums and copy the whole folder to a **second safe place** (another drive, or your normal computer):

```bash
cd "/media/ubuntu/Seagate Backup Plus Drive/tonal-backup"
sha256sum -- *.bin > SHA256SUMS
```

> [!IMPORTANT]
> Always back up to the **big external drive**, never to the Ubuntu boot stick — the stick is too small and partly lives in memory, so it will fill up and fail. And keep **two copies** of the finished backup. This folder is the only thing that can un-break your Tonal.

Switch the Tonal **off** now (each `mtk.py` command needs its own *start command → switch on → switch off* cycle).

### Step 2 — Patch and flash (the "point of no return" — but reversible)
You'll now make a modified copy of one startup file and write it to the tablet. This is the step that can temporarily stop the Tonal from booting — but your backup fixes that, so stay calm.

**2a. Make a working copy** of the `boot.bin` from your backup (never touch the original):

```bash
cp "/media/ubuntu/Seagate Backup Plus Drive/tonal-backup/boot.bin" ~/boot.bin
```

**2b. Patch it.** Download the patch tool, put your copy next to it, and run it. It downloads Magisk v27.0 automatically and produces two files, `boot.patched.img` and `start.adb.sh`:

```bash
cd ~
git clone https://github.com/voided404/MagiskScripts
cp ~/boot.bin ~/MagiskScripts/boot.bin
cd ~/MagiskScripts
sudo bash patcher.sh
```

> [!NOTE]
> **If you're on an x86 laptop** (not a Raspberry Pi), run this once *before* `patcher.sh`, or the patch tool can't run:
> ```bash
> sudo apt install -y qemu-user-static binfmt-support
> ```
> **If you're on a Raspberry Pi 5**, do the 4 KB page-size fix first: add the line `kernel=kernel8.img` under `[all]` in `/boot/firmware/config.txt`, reboot, then check that `getconf PAGESIZE` prints `4096`. Otherwise the patch tool crashes.
>
> **No Linux patch tool working?** You can instead patch `~/boot.bin` on an Android **phone** with the Magisk v27.0 app ("Select and Patch a File"); it produces `magisk_patched.img`. If you go this route, you'll do the "finish by hand" steps in 2d.

**2c. Flash the patched file onto the tablet.** Go back to the mtkclient folder, start the write command, then switch the Tonal on when it waits:

```bash
cd ~/mtkclient
python3 mtk.py w boot ~/MagiskScripts/boot.patched.img
```

(If you used the phone route in the note above, flash `~/magisk_patched.img` instead.) When it finishes, switch the Tonal **off**.

> [!TIP]
> **Your undo button, in one command.** If the Tonal ever won't start normally after flashing, just write your original back — it returns to exactly how it was:
> ```bash
> python3 mtk.py w boot "/media/ubuntu/Seagate Backup Plus Drive/tonal-backup/boot.bin"
> ```

**2d. Close up and power on normally.** Switch the Tonal off and unplug the wall cord, unplug the USB cable from the tablet board, close and secure the service door, then plug the Tonal back in and switch it on. It should boot normally. Reconnect the USB cable between the tablet board and your computer for the next step.

### Step 3 — Give your computer permission and turn on Wi-Fi access
This lets your computer send commands to the tablet, first over USB, then over Wi-Fi so you can close everything up.

**3a. Authorize your computer.** If you used the `patcher.sh` route, it already made this automatic — run the helper it created:

```bash
cd ~/MagiskScripts
bash start.adb.sh
```

**If the Tonal still boots into the normal Tonal app** (or you used the phone-patch route), authorize by hand instead:
1. Switch the Tonal off and on once more. On this boot the tablet shows **"Allow USB debugging?"** — tick **Always allow from this computer** and tap OK.
2. Install the Magisk app:
   ```bash
   adb install ~/MagiskScripts/Magisk-v27.0.apk
   ```
   The Tonal has no normal app drawer (it's a kiosk), so **open Magisk from your computer** instead of hunting for an icon:
   ```bash
   adb shell monkey -p com.topjohnwu.magisk -c android.intent.category.LAUNCHER 1
   ```
   Magisk appears on the Tonal's screen with a popup like **"Requires additional setup to finish installing."** Tap **OK** on the Tonal's touchscreen; Magisk finishes and **reboots the Tonal by itself** (wait 1–2 minutes). If the screen is hard to reach, mirror it to your computer with `./scripts/scrcpy.sh` (needs `sudo apt install -y scrcpy`).
3. Confirm you have full access:
   ```bash
   adb shell su -c id
   ```
   Tap **Grant** on the prompt that appears on the Tonal (it auto-denies after a few seconds, so be ready). If the prompt won't respond to taps, open *Magisk → Settings → Superuser*, turn **Tapjacking protection** off, grant, then turn it back on.
   - **If you instead get `denied by superuser`:** a deny was saved (you tapped Deny, or the prompt timed out). Open Magisk on the Tonal (`adb shell monkey -p com.topjohnwu.magisk -c android.intent.category.LAUNCHER 1`), go to the **Superuser** tab (shield icon), find the **Shell** entry, and turn its toggle **on**. Then re-run the command. (Reaching the screen is easiest via `./scripts/scrcpy.sh` — `sudo apt install -y scrcpy`.)

**3b. Turn on Wi-Fi access** so you no longer need the cable:

```bash
adb install ~/MagiskScripts/Magisk-v27.0.apk
printf 'setprop service.adb.tcp.port 5555\nstop adbd\nsleep 2\nstart adbd\n' > wifi-adb.sh
adb push wifi-adb.sh /data/local/tmp/wifi-adb.sh
adb shell "su -c 'nohup sh /data/local/tmp/wifi-adb.sh >/dev/null 2>&1 &'"
```

**3c. Check it worked.** First find your Tonal's **IP address** — easiest while USB is still connected, just ask the tablet:

```bash
adb shell ip addr show wlan0
```

Look for a line like `inet 192.168.1.50/24` — the number before the `/` (e.g. `192.168.1.50`) is your Tonal's IP. (No luck? Try `adb shell ip route` and read the `src 192.168.x.x`. Or open your router's admin page — `ip route | grep default` shows the router's address — and look under "Connected Devices"/"DHCP Clients".)

Now unplug the USB cable and connect over Wi-Fi, replacing the IP with yours:

```bash
adb connect 192.168.1.50:5555
adb shell "su -c id"
```

If this prints a line containing **`uid=0(root)`**, you did it — the tablet is unlocked and reachable over Wi-Fi. **Write down that IP address**; you'll use it a lot.

> [!NOTE]
> **If `adb connect` says `Connection refused`,** the tablet isn't listening on port 5555 (this setting gets wiped by any reboot — e.g. the Magisk one earlier). With the **USB cable still plugged in**, run `adb tcpip 5555` (it should say `restarting in TCP mode port: 5555`), then retry `adb connect <your-IP>:5555`. You don't have to redo this every reboot by hand — the Phase 3 installer adds a boot script that re-enables Wi-Fi ADB automatically.

### Step 4 — Stop Tonal from undoing your work
Finally, switch off Tonal's automatic updates so it can't overwrite what you just did:

```bash
adb shell "su -c 'pm disable com.innocomm.otaupdate; pm disable com.tonal.apkupdater; pm disable com.tonal.fieldservice'"
```

That's the hard part done. You can now close the cabinet (if you haven't already) — the rest happens entirely over Wi-Fi.

---

## Phase 3 — Install Swonal (the easy part!)

Now the payoff. From your helper computer's Terminal, in the folder where you downloaded the project:

1. Download `swonal-kiosk.apk` from the [Releases page](https://github.com/brombomb/swonal-ui/releases).
2. Run the one-command installer, replacing the IP with your Tonal's and the path with where the APK is:

```bash
./scripts/install-device.sh \
  --target 192.168.1.50:5555 \
  --kiosk-apk /path/to/swonal-kiosk.apk
```

That's it. The installer copies Swonal and all its helper pieces onto the tablet, sets them to start automatically every time the Tonal powers on, and launches the app. You'll see progress messages ending in a "setup complete" summary.

> [!NOTE]
> Everything runs **right on the Tonal** — no separate server needed. (There's an *optional* always-on server for power users, covered in the main [README](../README.md), but you don't need it and can add it any time later.)

**Did it work?** On the Tonal's screen you should now see the Swonal workout display. Give it a minute after the installer finishes.

---

## Phase 4 — First-time setup and your first (light!) workout

1. **Make your profile.** On the Tonal screen, tap the **gear (⚙️) → Settings**. Create your lifter profile and choose pounds or kilograms.

2. **Test safety at a light weight — do this before any real workout:**
   - Set a light weight (5–10 lb) and engage it.
   - Press **WEIGHT OFF** on screen. The resistance should drop **instantly**.
   - Press the button on your physical handle. Confirm it responds.
   - Switch to a different exercise and confirm the weight automatically releases.
   
   Only once all of these work should you trust it with heavier weight.

3. **Use your phone as a remote (optional, nice).** On a phone connected to the same Wi-Fi, open a browser and go to:
   
   ```
   http://192.168.1.50:53013/companion
   ```
   
   (your Tonal's IP, then `:53013/companion`). You can build routines and adjust weight from the couch. There's also an on-screen QR code that opens this for you.

4. **Explore the extras when you're ready:** voice control, music (Spotify and others), an AI coach, and the social feed. Each has its own guide:
   - Voice & phone microphone: [docs/HTTPS_AND_VOICE.md](HTTPS_AND_VOICE.md)
   - Everything else: the main [README](../README.md).

5. **Switching back to the normal Tonal app** anytime: tap the menu (top-right) → **"Stock Tonal UI"**. A floating button brings Swonal back. No reboot needed.

---

## If something goes wrong

Don't worry — almost everything here is recoverable, because you have your backup.

| What you see | What to do |
|---|---|
| The tablet won't start after flashing | Flash your original back with the undo command in **Phase 2, Step 2c tip**. The Tonal returns to exactly how it was. |
| The laptop can't "see" the Tonal over USB | Check it's a **data** cable (not power-only), try another USB port, and make sure you ran the `ModemManager` line in Phase 0 B4. |
| `adb: command not found` (e.g. from `start.adb.sh`) | `adb` isn't installed. Run `sudo apt install -y android-tools-adb` (or `sudo apt install -y adb`), then re-run the command. |
| The backup command fails or fills up | You pointed it at the small boot stick instead of the big external drive. Re-run it aimed at the external drive. |
| `uid=0(root)` didn't appear | Use the **"finish by hand"** steps in Phase 2, Step 3a (allow USB debugging, install Magisk, grant the prompt). |
| The Swonal app didn't appear after install | Wait a minute, then re-run the install command; double-check the IP address is right. |
| You want to fully undo everything | [SECURITY.md](../SECURITY.md) has the "Going back to stock Tonal by hand" steps. |

> [!NOTE]
> This guide is deliberately gentle and skips some rare edge cases. If a command behaves unexpectedly, the technical [RUNBOOK](../RUNBOOK-Tonal%20V1%20Rooting%20&%20On-Device%20Setup%20Guide.md) has the full detail and extra troubleshooting for every step here.

**Still stuck?** The community is friendly — join the [Swonal Discord](https://discord.gg/hApx3nkryr) and describe what you see. Copy any red error text into your message; it helps a lot.

---

## You're done 🎉

You unlocked your Tonal, put your own software on it, and kept a safe way back to normal the whole time. Start light, lift smart, and enjoy a Tonal that's finally yours.
