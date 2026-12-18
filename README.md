<p align="center"><img src="docs/images/icon-192.png" width="96" alt="PaperKite icon"></p>
<h1 align="center">PaperKite</h1>
<p align="center">Print photos, documents, notes and web pages to any printer - from your phone or computer.</p>

<p align="center"><img src="store/feature-graphic-1024x500.png" width="640" alt="PaperKite"></p>

## Download

| | File | How to install |
|---|---|---|
| Android 7.0+ | [PaperKite-android.apk](https://github.com/newsparkproductions-19/PaperKite/releases/latest/download/PaperKite-android.apk) | Open the file on your phone and allow "install unknown apps" once. |
| Windows 10 / 11 | [PaperKite-2.0-windows-setup.exe](https://github.com/newsparkproductions-19/PaperKite/releases/latest/download/PaperKite-2.0-windows-setup.exe) | Run it and click Install. Uninstall from Settings > Apps. |
| Windows, no install | [PaperKite-2.0-windows-portable.exe](https://github.com/newsparkproductions-19/PaperKite/releases/latest/download/PaperKite-2.0-windows-portable.exe) | Double-click to run. |
| Linux, one command | [install-paperkite.sh](https://github.com/newsparkproductions-19/PaperKite/releases/latest/download/install-paperkite.sh) | `curl -fsSL https://github.com/newsparkproductions-19/PaperKite/releases/latest/download/install-paperkite.sh \| bash` |
| Linux, any distribution | [PaperKite-2.0-x86_64.AppImage](https://github.com/newsparkproductions-19/PaperKite/releases/latest/download/PaperKite-2.0-x86_64.AppImage) | Make it executable (`chmod +x`), then double-click it. |
| Debian / Ubuntu / Mint | [paperkite_2.0_amd64.deb](https://github.com/newsparkproductions-19/PaperKite/releases/latest/download/paperkite_2.0_amd64.deb) | `sudo apt install ./paperkite_2.0_amd64.deb` |
| Windows, Python version | [PaperKite-windows.zip](https://github.com/newsparkproductions-19/PaperKite/releases/latest/download/PaperKite-windows.zip) | Needs Python 3.10+. Unzip, then double-click `install-windows.cmd`. |
| Linux, Python version | [PaperKite-linux.tar.gz](https://github.com/newsparkproductions-19/PaperKite/releases/latest/download/PaperKite-linux.tar.gz) | Unpack, then run `sh PaperKite/linux/install.sh`. |

The Windows .exe files aren't code-signed, so Windows SmartScreen may say "Windows protected your PC": click
**More info**, then **Run anyway**. The Linux builds need a 64-bit PC with glibc 2.31 or newer (Ubuntu 20.04+,
Debian 11+, Fedora 32+, Mint 20+); elsewhere the install script uses the Python version.

Install on Linux with one command:

```sh
curl -fsSL https://github.com/newsparkproductions-19/PaperKite/releases/latest/download/install-paperkite.sh | bash
```

Download page: https://newsparkproductions-19.github.io/PaperKite/ - checksums: [SHA256SUMS.txt](SHA256SUMS.txt)

## What it does

- Photos (turned and fitted to the page), PDF and text files, web pages, notes, the clipboard
- Android 2.0: its own print screen with live preview and many options (pages per sheet, scaling, margins,
  brightness, contrast, fonts...), light/dark theme and accent colours
- Android talks to printers directly: Wi-Fi/network (driverless IPP, port 9100, LPD) and USB with an OTG adapter,
  in PDF, PWG raster, Apple raster, PCL, PostScript or JPEG; ink levels and test page; brand plugins still usable
- Desktop (Windows and Linux, no Python needed): finds Wi-Fi printers by itself, prints to USB printers, and switches to Wi-Fi when the cable is unplugged
- Copies, paper size, colour or black & white, two-sided, page range, save as PDF
- No account, no ads, no tracking - see the [privacy page](https://newsparkproductions-19.github.io/PaperKite/privacy.html)

## Screenshots

<p>
<img src="store/screenshots/phone-home.png" height="420" alt="Android home">
<img src="store/screenshots/phone-print-photo.png" height="420" alt="Printing a photo on Android">
</p>
<p><img src="store/screenshots/desktop-home.png" width="720" alt="Desktop home"></p>
<p><img src="store/screenshots/desktop-preview.png" width="720" alt="Desktop preview and settings"></p>
