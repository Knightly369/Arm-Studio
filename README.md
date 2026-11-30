# Arm Studio

Windows desktop studio for the MyCobot 280: pose and sequence libraries, block
programs, camera-based part selection, a 3D Twin, and optional local AI tools.

## Interface and features

![Arm Studio program workspace and 3D Twin in simulation](arm-studio-interface.png)

*Actual packaged Windows application, captured during isolated packaging validation.
The SIMULATED labels mean this screenshot does not demonstrate a physical grasp.*

| Workspace | What you can do |
| --- | --- |
| Program | Arrange motion, gripper and wait blocks; Play, Pause, Step, Stop and save sequences. |
| Library | Search and reuse poses, sequences, blocks and taught slots. |
| Teach / Arm | Read joint positions, edit or teach poses, jog the arm and operate the gripper after connecting. |
| Camera / Vision | View the camera, detect parts and review a selected-part pick plan using the configured workcell calibration. |
| 3D Twin | Inspect the workcell and follow simulated or connected-arm readback; the Twin itself sends no motion commands. |
| Console / Logs | Inspect progress, controller readback, warnings and diagnostic details. |
| Local AI | Use the existing AI interface with a separately configured compatible local endpoint and model. |
| Updates | Manually check a stable GitHub release, download it and verify its size and SHA-256. |

Physical operation depends on the paired robot, attached tool and correct calibration
for that workcell. Included pose data is a starting snapshot, not calibration for
every robot. Local AI and robot hardware are separate from the offline installer.

## Download and install

[Download Arm Studio 2026.11.30.1 for Windows x64](https://github.com/Knightly369/Arm-Studio/releases/download/v2026.11.30.1/Arm-Studio-Setup-2026.11.30.1-x64.exe)

For a specific version or future releases, use the [Releases page](https://github.com/Knightly369/Arm-Studio/releases).

Download **one Setup.exe** and run the Windows setup wizard. Python, Qt, WebEngine,
fonts, the Twin assets and SSH dependencies are included. There are no extra
folders to copy or dependencies to download during installation.

- Windows 10/11, x64.
- Program: `%LOCALAPPDATA%\Programs\ArmStudio`.
- Your data: `%APPDATA%\ArmStudio`.
- Shortcuts: **Arm Studio** and **Arm Studio Updates** in the Start menu.
- Uninstall through Windows **Installed apps > Arm Studio > Uninstall**.
- Updates and uninstall retain your taught poses, calibration and settings.

The app starts in simulation. This release includes a snapshot of 65 poses,
8 sequences and 1 taught slot. Installation sends no robot command.

![Arm Studio Windows setup wizard](arm-studio-setup.png)

*One self-contained Windows installer with shortcuts and an uninstaller.*

## Updates

The installer is preconfigured for the public update channel:

```text
Knightly369/Arm-Studio
```

Choose **Arm Studio > Check for updates**, or open **Arm Studio Updates** from the
Start menu. Checking and downloading are manual. The updater verifies the release
version, asset size and SHA-256 before enabling installation. Close Arm Studio
normally before applying an update; the updater does not terminate a robot session.

When this is already the latest version, the updater reports that no newer stable
version is available. That is the expected result.

If using the earlier USB copy made before this release channel was configured,
enter `Knightly369/Arm-Studio` in the Updates window once, or use this release's
channel-configured installer.

## Real arm and local AI

The professor's computer must be able to reach the existing Raspberry Pi and pair
using its own SSH key. The installer does not contain the author's private SSH key
or passwords. Only one controller should own the same physical arm at a time.

Local AI uses a separately installed LM Studio/model or another configured
compatible endpoint. Model weights are not included in this installer.

## Release integrity and scope

Each stable release contains the installer, `arm-studio-update.json` and
`SHA256SUMS.txt`. You can check the downloaded file in PowerShell:

```powershell
Get-FileHash .\Arm-Studio-Setup-2026.11.30.1-x64.exe -Algorithm SHA256
```

The release installer is not Authenticode-signed. SHA-256 validates file integrity;
it does not replace a publisher signing certificate.

The application core and motion logic match the healthy 2026-11-30 snapshot.
Distribution branding, independent paths and manual updates are supplied by a
separate launcher. Core source and third-party license notices are included in the
installed application. Third-party libraries retain their respective licenses.

The current computer's original Trinity Arm installation is a separate product
and is not replaced by this installer.

## For maintainers

For each future stable update, build a higher numeric version, keep the same
installer identity and independent data paths, and publish a matching GitHub tag
(`vVERSION`), `Arm-Studio-Setup-VERSION-x64.exe`, `arm-studio-update.json` and
`SHA256SUMS.txt`. The manifest must contain the exact installer filename, byte size
and SHA-256. Publish only after the assets are fully uploaded. Do not overwrite a
published version to ship different application code. Clients check the latest
stable release when the user chooses to check; updates are never forced.
