# Technical Guide

This page will outline the general scructure of the NixOS configuration, and how it works. More in-depth documentation of the setup can be found by reading through the comments in the configuration files themselves. The configuration for the laptops is fairly straightforward as far as NixOS configurations go, but can still be confusing for those unfamiliar with NixOS, so this page is here to provide an overwiew of how everything works, and where to find things in the configuration.

## [flake.nix](https://github.com/tap-lab/taplab-nix-config/blob/main/flake.nix)

The `flake.nix` file serves as the entry point for the NixOS configuration. Flakes can be very complex, but in this case it is simply used to import all of the necessary modules and configuration files. It serves as a way to collect the inputs and outputs of the configuration in one place, without defining much itself. The main thing of note in file is the imports, which is where all of the other modules(configuration files) are made available to the system configuration.

## [flake.lock](https://github.com/tap-lab/taplab-nix-config/blob/main/flake.lock)