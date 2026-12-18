# Theme - Absolute Black

A theme for the Anbernic RG35xx H and family, running the Stock Mod OS.

Simply drag and drop to your "Roms" folder and merge the content.
Navigate to Apps and look for "**Theme - Absolute Black**".
Your new theme will install with a useful RA shortcut screen on loading, a cool gamboi logo at startup, and more.

## Theme preview

![Theme - Absolute Black](https://github.com/user-attachments/assets/989aaf62-c215-43ca-89c5-624f8c410bdc)

## RA shortcuts loading screen

![Loading RA Shortcuts](https://github.com/user-attachments/assets/a483e3a8-90f0-4547-8c1b-cf3aa2c23907)

## Boot screen

![Boot](https://github.com/user-attachments/assets/40a4450c-9727-4779-8602-4c562e46b286)

## Installing Stock Mod OS

Install Stock Mod from here: https://github.com/cbepx-me/Anbernic-H700-RG-xx-StockOS-Modification

If you are on Mac, use Balena Etcher and follow these steps: https://github.com/cbepx-me/Anbernic-H700-RG-xx-StockOS-Modification/issues/68

Pretty easy and straightforward. Before flashing, take note of the drive identifier (mine is /dev/disk2, so I will use **disk2** in this example).

When Balena Etcher is done flashing and verifying, open your terminal and enter:

**sudo gdisk /dev/disk2**

Press enter and it will ask for your Mac user password.
Then enter the commands:

- **p** to view the partition table. It should look similar to the example in the guide linked above.
- **x** for expert mode
- **e** for relocating the backup data structure to the end of the disk
- **w** to write the changed data
- **y** to confirm you want to write

After that you can eject the disk and continue on the device.

## Syncthing

Interested in Syncthing? Read more here: https://github.com/djaysan/RG35xxH-Stock-Mod-Os-SSH-Syncthing

## Support

More 3DS, DS and handheld projects and guides on [RetroModLab](https://www.retromodlab.com).

If this saved you time, you can support my work:

[<img src="https://storage.ko-fi.com/cdn/kofi2.png?v=6" alt="Buy Me a Coffee at ko-fi.com" height="36">](https://ko-fi.com/H2H81I6YY1)
