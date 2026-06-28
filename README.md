# OpenDVD
OpenDVD is a collection of Python scripts to dump and write the flash for various chipsets found on DVD burners and players.

Scripts will be available soon.

Curently:

MediaTek MT18xx, appears to be dual-core, core 1: Intel 8032/8051 based, core 2: ARC RISC? unsure yet but seems possible in firmware dump, has either 1MB or 2MB flash, to develop, if you get access to ARC or either 8032/8051, there is GCC prebuilts for ARC, not sure about 8051. 

Modern-ish Panasonic/Matshita drives, having Panasonic MN103x (MN103S, MN103ST) SoC, using its own architecture, thankfully binutils and GCC has upstream support for it. (if building yourself you need --target=mn10300-elf  flag)
