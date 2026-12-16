# Soaring Simulator — Prebuilt Downloads

![Soaring Simulator — Discus-2b gliding along Big Sur with 3D air vectors and volumetric cumulus clouds](docs/screenshot.png)

Real-time **Schempp-Hirth Discus-2b** sailplane simulator over the sculpted Big Sur California coastline, featuring a hybrid neural + GPU fluid atmosphere, whole-map volumetric clouds, and 240 Hz blade-element physics.

## Download

- **Download Page (auto-detects your OS):** https://chazritz.github.io/soaring_game-releases/
- **Direct GitHub Releases:** https://github.com/chazritz/soaring_game-releases/releases/latest

### Platform Notes

| Platform | Package | Quick Start |
| :--- | :--- | :--- |
| **Windows (x64)** | `SoaringSimulator-v*-Windows-x64-Setup.exe` | Run the installer. If Windows SmartScreen warns on an unsigned preview build, click **More info** → **Run anyway**. |
| **macOS (Apple Silicon & Intel)** | `SoaringSimulator-v*-macOS-Universal.dmg` | Open the `.dmg` and drag **Soaring Simulator.app** into **Applications**. On first launch, run `xattr -cr "/Applications/Soaring Simulator.app"` in Terminal (or right-click → **Open**). |
| **Linux (x64)** | `SoaringSimulator-v*-Linux-x64.tar.gz` | Extract anywhere (`tar -xzf SoaringSimulator-*.tar.gz`) and run `./SoaringSimulator/run.sh`. |

Requires a Vulkan-capable (Windows / Linux) or Metal-capable (macOS) GPU.
