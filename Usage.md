# How to run:
- Copy your Raspberry Pi Raspbian OS boot directory to a new SD CARD. Only the FAT16 region that includes kernel.img need to be copied. Format needs to be FAT16.
- Then, overwrite kernel.img in the new SDCARD with the one in /bin directory.
- Copy "xxx.out" files to the same directory. Copy "xxx.org" files as well.
- Insert the SDCARD to your Raspberry PI B+
- Connect USB keryboard and mouse (please see the limitation section).
- Connect display. (Only HDMI connection has been tested.)
- (Optional) Connect a loud speaker if you want to play music (Spoiler alert: very bad sound quality)
- And boot.

# Keys
- Shift + F2 : create a new console
- tab: Switch console
- F11: Move up the window

# Commands in the console
- mem: displays memory size and free size
- dir: shows root directory
- start: start an application. wait for completion
- ncst: start an application, without waiting for completion
- langmode [0/1/2]: change language mode (0=English, 1=Japanse SJIS, 2=Japanese EUC)
- exit: exit console
- cls: clear console

# Bundled applications
- type : display a text file content
- mmlplay : play mml data
- tview : text viewer (see limitation)
- invader: a game which doesn't look like but isn't too far different from an old console game
- bball: Show s a graphic demo
- calc : calculates equation
- there are some other small demo or debugging applications