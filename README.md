# 🔋 Battery Guard for Fedora

A lightweight **GTK4 + Libadwaita** desktop app for Fedora Linux that lets you set custom battery charge stop limits (such as **80%**) on Lenovo IdeaPad/Yoga laptops whose firmware only exposes `Standard` (100%) and `Long_Life` (~60% Conservation Mode) via `/sys/class/power_supply/BAT*/charge_types`.

## ✨ Features
- **Custom Stop Limit (60%–100%):** Automatically switches hardware charging mode from `Standard` to `Long_Life` the moment your target percentage (e.g., 80%) is reached.
- **Live Battery Monitor:** Displays real-time charge percentage, AC power status (`Charging`, `Not charging`, `Discharging`), and active hardware firmware mode.
- **Quick Hardware Presets:** One-click buttons for **Desk Mode (~60%)**, **80% Auto Limit**, and **Full Charge (100%)**.
- **Native Fedora Look:** Built with Python, GTK4, and Libadwaita.

## 📋 Requirements
- Fedora Workstation (or any RPM-based distro with GTK4 & Libadwaita)
- A laptop supporting kernel `charge_types` (`Standard` / `Long_Life`), such as Lenovo IdeaPad models (`80T2`, etc.)

## 📦 Installation (RPM)
1. Download the latest `.rpm` file from the [Releases](../../releases) page.
2. Install it using `dnf`:
   ```bash
   sudo dnf install ./battery-guard-1.0.0-1.fc*.noarch.rpm
   ```
3. Launch **Battery Guard** from your GNOME application grid or run:
   ```bash
   battery-guard-gui
   ```

## 🛠️ How It Works
Many Lenovo consumer laptops do not support numeric `charge_control_end_threshold` files in Linux, only offering two ACPI `charge_types`:
- `Standard`: Charges up to 100%.
- `Long_Life`: Caps charging around ~60% and switches the laptop to direct AC wall power whenever the battery is above ~60%.

**Battery Guard** bridges this gap by keeping your laptop in `Standard` mode until it hits your chosen target (e.g., `80%`), then toggling `Long_Life` so charging stops immediately at `80%`.

## 🗑️ Uninstall
```bash
sudo dnf remove battery-guard
```

## 📄 License
MIT License
