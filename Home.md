# xStation Installation Troubleshooting

> **NOTE**: It is best to install xStation into a known working console. Some symptoms of console hardware failures can be similar to those of xStation installation issues, so ensuring the console works beforehand rules it out as a factor. If a console does not read discs, it may not be due to the disc drive so it is recommended to test the console with a known working optical drive before installing xStation.

### Contents
1. [Basic Checks](#basic-checks)
2. [QSB Installation](#qsb-installation-checks)
    - [Test Points](#test-points)
    - [FFC Cable](#ffc-cable)
    - [FFC Connector](#ffc-connector)
    - [Shorts](#check-for-shorts)
    - [Partial Shorts](#check-for-partial-shorts)
3. [Troubleshooting by Symptom](#troubleshooting-by-symptom)
    - [Black screen on boot](#black-screen-on-boot)
    - [Garbled/distorted sound on boot](#garbleddistorted-sound-on-boot)
    - [Freezing on the white PlayStation logo](#freezing-on-the-white-playstation-logo)
    - [Booting straight into BIOS screen](#booting-straight-to-bios-screen)
    - [Please insert PlayStation disc](#please-insert-playstation-disc)
    - [Cannot change disc or access BIOS screen](#cannot-change-disc-or-access-bios-screen)
4. [Discord Help Channel](#discord-help-channel)

## Basic Checks
- Ensure the the FFC cable is fully inserted and in the correct orientation.
- xStation will not boot into the loader unless the lid switch is pressed on the console, so either assemble the console fully and ensure the lid switch is engaging or manually press the switch in order to test the installation.

## QSB Installation Checks
The overwhelming majority of xStation issues are caused by xStation QSB installation issues.

### Test points
Upon completion of the install, use the test point diagrams on [this page](https://github.com/x-station/xstation-issues?tab=readme-ov-file#test-points) to check continuity with a multimeter between the numbered pins of FFC connector and their respective test points. This check does not completely rule out a bad/weak connection, as sometimes the pressure from the probe on the QSB can temporarily restore a bad connection. The points marked * represent ground and can be checked for continuity with any ground point on the board (e.g. the pads for the RF shield). If any points do not show continuity, reflow the solder at those points, ensuring the iron tip is touching the console PCB underneath and pressing the QSB down with your other hand. Then, test again.

### FFC cable
Visually inspect the FFC cable. If the case modification shown [here](https://github.com/x-station/xstation-releases/wiki/xStation-ODE-installation-guide-for-the-PU-18-Playstation-1-motherboard#11-the-difficult-part-is-now-finished-but-the-lower-part-of-the-ps1-case-still-needs-to-be-prepared-cut-off-the-small-plastic-pin-marked-below-in-red-this-is-necessary-to-prevent-the-flex-cable-from-breaking-during-installation) is not performed, the FFC cable may be damaged when the console is assembled. The FFC cable can be tested using a multimeter in continuity mode, by placing a probe on the pins on either side of the cable to ensure it has continuity.

### FFC connector
If the QSB is being reused from a previous installation, the FFC connector may be damaged. Visually inspect it for signs of warping, and confirm a good connection to the FFC cable by inserting the cable into the connector and checking continuity between the connector pins and the other end of the cable.

### Check for shorts
Perform a visual inspection of the board, looking for areas where solder is bridging two points on the board and causing a short circuit. This can usually occur on or around the QSB, or on the DSP chip with lifted pins. Stray loose blobs of solder (or anything metal such as screws) can cause shorts anywhere in the system - so perform a full visual inspection. Using a multimeter in continuity mode, check nearby points on the QSB for continuity with each other and with ground. They should show no continuity (and only the ground points should have continuity with ground). If any points show continuity where they should not, reflow the affected area. If there is too much solder, it can be removed with solder wick. Sometimes the short may be underneath the board but removing excess solder from above may be enough to clear it.

### Check for partial shorts
Perform the same checks as above, but with the multimeter set to resistance mode. Generally the resistance measurement between the various points on the board should show a high value (in excess of 1000 ohms). If you see any low resistance values, treat it as a short and try to clear it. Excess remaining flux can sometimes cause shorts like this, so ensure that unspent flux is cleaned up after installation and try not to let much flux get underneath the QSB during installation.

## Troubleshooting by Symptom

### Black screen on boot
- **Symptom**: Console is unresponsive on power up - no boot screen, just black.
- **Possible Cause**: This can be caused by one of the following:
    - **No power to xStation**
      This could be due to a blown fuse in the PlayStation or a short in the installation. Check for shorts using the instructions [here](#check-for-shorts) and clear any that you find. Check the fuses in the PS1 for continuity, any that are blown will need to be replaced. **NOTE**: If a fuse is blown in a previously working console, it was likely due to an installation problem such as a short, so ensure that is resolved before powering on the system again.
    - **APLL wire missing or damaged**
      If the APLL wire is not properly soldered, it will result in a black screen. Check for continuity and check for physical damage on the APLL wire. It is possible for the APLL wire to get pinched onto a ground plane during assembly, which may cause a short and blow a fuse. So if you still experience a black screen after replacing the APLL wire, check the fuses.
    - **FFC cable installed incorrectly**
      The xStation will not start if the FFC cable is not installed correctly. Ensure that it is properly seated in both ends and in the correct orientation, as seen in the [installation guide](https://github.com/x-station/xstation-releases/wiki) for your system.


### Garbled/distorted sound on boot
- **Symptom**: The console boot sound is distorted and the console freezes.
- **Possible Cause**: This can occur if pins were lifted on the wrong chip during installation - ensure you lifted pins on the DSP chip and not the SPU chip (check the [install docs](https://github.com/x-station/xstation-releases/wiki) for your board revision). If the wrong pins are lifted: carefully restore them - being careful not to snap them and checking there are no shorts, then lift the pins on the correct chip.

### Freezing on the white PlayStation logo screen
- **Symptom**: Console is unable to boot past the initial PlayStation logo screen
- **Possible Cause**: This is a common symptom caused by a variety of installation issues - run through the installation checks listed [here](#qsb-installation-checks).

### Booting straight to BIOS screen
- **Symptom**: Unable to access the xStation menu, the console boots straight to the BIOS screen.
- **Possible Cause**: This may occur when the lid switch is not properly engaging. Ensure the lid switch is engaging properly when the lid is closed, or manually press down the switch if testing the installation prior to assembly.

### Please insert PlayStation disc
- **Symptom**: Attempting to boot the console produces a "Please insert PlayStation disc" screen.
- **Possible Cause**: The xStation contains PsNee functionality, if you see this screen it can mean these signals are not properly connected. Check the QSB points corresponding to FFC connector pins 3, 5 and 13.

### Cannot change disc or access BIOS screen
- **Symptom**: The console always boots into the xStation loader, even with the lid open. When loading a disc queue, opening and closing the lid does not change the disc.
- **Possible Cause**: This is likely due to the lid switch always being engaged for some reason. Check for shorts in the lid switch, or prior mods on the console (such as disc swapping mods) that permanently tied the lid switch signal to ground. Also check the lid switch signal connection on the xStation QSB (FFC connector pin #?) If you have any other mods that interact with the lid switch, ensure they are configured correctly and check their documentation.

## Discord help channel
If you are still having issues after reading this document please join the **#xstation-help** channel in the [Classic Gaming Discord](https://discord.gg/nRuz8DCW) and community members there will try to assist you further. Please be patient when asking for assistance there, as we are an international community and members may not be available throughout the day.