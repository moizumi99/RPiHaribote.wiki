# Bugs and Limitations:
- As CSUD is used for mouse and keyboard, this software only supports keyboard and mouse that is supported by CSUD. So far, I found wired keyboards and mice have high chance of being recognized
- SDCARD.c has a bug that may prevents the use of some SDCARD.c. I have been informed about this issue, and am working on this.
- This version of Haribote has application compatibility with the original Haribote OS at c-code source level. The graphic viewer application that was bundled with the original Haribote is not included because of the assembler code.
- The extraction of compressed data in the original Haribote is not implemented.
- The support of ELF format used in the application is very rudimentary. Newly compiled application may not work. I am working on this.
- Only FAT16 is supported, and the support may not be complete. I am working on this
- Only tested with my Raspberry PI B+ rev2.0. It may not run on others. Future plan is to support Pi2, Pi zero, but no schedule defined.

# Old bugs
- There's a bug that affects tview. You can not extend the tview window. I am working on this. -> Fixed on Feb 19, 2017
