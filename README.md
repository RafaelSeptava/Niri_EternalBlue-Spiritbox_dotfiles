# 💙 EternalBlue_Spiritbox Dotfiles

An aesthetically pleasing, dark, and high-performance **Arch Linux** dotfiles setup inspired by the **EternalBlue / Spiritbox** theme, combining deep blue tones with a clean, spectral atmosphere.

Designed for speed, minimalism, and customizability, utilizing Wayland with modular components.

---

## 🎨 Theme & Preview

- **OS:** Arch Linux
- **Color Palette:** Eternal Blue / Spiritbox
- **Terminal:** Kitty
- **Bar:** Waybar
- **Launcher:** Fuzzel
- **Notifications:** Mako
- **Prompt:** Starship
- **File Manager:** Yazi
- **Audio Visualizer:** Cava

---

## 📁 Repository Structure & Target Locations

Here is the structure of the dotfiles included in this repository and where they belong in your home directory (`~/.config/`):

```text
EternalBlue_Spiritbox/
├── cava/
│   └── config             -> ~/.config/cava/config
├── fuzzel/
│   └── fuzzel.ini         -> ~/.config/fuzzel/fuzzel.ini
├── kitty/
│   └── kitty.conf         -> ~/.config/kitty/kitty.conf
├── mako/
│   └── config             -> ~/.config/mako/config
├── waybar/
│   ├── config.jsonc       -> ~/.config/waybar/config.jsonc
│   └── style.css          -> ~/.config/waybar/style.css
├── yazi/
│   └── theme.toml         -> ~/.config/yazi/theme.toml
├── starship.toml          -> ~/.config/starship.toml
└── README.md
```

### Path Mapping Summary

1. `~/.config/cava/config`
2. `~/.config/fuzzel/fuzzel.ini`
3. `~/.config/kitty/kitty.conf`
4. `~/.config/mako/config`
5. `~/.config/waybar/config.jsonc`
6. `~/.config/waybar/style.css`
7. `~/.config/yazi/theme.toml`
8. `~/.config/starship.toml`

---

## 🛠️ Prerequisites & Dependencies

Ensure you have the following packages installed on your Arch Linux system:

```bash
# Core Tools & Terminal
sudo pacman -S kitty starship yazi cava waybar fuzzel mako

# Fonts & Icons (Recommended for proper rendering)
sudo pacman -S ttf-jet-brains-mono ttf-font-awesome noto-fonts-emoji
```

---

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/EternalBlue_Spiritbox.git
cd EternalBlue_Spiritbox
```

### 2. Back Up Existing Configurations
Always back up your current settings before applying new ones:
```bash
mkdir -p ~/.config/backup
cp -r ~/.config/cava ~/.config/fuzzel ~/.config/kitty ~/.config/mako ~/.config/waybar ~/.config/yazi ~/.config/starship.toml ~/.config/backup/ 2>/dev/null
```

### 3. Deploy Configurations

#### Option A: Using Symbolic Links (Recommended)
Symbolic links allow changes in this repository to automatically apply to your config directories.
```bash
# Ensure target directories exist
mkdir -p ~/.config/cava ~/.config/fuzzel ~/.config/kitty ~/.config/mako ~/.config/waybar ~/.config/yazi

# Link configuration files
ln -sf $(pwd)/cava/config ~/.config/cava/config
ln -sf $(pwd)/fuzzel/fuzzel.ini ~/.config/fuzzel/fuzzel.ini
ln -sf $(pwd)/kitty/kitty.conf ~/.config/kitty/kitty.conf
ln -sf $(pwd)/mako/config ~/.config/mako/config
ln -sf $(pwd)/waybar/config.jsonc ~/.config/waybar/config.jsonc
ln -sf $(pwd)/waybar/style.css ~/.config/waybar/style.css
ln -sf $(pwd)/yazi/theme.toml ~/.config/yazi/theme.toml
ln -sf $(pwd)/starship.toml ~/.config/starship.toml
```

#### Option B: Direct Copy
```bash
cp -r cava/config ~/.config/cava/
cp -r fuzzel/fuzzel.ini ~/.config/fuzzel/
cp -r kitty/kitty.conf ~/.config/kitty/
cp -r mako/config ~/.config/mako/
cp -r waybar/* ~/.config/waybar/
cp -r yazi/theme.toml ~/.config/yazi/
cp starship.toml ~/.config/
```

---

## 🎯 Applied Configurations Overview

- **Kitty (`kitty.conf`):** Custom color scheme, font settings, transparency, and padding tailored for the EternalBlue / Spiritbox aesthetics.
- **Fuzzel (`fuzzel.ini`):** Application launcher with a compact layout and matching blue, transparent theme.
- **Mako (`config`):** Wayland notification daemon styled with Eternal Blue colors, borders, and typography.
- **Waybar (`config.jsonc` & `style.css`):** Top/bottom panel layout with deep-blue badges, workspace switcher, system tray, clock, and hardware monitors.
- **Starship (`starship.toml`):** Clean, fast, and spectral-themed prompt supporting Git status, execution time, and distro icons.
- **Yazi (`theme.toml`):** Modern terminal file manager themed with matching blue highlight and icon colors.
- **CAVA (`config`):** Audio visualizer calibrated with high frame rates and an Eternal Blue gradient palette.

---

## 📄 License

Distributed under the [MIT License](LICENSE). Feel free to modify and share!