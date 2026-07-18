# Qualcomm RB3 Gen 2 Vision Development Kit — Setup & SSH Guide

Board: RB3 Gen 2 Vision Kit (QCS6490)
OS: Qualcomm Linux (Yocto-based) / Ubuntu (depending on image flashed)

---

## 1. What You Need

- RB3 Gen 2 Vision Kit with 12V power supply
- USB Type-C cable (data-capable, for flashing/ADB)
- Host PC (Linux recommended; Ubuntu 20.04/22.04 works well)
- Wi-Fi network or Ethernet connection on your home LAN
- Optional: HDMI monitor, USB keyboard/mouse

---

## 2. Initial Board Setup

1. **Connect USB micro;Serial connection** from the board to your host PC.
    - to initialize connection and setup wifi on the board.  
2. **Power on** the board with the 12V adapter. Wait ~30–60 seconds for boot.
3. **Verify the board is up** from the host PC using ADB:
   ```bash
   adb devices
   ```
   You should see the device listed. If `adb` is missing:
   ```bash
   sudo apt install android-tools-adb
   ```
4. **Get a shell on the board:**
   ```bash
   adb shell
   ```

> If the board doesn't boot or you need a fresh image, download the latest
> Qualcomm Linux release for QCS6490 from the Qualcomm Linux / RB3 Gen 2
> documentation site and flash it using the QDL tool per Qualcomm's flashing
> instructions (board in EDL mode: hold F_DL button while powering on).

---

## 3. Connect the Board to Your Home Network

### Option A — Ethernet (easiest)
Plug an Ethernet cable into the board; it should get a DHCP address automatically.

### Option B — Wi-Fi (via adb shell)
```bash
adb shell

On images using NetworkManager instead:
```bash
nmcli device wifi connect --ask "YourSSID" password "YourWiFiPassword"
```

### Find the board's IP address
```bash
ip addr show wlan0    # or eth0 for Ethernet
```
Note the `inet` address, e.g. `192.168.1.32`. (Tip: reserve this IP in your
router's DHCP settings so it doesn't change.)

---

## 4. Enable and Test SSH

Most Qualcomm Linux images ship with an SSH server (openssh or dropbear)
already running. Test from your host PC:

```bash
ssh ubuntu@192.168.1.32
```

If SSH isn't running, start it from the adb shell:
```bash
systemctl enable --now sshd     # openssh
# or
systemctl enable --now dropbear # dropbear-based images
```

If root login is blocked by password policy, set a root password first from
the adb shell:
```bash
passwd
```

---

## 5. Set Up SSH Key Authentication

### 5.1 Generate a key on your host PC (skip if you already have one)
```bash
ssh-keygen -t ed25519 -C "rb3gen2"
```
Press Enter to accept the default location (`~/.ssh/id_ed25519`).

### 5.2 Copy the public key to the board

**Easiest way (if password SSH works):**
```bash
ssh-copy-id ubuntu@192.168.1.32
```

**Manual way (via adb, if SSH password login is disabled):**
```bash
# From your host PC:
adb shell "mkdir -p /home/root/.ssh && chmod 700 /home/root/.ssh"
adb push ~/.ssh/id_ed25519.pub /home/root/.ssh/authorized_keys
adb shell "chmod 600 /home/root/.ssh/authorized_keys"
```
> Note: on some images root's home is `/root` instead of `/home/root` —
> check with `adb shell "echo ~root"` and adjust paths accordingly.

### 5.3 Test key-based login
```bash
ssh root@192.168.1.32
```
You should log in without being asked for a password.

### 5.4 (Optional) Add a shortcut on your host PC
Append to `~/.ssh/config`:
```
Host rb3
    HostName 192.168.1.32
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
```
Now you can simply run:
```bash
ssh rb3
```

### 5.5 (Optional, recommended) Disable password login
Once key login works, harden the board by editing `/etc/ssh/sshd_config`:
```
PasswordAuthentication no
PermitRootLogin prohibit-password
```
Then restart SSH:
```bash
systemctl restart sshd
```

## References

- Qualcomm Linux documentation for RB3 Gen 2 (QCS6490) — docs.qualcomm.com
- RB3 Gen 2 quick start guide included with the kit
- https://docs.docker.com/engine/install/ubuntu/