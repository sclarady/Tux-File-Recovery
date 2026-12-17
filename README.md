# Tux File Recovery

Checks a folder of damaged or recovered files on Linux, shows which are intact, and saves what it can from the rest. Your original files are never changed.

**It does not bring back deleted files.** It works on files you still have, including files that another tool pulled off a failing or formatted drive.

## Install

1. Download [tux-file-recovery_2.2.0_all.deb](docs/downloads/tux-file-recovery_2.2.0_all.deb).
2. Double-click it and choose Install, or run this in the folder that holds it:

   ```sh
   sudo apt install ./tux-file-recovery_2.2.0_all.deb
   ```

It is made for Debian-based systems such as Ubuntu, Kubuntu and Linux Mint. It replaces the older ClearRecover package.

## Use

1. Choose the folder of files to check.
2. Choose a separate folder for the results. Neither folder can be inside the other.
3. Click **Scan and Recover**.

Each scan makes a new `TuxFileRecovery-...` folder with a `report.csv` and anything that was saved.

## What it can save

| File | What you may get back |
| --- | --- |
| Word, Excel, PowerPoint (.docx, .xlsx, .pptx) | Text, pictures and a rebuilt file made from the undamaged parts |
| ZIP | A new ZIP with the members that pass their checksum |
| PDF | A repaired copy and its text |
| JPEG, PNG and other images | The part of the picture that still decodes, saved as PNG |
| Older Office files and unknown data | Readable text fragments, marked as unverified |

"Recovery candidates / review" means something was saved, so open it and check it. A saved file can still be incomplete.

## Build from source

The program is `package/usr/bin/tux-file-recovery`. Run `./build.sh` to make the .deb in `dist/`.

## License

Copyright (C) 2026 Shawn M. Clarady. GPL-3.0; see [LICENSE](LICENSE). No warranty.
