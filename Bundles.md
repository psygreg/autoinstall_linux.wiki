### This program will install a set of applications according to your needs. Currently, there are:

**Basic**: intended for basic users, a.k.a preparing Linux for your less tech savvy family members.

**Gamer**: intended for Linux gaming, includes most gaming apps you could need and some packages to fix issues that may happen with them.

### The Basic bundle includes:

- Can clone and install Nvidia's latest proprietary drivers using the FroggingFamily `nvidia-all` installer if there's a Nvidia graphics card detected - user choice.
- If installing Nvidia drivers, will also check if Prime hybrid GPU functionality (for using integrated graphics) is necessary and configure it if so.
- Can fix errors caused by `amdvlk` and `lib32-amdvlk` drivers, replaced by `vulkan-radeon` and `lib32-vulkan-radeon` when detected.
- Pacman installs: `chromium timeshift libreoffice-fresh pinta wine wine-gecko wine-mono freetype2 lib32-alsa-lib lib32-alsa-plugins lib32-libpulse pipewire-pulse lib32-pipewire lib32-openal flatpak v4l2loopback-dkms v4l2loopback-utils v4l-utils pipewire-v4l2 lib32-pipewire-v4l2`
- Builds and installs `yay` from source if not already installed.
- yay installs: `pamac-all appimagelauncher debtap`
- flatpak installs: `com.github.IsmaelMartinez.teams_for_linux`

### The Gamer bundle includes:

- Can clone and install Nvidia's latest proprietary drivers using the FroggingFamily `nvidia-all` installer if there's a Nvidia graphics card detected - user choice.
- If installing Nvidia drivers, will also check if Prime hybrid GPU functionality (for using integrated graphics) is necessary and configure it if so.
- Can fix errors caused by `amdvlk` and `lib32-amdvlk` drivers, replaced by `vulkan-radeon` and `lib32-vulkan-radeon` when detected.
- Pacman installs: `timeshift lib32-vkd3d vkd3d gamemode lib32-gamemode wine wine-gecko wine-mono pipewire-pulse pulseaudio-alsa freetype2 lib32-alsa-lib lib32-alsa-plugins lib32-libpulse lib32-pipewire lib32-openal flatpak v4l2loopback-dkms v4l2loopback-utils v4l-utils pipewire-v4l2 lib32-pipewire-v4l2 mangohud gamescope goverlay`
- Builds and installs `yay` from source if not already installed.
- yay installs: `pamac-all xone-dkms hydra-launcher-bin appimagelauncher debtap`
- flatpak installs: `com.obsproject.Studio net.lutris.Lutris org.prismlauncher.PrismLauncher com.valvesoftware.Steam com.heroicgameslauncher.hgl io.github.unknownskl.greenlight com.discordapp.Discord com.valvesoftware.Steam.VulkanLayer.MangoHud org.freedesktop.Platform.VulkanLayer.MangoHud com.valvesoftware.Steam.Utility.MangoHud`
