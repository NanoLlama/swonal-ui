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
Install **Raspberry Pi OS** using the official **Raspberry Pi Imager** (download it on any computer, it walks you through it with pictures). When the Pi boots to a desktop, you're ready — skip to Phase 1.

> [!NOTE]
> If you have a Raspberry Pi **5** specifically, do the small "4 KB page-size" fix described in [RUNBOOK Phase 1, Step 4](../RUNBOOK-Tonal%20V1%20Rooting%20&%20On-Device%20Setup%20Guide.md#4-patch-bootbin-with-magisk-v270) before the patching step, or one tool will crash. It's two lines.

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

**B4. Open a Terminal and install the tools.** In Ubuntu, press the **Super key** (the Windows/⌘ key) and type `terminal`, then open it. Paste these lines **one block at a time** (copy, paste, press Enter, wait for it to finish):

```bash
sudo apt update
sudo apt install -y git python3-pip libusb-1.0-0
```

```bash
git clone https://github.com/bkerler/mtkclient
cd mtkclient
sudo pip install -r requirements.txt --break-system-packages
sudo python3 setup.py install
```

```bash
sudo cp mtkclient/Setup/Linux/*.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo systemctl stop ModemManager 2>/dev/null || sudo pkill -f ModemManager
```

That last block installs the rules that let your laptop see the Tonal, and switches off a background program that would otherwise interfere.

> [!IMPORTANT]
> A "Try Ubuntu" stick **forgets everything when you restart it.** That's fine, but it means: (1) keep your Tonal **backup on the separate external drive**, never on this stick, and (2) if you have to restart, you'll redo step B4. To avoid that, you can make a "persistent" stick with a tool called **Rufus** (Windows) or **Ventoy** — optional, see the [RUNBOOK flashing-machine notes](../RUNBOOK-Tonal%20V1%20Rooting%20&%20On-Device%20Setup%20Guide.md#choosing-your-flashing-machine-x86-pc-vs-raspberry-pi-live-usb).

---

## Phase 1 — Open the Tonal and connect it

> [!CAUTION]
> Power **off** the Tonal and **unplug the wall cord** before opening it. There are high-voltage parts inside. Only the small tablet board on the door is safe to touch.

1. Turn the Tonal off and unplug it from the wall.
2. Using your security Torx bits, remove the service panel to reach the tablet board, exactly as shown in [RUNBOOK Phase 1, Step 1](../RUNBOOK-Tonal%20V1%20Rooting%20&%20On-Device%20Setup%20Guide.md#1-power-down--expose-the-mediatek-service-port). Go slowly so you don't strip the screws.
3. Find the **micro-USB port** on the tablet board and plug your data cable into it. Route the cable out so the panel can close without pinching it.
4. Plug the other end into your helper computer.

Leave the Tonal's wall power **off** for now. (On most V1s the board only wakes up for the next step when you switch the machine on at a specific moment — the RUNBOOK's "Safety Warning 3" explains this and how to stay clear of the arms.)

---

## Phase 2 — Make your backup, then unlock the tablet

This is the careful part. Take it one step at a time. **Nothing is permanent until you flash in Step 2 — and even then, your backup undoes it.**

### Step 1 — Back up everything (your undo button)
Plug in your **separate external drive**. In the Terminal, follow [RUNBOOK Phase 1, Step 3](../RUNBOOK-Tonal%20V1%20Rooting%20&%20On-Device%20Setup%20Guide.md#3-enter-brom-mode--back-up-your-stock-partitions). The key command saves the backup onto your external drive, for example:

```bash
python3 mtk.py rl /media/ubuntu/<your-drive-name>/tonal-backup
```

(Replace `<your-drive-name>` with what your drive is actually called — type `lsblk` to see it.)

- When the tool says it's **waiting for the device**, switch the Tonal **on**. That's what wakes the board up.
- This backup is **big (~30 GB) and slow (about 3 hours)**. Let it run. It's mostly your workout history data.
- **Do not skip the verification** in that RUNBOOK step — it's a 2-minute check that proves your backup is good. A bad backup is worse than none, because you'll trust it.
- Copy the finished backup folder to a **second safe place** (another drive, or your normal computer). You never want only one copy of your undo button.

> [!IMPORTANT]
> If the external drive isn't mounted, or you point the backup at the Ubuntu stick by mistake, it will fill up and fail (the stick is too small and partly lives in memory). Always back up to the big external drive.

### Step 2 — Patch and flash (the "point of no return", but reversible)
Now you prepare a modified startup file and write it to the tablet. The exact commands are in [RUNBOOK Phase 1, Step 4](../RUNBOOK-Tonal%20V1%20Rooting%20&%20On-Device%20Setup%20Guide.md#4-patch-bootbin-with-magisk-v270). In plain terms:

1. You make a **copy** of one file from your backup (`boot.bin`) — never the original.
2. You run a patch tool on that copy. On a **Raspberry Pi** this just works. On an **x86 laptop**, first run `sudo apt install -y qemu-user-static binfmt-support`, or do this one step on a phone instead (the RUNBOOK explains both).
3. You write the patched file onto the tablet with one command.

> [!TIP]
> If the tablet ever won't start normally after this, **don't panic** — you flash your original `boot.bin` back the same way, and it's as if nothing happened. The RUNBOOK shows the exact restore command and even suggests rehearsing it first.

### Step 3 — Turn on Wi-Fi access
Follow [RUNBOOK Phase 1, Step 5](../RUNBOOK-Tonal%20V1%20Rooting%20&%20On-Device%20Setup%20Guide.md#5-boot-up-unlock-kiosk-mode--enable-persistent-adb). This lets your helper computer talk to the Tonal **over Wi-Fi** instead of the cable, so you can close the cabinet. At the end you'll run a check that should print `uid=0(root)` — that word **root** means it worked.

### Step 4 — Stop Tonal from undoing your work
Follow [RUNBOOK Phase 2](../RUNBOOK-Tonal%20V1%20Rooting%20&%20On-Device%20Setup%20Guide.md#phase-2-freeze-tonal-ota-updates--verify-motor-firmware) to switch off Tonal's automatic updates (otherwise it could overwrite what you just did). It's a couple of copy-paste commands.

Once Step 3 confirms Wi-Fi access works, you can **power off, unplug, close the cabinet, and plug the Tonal back in normally.** The rest is done over Wi-Fi. Write down your Tonal's **IP address** (it looks like `192.168.1.50`) — you'll use it a lot. Your Wi-Fi router's device list shows it, or ask the RUNBOOK.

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
> Everything runs **right on the Tonal** — no separate server needed. (There's an *optional* always-on server for power users, in [RUNBOOK Phase 3 / README Step 2], but you don't need it and can add it any time later.)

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
| The Tablet won't start after flashing | Flash your original `boot.bin` back ([RUNBOOK Phase 1, Step 4](../RUNBOOK-Tonal%20V1%20Rooting%20&%20On-Device%20Setup%20Guide.md#4-patch-bootbin-with-magisk-v270)). The Tonal returns to normal. |
| The laptop can't "see" the Tonal over USB | Check it's a **data** cable, try another USB port, and make sure you ran the `ModemManager` line in Phase 0 B4. |
| The backup command fails or fills up | You pointed it at the small boot stick instead of the big external drive. Re-run it aimed at the external drive. |
| `uid=0(root)` didn't appear | Re-read [RUNBOOK Phase 1, Step 5](../RUNBOOK-Tonal%20V1%20Rooting%20&%20On-Device%20Setup%20Guide.md#5-boot-up-unlock-kiosk-mode--enable-persistent-adb) — there's a common "finish by hand" fallback right there. |
| The Swonal app didn't appear after install | Wait a minute, then re-run the install command; check the IP address is right. |
| You want to fully undo everything | [SECURITY.md](../SECURITY.md) has the "Going back to stock Tonal by hand" steps. |

**Still stuck?** The community is friendly — join the [Swonal Discord](https://discord.gg/hApx3nkryr) and describe what you see. Copy any red error text into your message; it helps a lot.

---

## You're done 🎉

You unlocked your Tonal, put your own software on it, and kept a safe way back to normal the whole time. Start light, lift smart, and enjoy a Tonal that's finally yours.
