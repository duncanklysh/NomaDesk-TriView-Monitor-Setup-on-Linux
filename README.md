# NomaDesk-TriView-Monitor-Setup-on-Linux (Racer Tech 34c7:9806)
A technical deployment reference for configuring the NomaDesk TriView portable triple monitor setup on Bazzite Linux (Fedora Atomic / OSTree) and other modern Linux distributions.

1. Overview & Hardware Details

NomaDesk does not provide dedicated Linux drivers on its website. However, the hardware leverages an internal USB display processor manufactured by Racer Tech Co., Ltd.
Confirmed USB Topology
Running ```lsusb``` identifies the following device hierarchy across the integrated bridge:

Internal USB Hub: 3431:6243 Corechips USB2.0 HUB
Display Controller: 34c7:9806 RACER USB PMIC
Driver Architecture
The device uses a two-tier display architecture:

Kernel Layer: Extensible Virtual Display Interface (evdi) kernel module handling virtual framebuffers.
Userspace Layer: Standalone rendering binary (usb_render.x64) that pipes pixel data over USB to the hardware PMIC.

2. Upstream Driver Download

The upstream driver package can be retrieved directly from the hardware vendor:

Download the Ubuntu Linux USB Display driver archive from: https://www.racer-tech.com/en/file-share
Extract the archive into your local home directory:
```
mkdir -p ~/Downloads/racer-install
tar -xf <archive-name>.tar.gz -C ~/Downloads/racer-install
```
Immutable OS Considerations
Bazzite Linux is an immutable OS built on Fedora Atomic / OSTree. It already ships with the signed evdi kernel module out of the box.

Required File: usb_render.x64 (a standalone binary; no extra bundled .so shared libraries are required).
Files to Ignore: evdi-install.sh, evdi.tar.gz, racer-install.sh, and service-installer.sh. Do not run these scripts, as they attempt non-atomic package management and DKMS rebuilds that are unnecessary or incompatible with Bazzite.

3. Step-by-Step Setup on Bazzite Linux

Step 1: Verify & Load Built-in EVDI Kernel Module
Confirm that the pre-installed, ublue-signed EVDI module is present:
```
modinfo evdi
```
(The module should be located at /lib/modules/.../extra/evdi/evdi.ko.xz)

Load the module manually and verify its state:
```
sudo modprobe evdi
lsmod | grep evdi
```
Step 2: Deploy the Userspace Daemon to /var/opt/racertech
On Bazzite, /opt is a symlink pointing to the writable /var/opt. Place the rendering daemon in /var/opt/racertech:

sudo mkdir -p /var/opt/racertech
sudo cp ~/Downloads/racer-install/usb_render.x64 /var/opt/racertech/usb_render
sudo chmod +x /var/opt/racertech/usb_render

Confirm correct executable permissions:
```
ls -la /var/opt/racertech/usb_render
# Expected output: -rwxr-xr-x. 1 root root ... /var/opt/racertech/usb_render
```
Step 3: Check Shared Library Dependencies
Ensure that all dynamic links resolve correctly within your current container or host runtime:h
ldd /var/opt/racertech/usb_render


Verify that **no** entries report `not found`. Standard dependencies typically include `libdrm` and `libusb`.

### Step 4: Create the Systemd Service Unit

Inspect `RacerDisplay.sh` from the extracted driver archive to determine if your hardware batch requires special startup flags:
```
```bash
cat ~/Downloads/racer-install/RacerDisplay.sh

Generate a persistent system service unit at /etc/systemd/system/racer-display.service:

sudo tee /etc/systemd/system/racer-display.service > /dev/null <<'EOF'
[Unit]
Description=RacerTech USB Display Service
After=multi-user.target display-manager.service

[Service]
ExecStartPre=/sbin/modprobe evdi
ExecStart=/var/opt/racertech/usb_render
WorkingDirectory=/var/opt/racertech
Restart=always
RestartSec=1

[Install]
WantedBy=multi-user.target
EOF
Step 5: Enable and Start the Service
Reload systemd, register the unit, and start it immediately:

sudo systemctl daemon-reload
sudo systemctl enable --now racer-display.service

Inspect the service status:h
systemctl status racer-display.service
```

Upon reaching `active (running)`, the external TriView displays should activate and register within your desktop environment's Display Settings (KDE or GNOME).

## 4. Troubleshooting Notes

* **Service Diagnostics:** If the daemon restarts in an endless loop or displays do not appear, inspect the unit logs:
```
  ```bash
  journalctl -u racer-display.service -b
```
Power Supply & Bus Limits: The TriView draws significant bus power and enumerates internally over a USB 2.0 hub (3431:6243). If monitors flicker, drop signal, or remain blank, relocate the connection from front-panel headers or unpowered hubs directly to a rear motherboard USB 3.0 / USB-C port.
X11 Display Fallback (Missing EDID): If running X11 and native display detection fails, force a standard 1080p60 mode using xrandr:
```
xrandr --newmode "1920x1080_60.00" 173.00 1920 2048 2248 2576 1080 1083 1088 1120 -hsync +vsync
xrandr --addmode <OUTPUT_NAME> "1920x1080_60.00"
```

Optional: On-Demand Hotplug Auto-Start via udev Rule
If racer-display.service is enabled at boot (systemctl enable --now racer-display.service), no udev rule is needed because usb_render stays running in the background and attaches the EVDI virtual displays automatically on hotplug.

This udev rule is only an optional optimization if you prefer usb_render to launch on-demand when 34c7:9806 is plugged in rather than running continuously at boot.

Step 1: Create the udev Rule
Create /etc/udev/rules.d/99-racer-display.rules:
```
sudo tee /etc/udev/rules.d/99-racer-display.rules > /dev/null <<'EOF'
ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="34c7", ATTR{idProduct}=="9806", TAG+="systemd", ENV{SYSTEMD_WANTS}="racer-display.service"
EOF
```
Step 2: Disable Boot Autostart and Reload Rules
Disable the service from running at boot and reload the udev configuration:
```
sudo systemctl disable racer-display.service
sudo udevadm control --reload-rules
```
Verification
Running systemctl is-enabled racer-display.service should return disabled. Unplugging and re-plugging the TriView will automatically switch systemctl status racer-display.service to active (running).

5. Note for Linux Mint / Ubuntu / Debian (Secondary Reference)
For traditional package-managed distributions requiring standard DKMS compilation:

Install development prerequisites:
```
sudo apt update && sudo apt install dkms libdrm-dev linux-headers-$(uname -r) build-essential
```
Navigate to the extracted source folder and run the native installer script:
```
cd ~/Downloads/racer-install
chmod +x *.sh && sudo ./install.sh
```
Enable and activate the configured service:
```
sudo systemctl enable --now racer-display.service
```
