# Klipper Configuration Files for a Modified Ender 3 V2 Printer

Welcome to the repository that houses meticulously crafted configuration files for a modified Ender 3 V2 printer, complete with the Sprite Pro Extruder, CR Touch, and a 4.2.7 silent board. Due to popular demand I added a config file for a 4.2.2 board.  These configuration files are specifically designed to empower you with unrivaled control and precision. 

## Overview

In this repository, you will find three essential configuration files: `printer.cfg`, `macros.cfg` and `Line_Purge.cfg`. These files have been expertly tailored to optimize the performance of your modified Ender 3 V2 printer, enabling you to push the boundaries of print quality, accuracy, and speed.

## Features

- **Unleash Your Printer's Potential**: With our diligently crafted configuration files, you can tap into the full capabilities of your modified Ender 3 V2 printer. Experience a new level of performance that surpasses your expectations.
- **Fine-Tuned for Perfection**: We have invested significant effort in fine-tuning every aspect of the configuration, ensuring that each parameter is carefully optimized to deliver exceptional print results consistently.
- **Seamless Integration**: The provided `printer.cfg` file seamlessly integrates with the popular Mainsail interface, making it effortless for you to incorporate these configurations into your existing setup. Simply copy and paste the contents into your own `printer.cfg` file via Mainsail.
- **Simplified Customization**: Our configuration files are designed to be easily customizable, empowering you to tailor the settings to your specific requirements or modifications. Feel free to tweak and refine the configurations as needed to achieve the desired outcome.


## Adaptive meshing and purge (no KAMP needed)

This config no longer uses KAMP, so there is nothing extra to install.

- **Adaptive bed mesh**: built into Klipper. `START_PRINT` calls `BED_MESH_CALIBRATE ADAPTIVE=1`, which probes only the area your print actually uses. It needs `[exclude_object]` (already in `printer.cfg`) and object processing turned on in Moonraker (see Getting Started).
- **Adaptive purge line**: `Line_Purge.cfg` is a standalone macro included in this repo. It was originally adapted from KAMP, but you only need this one file, not the KAMP repo or its Moonraker update manager entry.

### Upgrading from an older copy of this config

- Delete `Adaptive_Meshing.cfg` (or `Adaptive_Mesh.cfg`) and remove its `[include ...]` line from your `printer.cfg`.
- If you installed KAMP separately (for example a `KAMP_Settings.cfg` include or a `[update_manager Klipper-Adaptive-Meshing-Purging]` section in `moonraker.conf`), remove those too.
- This config targets current Klipper (v0.13 and later). Older copies will not start on current Klipper because `max_accel_to_decel` was removed; it is replaced here by `minimum_cruise_ratio`.

## Getting Started

  1. Clone or download this repository to get `printer.cfg` (or `4.2.2_printer.cfg` for a 4.2.2 board), `macros.cfg` and `Line_Purge.cfg`.

  2. In Mainsail, copy the contents of `printer.cfg` into your existing `printer.cfg`, then add `macros.cfg` and `Line_Purge.cfg` to the same folder.

  3. Turn on object processing in `moonraker.conf` so Klipper knows where each object is (used by the adaptive mesh, the purge line and Exclude Object):

      ```
      [file_manager]
      enable_object_processing: True
      ```

     Restart Moonraker after changing it. Files uploaded before this change will not have object data, so re-upload them.

  4. Set your slicer's start and end G-code:

      Cura start G-code:
      ```
      START_PRINT BED_TEMP={material_bed_temperature_layer_0} EXTRUDER_TEMP={material_print_temperature_layer_0}
      ```

      Bambu Studio / Orca Slicer start G-code:
      ```
      START_PRINT BED_TEMP=[bed_temperature_initial_layer_single] EXTRUDER_TEMP=[nozzle_temperature_initial_layer]
      ```

      End G-code (all slicers):
      ```
      END_PRINT
      ```

     Cura needs nothing extra for object data, since Moonraker adds it on upload. In Bambu Studio, "Exclude objects" must be on (the presets below already have it on).

  5. Enjoy the benefits of Klipper firmware.

## Slicer profiles

- **Cura**: `SlicerProfiles/*.curaprofile`
- **Bambu Studio**: `SlicerProfiles/BambuStudio/` has a printer, process and filament preset converted from the Cura profile. Import them with File > Import > Import Configs... and select all three `.json` files. Enable the Creality Ender-3 V2 0.4 nozzle system preset first, since these presets build on it. Then pick printer "Ender-3 V2 Sprite Klipper", process "0.20mm Klipper Sprite @Ender3V2" and filament "PLA Klipper Sprite @Ender3V2". The start/end G-code and Exclude objects are already set.
