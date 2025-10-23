# SetBFree tonewheel engine CLAP port

C23 will be used with clang.

I will cut upper\lower\bass logic.

I need simple tonewheel generator in CLAP format without gui for embedded needs.

I will cut all the features except main Tonewheel generator. All state management, pgm parsing, midi, gui etc etc will be furiously cut out.

I will refactor engine into several small (I HOPE) files and port it from LV2 to CLAP.