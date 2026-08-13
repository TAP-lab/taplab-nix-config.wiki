# User guide

This section provides an overview of all the features of this NixOS configuration, along with instructions on how to use them.

## Overview

NixOS is a Linux distribution based on the Nix package manager and language. This allows the entire system to be defined in a single configuration file, or set of files in this case.
The advantage of this approach is that it allows for a reproducible setup to be easily shared and deployed across multiple machines, with mininmal user intervention required.
This is useful for the TAP-lab laptops, as they can all be set to use the same stable configuration, ensuring that the users have consistent access to the software and tools they require.

## Installation

Installation of NixOS along with this config can be achieved as follows:

1. Download the NixOS installation media from the [NixOS website](https://nixos.org/download). For the purposes of installing on the TAP-lab laptops, the minimal 64-bit Intel/AMD ISO is sufficient.
2. Create a bootable USB using the downloaded ISO. This can be done using tools like [Rufus](https://rufus.ie/) on Windows, or the `dd` command on Linux and macOS.
3. After creating a bootalbe USB, insert it into the target laptop, and power it on. When the boot menu appears, press the corresponding key for boot options (f9 on the tap-lab laptops) and select the USB drive to boot from it.
4. Once the NixOS installer has booted, you will bt met with a command line interface. Run `sudo -i` to switch to the root user for installation.
5. If possible, plug the laptop into a wired ethernet connection, as this will make the installation process smoother.
5.1 If a wired connection is not possible, you can set up a wifi connection as follows:
    1. run `nmtui` to open the Network Manager interface.
    2. Select "Activate a connection", and then select the wifi network you want to.
    3. Enter the password for the wifi network, and confirm.
    4. Once the connection succeeds, press Escape to exit the Network Manager interface.
6. Run the following command to start the automated install script:
    ``` sh
    sh <(curl -fsSL https://raw.githubusercontent.com/tap-lab/taplab-nix-config/main/install.sh)
    ```
    This script will automatically install NixOS on the main drive, and set up the stable configuration from this repository. The script has a few options (covered in the script's documentation), but none are required for a basic installation.
7. After the installation script finishes, it will automatically reboot the laptop. Once it starts up again, you should be greeted with the full desktop, and most of the required software set up - with some notable exceptions (see below).

## Post-installation setup

After the installation, there are a few more steps required to get everything set up and running smoothly. This is due to the laptops requiring credentials for various services at TAP-lab, which cannot be included in the public configuration for security reasons. These can all be set up by running a simple automated script which will pull the required credentials from a local server.

The credentials setup script can be run as follows:

1. Open the terminal by pressing `Ctrl + Alt + T` on the keyboard.
2. Run `credentials-setup` to start the credentials setup script.
3. The script will pull the following credentials from the local server, and set up the corresponding services on the laptop:
    - TAP-lab WiFi network credentials.
    - The mema network share credentials.
    - TAP-lab minecraft account credentials.
    - The Microsoft Edge browser configuration with the TAP-lab account.
    - The OrcaSlicer configuration.
4. After the script finishes, all of these services should be set up.

## Updating/Rebuilding the system

The system should automatically update itself using the auto update service, however it can also be manually updated by running `nrs` in the terminal.

This will pull the latest changes from this repo, and build the system configuration accordingly. NixOS stores all previous versions of the system, even when they are not used anymore. This can take up a lot of disk space over time, so adding the `-g` flag to `nrs` will clean up all the old generations of the system that are no longer needed after a successful update. You can also run `ncg` to run the garbage collection by itself.
