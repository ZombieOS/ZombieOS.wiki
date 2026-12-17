# ZombieOS

ZombieOS is a lightweight desktop operating system for x86-64 PCs, written primarily in Z#. You can boot straight into a temporary **Guest** session, explore the desktop and try the built-in apps offline.

We're targeting **January 1, 2027** for the first alpha, `A27.0.0.0`. We especially want to hear which PCs can reach the desktop and which devices work once you get there.

## Try the live desktop

1. Once the alpha is available, get `ZombieOS-A27.0.0.0.iso` from [ZombieOS Downloads](https://www.zombieos.com/downloads). Compare its SHA-256 checksum with the one supplied for that build.
2. Create an x86-64 virtual machine with **128 MiB of RAM** and attach the ISO as its virtual DVD. You can leave the virtual hard drive and network adapter out for this test.
3. Boot from the DVD. At the lock screen, press **Enter** to show the Guest account, then **Enter** again to sign in.

If you have QEMU installed, run this command from the folder containing the ISO to start the same offline test.

```sh
qemu-system-x86_64 -machine q35 -cpu max -m 128M -vga std -nic none -boot order=d -cdrom ZombieOS-A27.0.0.0.iso
```

The command starts a diskless VM. You can try NotesOS and Task Manager immediately. Saving a file requires a writable drive attached to the guest.

## What to try first

| Try this | What to look for |
| --- | --- |
| Open **NotesOS** and type a few lines. | The status bar follows the cursor and shows the document length. |
| Attach a spare USB drive and open **FileOS**. | Open a text file, save a copy in NotesOS with **Ctrl+Shift+S**, then reopen the copy. |
| Press **Ctrl+Shift+Esc**. | Task Manager shows running apps and memory use. |
| Send **Windows+L** to ZombieOS and sign back in. | Your open windows should still be there. Some host systems intercept this shortcut. |

## Testing the installer

> **Confirming installation erases the entire selected disk**, including every partition and file. Use a disposable virtual disk or a spare drive.

Setup requires internet access. With the network adapter and test disk attached, boot the ISO and press **F2** at the lock screen. After installation, choose **Core apps only** to finish right away. If an optional download fails, press **Esc** to skip it. Remove the ISO, boot from the installed disk and sign in as Guest. You can retry **Optional apps** with **F2** from the installed system's lock screen.

## Testing on a PC

Open **SettingsOS** to check which devices ZombieOS found. Hardware support varies by model. The following features have passed tests with emulated devices.

- **Wi-Fi** — Try a 2.4 GHz WPA2-Personal network. Drivers cover selected Realtek RTL8821CE, RTL8851BE, RTL8821CU/RTL8811CU and Broadcom BCM4320a/b adapters. Check that the network name and an IPv4 address appear after connecting.
- **Bluetooth** — Put the device in pairing mode and choose **Scan nearby**. Classic headphones, keyboards and mice can pair. A live session keeps new pairings until reboot. LE-only audio is still unsupported.
- **USB** — Try a keyboard, mouse or drive on an xHCI controller. If a device fails through a hub, try connecting it directly and report both results.

## Report a bug

Tell us which build you used, whether you ran it in a VM or on a PC, and the steps that triggered the problem. Include what you expected, what happened and any exact error message. For hardware issues, add the device model or its USB or PCI ID. Crop out personal details from screenshots.

[Open a GitHub issue](https://github.com/ZombieOS/ZombieOS/issues/new) · [Create a support ticket](https://www.zombieos.com/tickets)