# Building from Source

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| Visual Studio | 2022 or later | Community edition is free |
| MSVC Toolset | v145 (VS 2022) | Installed with Visual Studio |
| Windows SDK | 10.0+ | Installed with Visual Studio |
| MFC | Any version shipped with VS 2022 | Select "C++ MFC" workload |
| C++ standard | C++20 | Set in project properties |

### Visual Studio Workloads

When installing or modifying Visual Studio, ensure these workloads are selected:

- **Desktop development with C++**
  - MSVC v145 C++ build tools
  - Windows 10/11 SDK
  - **C++ MFC for latest v145 build tools (x86 & x64)** ← required

---

## Cloning the Repository

```bash
git clone https://github.com/<your-username>/WinLuach.git
cd WinLuach
```

---

## Opening the Solution

1. Open `WinLuach.slnx` in Visual Studio 2022.
2. Visual Studio will load the single project `WinLuach`.

---

## Build Configurations

| Configuration | Platform | Use Case |
|--------------|----------|---------|
| Debug | Win32 (x86) | Development and debugging |
| Debug | x64 | Development and debugging (64-bit) |
| Release | Win32 (x86) | Distribution binary (32-bit) |
| Release | x64 | Distribution binary (64-bit) |

Select the desired configuration from the toolbar dropdowns and press **F7** (Build Solution) or **Ctrl+F5** (Build and Run).

---

## Build Output

The compiled executable is placed at:

```
WinLuach\x64\Release\WinLuach.exe    (64-bit release)
WinLuach\x64\Debug\WinLuach.exe      (64-bit debug)
WinLuach\Win32\Release\WinLuach.exe  (32-bit release)
WinLuach\Win32\Debug\WinLuach.exe    (32-bit debug)
```

The executable is fully self-contained — no additional DLLs or data files are needed at runtime.

---

## Version Number

The version constant is defined in `WinLuach/Version.h`. A pre-build PowerShell script (`UpdateVersion.ps1`) increments or stamps the version automatically.

To update the version manually, edit `Version.h`:

```cpp
#define VERSION_MAJOR   0
#define VERSION_MINOR   8
#define VERSION_PATCH   39
```

---

## Compiler Settings

Key project settings (already configured in `.slnx`):

| Setting | Value |
|---------|-------|
| C++ standard | `/std:c++20` |
| Character set | Unicode |
| Source encoding | `/utf-8` |
| Conformance mode | `/permissive-` |
| Release optimization | `/O2`, whole-program optimization |
| Debug runtime checks | `/RTC1`, full debug info |

---

## No External Dependencies

WinLuach has **no third-party library dependencies**. All calendar mathematics, zmanim calculations, and UI are implemented in standard C++ using only:

- Windows headers (`windows.h`, `shellapi.h`)
- MFC (`afxwin.h`, `afxext.h`)
- C++ Standard Library (`<vector>`, `<string>`, `<cmath>`, etc.)

---

## Project File Layout

```
WinLuach/
├── WinLuach.slnx               Visual Studio solution
└── WinLuach/                   Project root
    ├── WinLuach.vcxproj         Project file
    ├── pch.h / pch.cpp          Precompiled headers
    ├── framework.h              Win32 standard includes
    ├── targetver.h              Windows target version
    ├── Version.h                Version constants
    ├── Resource.h               Resource identifiers
    ├── WinLuach.rc              Resource script (menus, dialogs, icons)
    ├── WinLuachApp.h/cpp        MFC application class
    ├── HebrewDate.h/cpp         Hebrew ↔ Gregorian conversion
    ├── Zmanim.h/cpp             Halachic time calculations
    ├── HolidayEngine.h/cpp      Holiday and parasha detection
    ├── Location.h/cpp           Location database
    ├── Settings.h/cpp           Settings persistence
    ├── MainFrame.h/cpp          Main window controller
    ├── CalendarView.h/cpp       Month grid view
    ├── SidebarPanel.h/cpp       Day details panel
    ├── ZmanimPanel.h/cpp        Halachic times panel
    ├── CalPrintDlg.h/cpp        Print dialog
    ├── LocationDialog.h/cpp     Location picker
    ├── OptionsDlg.h/cpp         Preferences dialog
    └── UpdateVersion.ps1        Pre-build version stamp script
```

See [Architecture](Architecture) for a deeper dive into how these files relate.
