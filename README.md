# Arm Studio

Windows desktop studio for MyCobot 280: taught poses and sequences, block programs, camera-based part selection, a 3D Twin, and optional local AI.

## Download and install

[Download Arm Studio 2026.11.30.1 for Windows x64](https://github.com/Knightly369/Arm-Studio/releases/download/v2026.11.30.1/Arm-Studio-Setup-2026.11.30.1-x64.exe)

Download **one Setup.exe** and run the Windows setup wizard. Python, Qt, WebEngine, Twin assets, fonts and SSH dependencies are included. No extra folders need to be copied.

- Windows 10/11 x64.
- Program folder: `%LOCALAPPDATA%\Programs\ArmStudio`.
- Your data: `%APPDATA%\ArmStudio`.
- Uninstall through Windows **Installed apps > Arm Studio > Uninstall**.
- Updates and uninstall retain taught data and settings.

The app starts in simulation. The snapshot includes 65 poses, 8 sequences and 1 taught slot. Setup sends no robot command.

## Updates

The release installer is preconfigured for **Knightly369/Arm-Studio**.

Use **Arm Studio > Check for updates**, or **Arm Studio Updates** in the Start menu. Checks and downloads are manual; version, size and SHA-256 are verified before installation. Close the main app normally before updating. No robot session is force-closed.

If the installed version is already current, **No newer stable version is available** is the expected result. An earlier USB installer without the preset can use the same channel by entering `Knightly369/Arm-Studio` once.

[All releases and future downloads](https://github.com/Knightly369/Arm-Studio/releases)

## Real arm and local AI

A new computer must reach the existing Raspberry Pi and pair with its own SSH key. Private SSH keys and passwords are not included. Only one controller may own the physical arm at a time.

Local AI requires a separately installed LM Studio/model or a configured compatible endpoint. Model weights are not bundled.

## Integrity and validation

Each release provides the EXE, `arm-studio-update.json` and `SHA256SUMS.txt`. The professor only needs the EXE. The installer is unsigned; checksums validate integrity and do not replace a publisher signing certificate.

The packaging baseline passed isolated Windows installation, startup, Twin rendering and data-retention checks. All 47 updater tests passed. Channel configuration was verified by extraction without another installation. Professor-PC hardware and AI inference remain separately testable.

The healthy application core/motion logic is unchanged. Arm Studio uses independent program/data/preferences paths and does not replace the original Trinity Arm installation. Application source and third-party license notices are included in the installed package.
