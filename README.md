# Native NVCP Toggle

**English** | [Русский](README.ru.md)

A fast, native C implementation for toggling NVIDIA display color settings. Near-instant execution with no runtime dependencies.

## Features

- **Digital Vibrance** - Color saturation control (50-100%)
- **Hue** - Color wheel rotation (0-359°)
- **Brightness / Contrast / Gamma** - Display calibration via Windows API
- **Color Temperature** - Warm/cool tint adjustment (-100 to +100)
- **Toggle behavior** - Run once to apply settings, run again to reset to defaults

## Download

Get the latest release from the [Releases](https://github.com/Myawro/native_nvcp_toggle/releases) page.

Download `native_nvcp_toggle.zip` and extract it into one folder. It contains:
- `native_nvcp_toggle.exe` - The executable
- `native_nvcp_config.ini` - Configuration file
- `list_displays.bat` - Optional helper that shows the display numbers

## Usage

1. Edit `native_nvcp_config.ini` with your desired settings
2. Run `native_nvcp_toggle.exe` to apply your custom settings
3. Run again to reset to defaults
4. **Tip:** Pin to taskbar or create a keyboard shortcut for quick access

## Configuration

Edit `native_nvcp_config.ini` to customize your display settings:

```ini
# General
display=primary            # primary, or a display number (1, 2, 3...) - see below
toggleAllDisplays=false    # true = all displays (ignores "display"), false = only "display"
keyPressToExit=false       # true = wait for keypress, false = exit immediately

# NVIDIA settings (requires NVIDIA GPU)
vibrance=60                # 50 (default) to 100 (max saturation)
hue=0                      # 0-359 degrees

# Windows gamma ramp (works with any GPU)
brightness=0.5             # 0.0 to 1.0 (default 0.5)
contrast=0.5               # 0.0 to 1.0 (default 0.5)
gamma=1.0                  # 0.5 to 3.0 (default 1.0)
temperature=0              # -100 (cool/blue) to +100 (warm/yellow)
```

### Choosing the display (multi-monitor setups)

All settings (vibrance, hue and the gamma ramp) are always applied to one and the same display, selected with `display=` in the config:

- `display=primary` - the Windows primary display (default)
- `display=2` - a specific display (`\\.\DISPLAY2`); the full device name also works

To find the number of your monitor, run `list_displays.bat` (or `native_nvcp_toggle.exe --list`). It prints every active display with its number, monitor name, resolution and position on the desktop. These numbers can differ from the ones shown in Windows display settings, so use the resolution/position to tell the monitors apart.

If the selected display is not found (or is not connected to the NVIDIA GPU), nothing is changed and the list of available displays is printed instead.

## Requirements

- Windows 10/11
- NVIDIA GPU with drivers installed (for vibrance/hue control)

---

## Building from Source

If you want to build the project yourself:

### Prerequisites

- Visual Studio 2019+ with C++ build tools
- NVAPI SDK from [NVIDIA](https://developer.nvidia.com/nvapi) (also available at https://github.com/NVIDIA/nvapi)

Every push is also built automatically by GitHub Actions (see `.github/workflows/build.yml`); the result can be downloaded from the workflow run artifacts.

### Setup

1. Clone this repository
2. Download the NVAPI SDK and extract it
3. Rename/move the SDK folder to `nvapi/` inside this project directory

Your folder structure should look like:
```
native_nvcp_toggle/
├── nvapi/
│   ├── nvapi.h
│   ├── x86/
│   │   └── nvapi.lib
│   └── amd64/
│       └── nvapi64.lib
├── native_nvcp_toggle.c
├── build.bat
└── ...
```

### Build

1. Open **Developer Command Prompt for VS** (x86 version)
2. Navigate to directory
3. Run:
   ```batch
   build.bat
   ```
4. Output: `native_nvcp_toggle.exe`

---

## Technical Notes

- Digital vibrance and hue use undocumented NVAPI functions (may break with future driver updates)
- Gamma ramp settings are applied via Windows GDI, not NVIDIA Control Panel
- The toggle detects state by comparing current values against defaults (vibrance=50%, hue=0, linear gamma)

## Credits

- [zifre](https://github.com/zifre) - original author ([zifre/native_nvcp_toggle](https://github.com/zifre/native_nvcp_toggle))
- [DocPaint](https://github.com/DocPaint) - this fork: monitor selection and the multi-monitor fix

## License

MIT License
