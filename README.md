<div align="center">

<!-- Header Cyberpunk Wave Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,100:00f3ff&height=180&section=header&text=SYS.TOOLKIT&fontSize=55&fontColor=00f3ff&animation=fadeIn&fontAlignY=38&desc=FRESH%20PC%20SETUP%20%2F%2F%20ADB%20DEBLOAT%20%2F%2F%20SYSTEM%20CLEANUP&descSize=14&descAlignY=62&descColor=ff007f" width="100%" />

<!-- Dynamic Typing SVG -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&duration=3000&pause=1000&color=00F3FF&center=true&vCenter=true&multiline=true&repeat=true&width=780&height=65&lines=Curated+Utilities+%26+Scripts+for+Clean+Windows+%26+Android+Setups;Remove+OEM+Bloatware+via+ADB+%7C%7C+Deep+Uninstall+Cleanup+%7C%7C+ReVanced" alt="Typing SVG" />

<br/>

<!-- Status Badges -->
<p align="center">
  <img src="https://img.shields.io/badge/PLATFORM-WINDOWS_10%2F11_%26_ANDROID-000000?style=for-the-badge&logo=windows&logoColor=00F3FF" alt="Platform" />
  <img src="https://img.shields.io/badge/TOOLING-ADB_%2F_POWERSHELL_%2F_CLI-000000?style=for-the-badge&logo=gnubash&logoColor=FF007F" alt="Tooling" />
  <img src="https://img.shields.io/badge/MAINTAINED_BY-CHIN_HY-000000?style=for-the-badge&logo=github&logoColor=00F3FF" alt="Maintainer" />
</p>

</div>

---

### `>_` OVERVIEW

A personal, no-nonsense collection of **essential utilities, post-format PC setup tools, Android ADB debloating guides, and deep system cleaners**. Designed for anyone setting up a fresh machine or stripping away unwanted OEM bloatware and leftover registry/folder junk.

---

### `>_` ARSENAL & MODULES

#### 1. 🖥️ Fresh PC Bootstrapping & Essentials
> Core runtimes, package managers, and day-one utilities to get a freshly installed OS ready without hunting down dozens of installers.
- **Winget / CLI Batch Installers:** One-liner scripts to pull essential browsers, media players, archive managers (`7-Zip`), and dev runtimes.
- **System Tweaks & Telemetry Control:** Utilities to disable unnecessary background services, telemetry, and pre-installed Windows bloat.
- **Driver & Hardware Diagnostics:** Lightweight portable tools for checking thermals, storage health, and network interfaces.

#### 2. 📱 Android Debloating via ADB (No Root Required)
> Strip out stubborn carrier and OEM pre-installed apps safely using **Android Debug Bridge (ADB)** over USB or wireless debugging.
- **Platform-Tools Setup:** Quick-start ADB binaries and PowerShell/CMD commands.
- **Package Inspector & Removal Commands:**
  ```powershell
  # List all installed packages on connected device
  adb shell pm list packages

  # Filter by OEM/keyword (e.g., samsung, miui, facebook, bloat)
  adb shell pm list packages | findstr "<keyword>"

  # Uninstall bloatware for current user (safe & reversible via factory reset)
  adb shell pm uninstall -k --user 0 <package.name>
