# Klipper Configuration Files for a Modified Ender 3 V2 Printer

Welcome to the repository that houses meticulously crafted configuration files for a modified Ender 3 V2 printer, complete with the Sprite Pro Extruder, CR Touch, and a 4.2.7 silent board. Due to popular demand I added a config file for a 4.2.2 board.  These configuration files are specifically designed to empower you with unrivaled control and precision. 

## Overview

In this repository, you will find three essential configuration files: `printer.cfg`, `macros.cfg` and `Line_Purge.cfg`. These files have been expertly tailored to optimize the performance of your modified Ender 3 V2 printer, enabling you to push the boundaries of print quality, accuracy, and speed.

## Features

- **Unleash Your Printer's Potential**: With our diligently crafted configuration files, you can tap into the full capabilities of your modified Ender 3 V2 printer. Experience a new level of performance that surpasses your expectations.
- **Fine-Tuned for Perfection**: We have invested significant effort in fine-tuning every aspect of the configuration, ensuring that each parameter is carefully optimized to deliver exceptional print results consistently.
- **Seamless Integration**: The provided `printer.cfg` file seamlessly integrates with the popular Mainsail interface, making it effortless for you to incorporate these configurations into your existing setup. Simply copy and paste the contents into your own `printer.cfg` file via Mainsail.
- **Simplified Customization**: Our configuration files are designed to be easily customizable, empowering you to tailor the settings to your specific requirements or modifications. Feel free to tweak and refine the configurations as needed to achieve the desired outcome.


## Adaptive meshing and KAMP purge

Adaptive meshing (probing only the area your print actually uses) is now built into Klipper, so `START_PRINT` simply calls `BED_MESH_CALIBRATE ADAPTIVE=1`. The old KAMP `Adaptive_Meshing.cfg` is no longer needed. If you are upgrading from an older copy of this config, delete `Adaptive_Meshing.cfg` (or `Adaptive_Mesh.cfg`) and remove its `[include ...]` line from your `printer.cfg`.

The adaptive purge line still comes from KAMP (`Line_Purge.cfg`). Find out more about KAMP, https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging

This config targets current Klipper (v0.13 and later). Older copies of this config will not start on current Klipper because `max_accel_to_decel` was removed; it is replaced here by `minimum_cruise_ratio`.

## Getting Started

To embark on this journey of enhanced printing capabilities, follow these steps:

  1. Clone or download this repository to obtain the `printer.cfg`, `macros.cfg` and `Line_Purge.cfg` files.

  2. If you are using Mainsail, copy and paste the contents of the `printer.cfg` file into your existing `printer.cfg` file.
   add the following files to the same directory as the `printer.cfg` file:
   `macros.cfg` and `Line_Purge.cfg`

  3. You will also need to ensure the following is defined in moonraker.conf:
  
      [file_manager]
      enable_object_processing: True

  4. Replace the slicer's custom start and end g-code scripts with:

      Starting G-Code:
        START_PRINT BED_TEMP={material_bed_temperature_layer_0} EXTRUDER_TEMP={material_print_temperature_layer_0} 

      Ending G-Code:
        END_PRINT

  5. Enjoy the benefits of Klipper firmware and witness the remarkable improvements in your printing endeavors.

