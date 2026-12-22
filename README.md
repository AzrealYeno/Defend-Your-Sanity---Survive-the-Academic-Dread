Defend Your Sanity - Survive the Academic Dread

A 2D academic-themed typing survival game built with **Godot 4.7.2.stable** and a **C++ GDExtension** (`TypingDefenseCore`).

Play (Windows x64 Portable Release)
1. Download the `.zip` from **Releases**.
2. Extract the entire folder first (do not launch the `.exe` directly from inside the zip preview).
3. Double-click `Defend Your Sanity - Survive the Academic Dread.exe`.

Folder Layout (Required for GDExtension)
- `Defend Your Sanity - Survive the Academic Dread.exe`
- `typing_defense.gdextension`
- `bin/libtyping_defense.windows.x86_64.dll`
- `bin/libwinpthread-1.dll`

Notes
- Windows SmartScreen: Because the binary is unsigned, Windows may show "Windows protected your PC". Click More info -> Run anyway.
- Runtime: Built for 64-bit Windows 10/11. Standard UCRT is already included on modern Windows installs; if an older/unpatched machine reports a missing runtime DLL, install the x64 Visual C++ / UCRT redistributable.
