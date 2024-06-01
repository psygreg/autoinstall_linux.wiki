### This program will install a set of applications according to your needs. Currently, there are:

**Basic**: intended for basic users, a.k.a preparing Linux for your less tech savvy family members.

**Gamer**: intended for Linux gaming, includes most gaming apps you could need and some packages to fix issues that may happen with them.

### The Basic bundle includes:

- Can clone and install Nvidia's latest proprietary drivers using the FroggingFamily `nvidia-all` installer if there's a Nvidia graphics card detected - user choice.
- If installing Nvidia drivers, will also check if Prime hybrid GPU functionality (for using integrated graphics) is necessary and configure it if so.
- Pacman installs: `chromium timeshift libreoffice-fresh krita wine wine-gecko wine-mono freetype2 lib32-alsa-lib lib32-alsa-plugins lib32-libpulse pipewire-pulse lib32-pipewire lib32-openal flatpak v4l2loopback-dkms v4l2loopback-utils v4l-utils pipewire-v4l2 lib32-pipewire-v4l2`
- Builds and installs `yay` from source if not already installed.
- yay installs: `pamac-all appimagelauncher debtap`
- flatpak installs: `com.github.IsmaelMartinez.teams_for_linux`