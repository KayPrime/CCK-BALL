# CCK-BALL 4x6 Quick Start Guide

## 1. Ready to Use

Your keyboard is pre-flashed at the factory and ready to use.

Turn on the power switch and connect the keyboard to your device via Bluetooth.

Most users do **not** need to flash firmware.

---

## 2. Key Layout

The image below shows **Layer 0**, the default QWERTY typing layer.

The keyboard has **5 layers in total**. The additional layers are mainly used for function keys, Bluetooth controls, scrolling, and trackball functions.

- **Layer 0 – QWERTY:** Default typing layer
- **Layer 1 – Function Layer:** F1–F12 and mouse left/right click
- **Layer 2 – Bluetooth Layer:** Bluetooth profile selection, switching, and clearing paired devices
- **Layer 3 – Scroll Layer:** Trackball scrolling mode
- **Layer 4 – Snipe Layer:** Precision / special trackball functions

<aside>
⚠️

**Missing / Unassigned Keys**

Some standard keyboard keys are not assigned in the factory default keymap, including: `[ ]`, `{ }`, `-`, `_`, `=`, and `+`.

These keys are **not hidden on another layer**. If you need them, assign them to any preferred key position using **ZMK Studio**. See **Section 3 – ZMK Studio** below.

</aside>

**Default shortcuts:**

- Hold S: Precision Mode
- Hold F: Scroll Mode
- Hold MO1: Layer 1
- Hold MO2: Layer 2
- **Hold MO1 + top-row keys:** F1–F12

Hold S for low-DPI precision movement. Hold F to use the trackball for scrolling. Release the key to return to normal mode.

!CCK-1.png

---

## 3. ZMK Studio

This keyboard supports keymap customization with ZMK Studio.

Download the correct version for your computer:

- **Windows:** https://drive.google.com/file/d/1P6338MatTt39uFMxw3NWekriact5BPh_/view?usp=drive_link
- **macOS:** https://drive.google.com/file/d/1GhAaIQdMpvyJ8hni4L9thWunIjLdLdUB/view?usp=drive_link

Only install ZMK Studio if you want to customize the keymap.

---

## 4. Bluetooth Shortcuts

Use the shortcuts below to switch or reset Bluetooth profiles.

| Shortcut | Function |
| --- | --- |
| MO2 + 1~5 | Switch to Bluetooth profile 1~5 |
| MO2 + N | Switch to the next Bluetooth profile |
| MO2 + C | Clear the current Bluetooth profile |
| MO2 + A | Clear all Bluetooth profiles |

**To pair a device with profile 1:**

1. Press MO2 + 1.
2. Pair the keyboard with your device.
3. The device will be saved to Bluetooth profile 1.

**To replace the device on profile 1:**

1. Press MO2 + 1.
2. Press MO2 + C.
3. Pair the keyboard with the new device again.

Use MO2 + A only when you want to clear all saved Bluetooth devices.

---

## 5. Trackball & Mouse Controls

Default trackball DPI: 1200 DPI

- **Hold F:** Scroll Mode
- **Hold S:** Precision Mode / Low-DPI Mode (400 DPI)
- **Hold MO1 + MO2:** Left Click
- **Hold MO1 + H:** Left Click
- **Hold MO1 + Right Space:** Right Click
- **Hold MO1 + J:** Right Click

Release F or S to return to normal trackball movement.

Precision Mode uses 400 DPI; normal mode uses 1200 DPI.

---

## 6. Charging Notice

The keyboard only charges when the power switch is turned on.

Please turn on the power switch before charging.

---

## 7. Switch Replacement Notice

⚠️ Please be careful when replacing switches.

This keyboard supports hot-swappable switches. However, because the case has a curved shape, not all switch positions are on the same flat plane.

Do not force a switch into the socket from the top.

If too much pressure is applied, the hot-swap socket or PCB may be damaged.

!cck3.png

Support the PCB from the back side when installing switches.

!cck2.png

Make sure the switch pins are aligned with the socket before pressing the switch in.

Recommended method:

1. Remove the bottom case before replacing switches.
2. Support the PCB from the back side with your fingers.
3. Align the switch pins with the socket.
4. Press the switch in gently and evenly.
5. If the switch does not go in smoothly, stop and check whether the pins are bent.

Incorrect switch installation may damage the hot-swap socket or PCB.

---

## 8. Advanced Users Only

⚠️ Firmware flashing is **not recommended** for normal users.

The keyboard is already pre-flashed at the factory and ready to use.

Do not flash firmware unless you have experience with ZMK firmware.

Incorrect firmware flashing may cause the keyboard to stop working and may require additional troubleshooting.

For normal use, firmware flashing is not required.

zmk-config for CCK_BALL (4x6)
![白色成品+手托](https://github.com/user-attachments/assets/7b2834f0-ca09-4f8c-9fc1-12455f67ae44)
![白色成品2](https://github.com/user-attachments/assets/7fe073d5-bb1c-4e42-b150-3521b4418ae0)
![黑色成品1](https://github.com/user-attachments/assets/4a7023ca-07ca-4a63-9d32-9af96ff9c73f)
![黑色成品2](https://github.com/user-attachments/assets/34d4351d-cbd9-4c82-a2e0-c7c9d28c5942)
