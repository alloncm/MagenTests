# MagenTests

Collection of test roms to check and verify the behavior of the Gameboy (mostly Color) during the development of my emulator - [MagenBoy](https://github.com/alloncm/MagenBoy)

## ColorBgOamPriority

The gameboy color has 3 different places where the priority between the Background layer and the OAM a layer can be declared.

This test verifies the reltions between those flags and the behavior when they colide.

Checkout the [PanDocs](https://gbdev.io/pandocs/Tile_Maps.html#bg-to-obj-priority-in-cgb-mode) for background on the CGB behavior.

### Test result

You should see 5 green squares and 3 half grren and half blue squares with no red lines

#### Expected results:

![image](images/bgb_color_bg_oam_priority.png)

## ColorOamInternalPriority

The gameboy color changes the way the PPU manages its internal OAM objects priority.

For more info checks the [PanDocs](https://gbdev.io/pandocs/OAM.html#drawing-priority).

### Test result

You should see 2 pairs of rectangles connected or touching each other.

#### Expected result

![image](images/sameboy_oam_internal_priority_expected.png)

## Vram DMA HBlank mode

This peripheral was added in the GameBoy Color and the HBlank mode turns out to be a bit tricky.

For more info check the [PanDocs](https://gbdev.io/pandocs/CGB_Registers.html#lcd-vram-dma-transfers).

One undocumented detail I found is that the HDMA HBlank should be halted when the CPU is halted.

### Test result

The screen should be all green!

Errors 
- Red screen - HDMA HBlank operation have been executed succesfully 
- Blue screen - HDMA HBlank operation have been executed even tought the CPU is halted

#### Expected result

<img src="images/expected_green_screen.png" width="160" height="144">

## KEY0 (CPU mode register) Lock After Boot

This register is CGB only and controls the mode of the system, mainly for compatibality with old DMG carts.

This register is being writen by the bootrom and get locked after 0xFF50 is written to.

### Test result

The screen should be all green!

## STAT register PPU mode upon PPU disabled

When the PPU is off (LCDC bit 7 is clear) the mode reported by STAT should be set to HBLANK mode (0).

This test is valid for both DMG and CGB machines.

### Test result

The screen should be all green! (White On DMG)

#### Expected result

<img src="images/expected_green_screen.png" width="160" height="144">

## MBC1/3/5 out of bounds RAM access

When attempting to access out of bounds RAM only the mapped address bits are being used (the high bits casuing the out of bounds will be ignored).

This test is valid for both DMG and CGB machines.

### Test result

The screen should be all green! (White On DMG)

#### Expected result

<img src="images/expected_green_screen.png" width="160" height="144">

## Original hardware

Special thanks to [ISSOtm](https://github.com/ISSOtm) and [AlexSutila](https://github.com/AlexSutila) for running the tests on original hardware, verifying they actually works and screenshoting the result.

Hardware screenshoots are at [images/hardware folder](images/hardware/)
