dosemu2 supports both clipboards known to the linux community.
These are "primary selection" and, well, a "clipboard".

## Primary selection
Hold Shift key and select a text area with Left and Right mouse buttons.
Left button needs to be pressed when extending selection area, and Right
button extends the selection by a click.

Use Ctrl-Shift to create the rectangular selection area.

Use Shift+Middle mouse button to paste from the primary selection buffer.

## Clipboard
Clipboard support comes in "non-native" and "native" modes.
Use Ctrl-Alt-c to switch between modes. Note that Clipboard
is only accessible by the clipboard-aware DOS programs, which
are few.

### Non-native mode
This mode is default and is made for security, to avoid the DOS program
from directly talking to the host clipboard (and stealing your password
from there). It maintains the separate DOS clipboard buffer and requires
some manual interaction from the user to sync that buffer with the host's
clipboard. The following actions are available:

* Shift-Alt-Lmb - copy DOS clipboard to host's
* Shift-Alt-Mmb - copy host's clipboard to DOS
* Shift-Alt-Rmb - clear DOS clipboard without syncing to host

### Native mode
Once you trust your DOS application, just press Ctrl-Alt-c to
allow it to directly access the host's clipboard buffer. No
extra actions are required in this mode.

### Mode selection
You can set `$_SDL_clip_native = (on)` to enable native
clipboard access for SDL back-end permanently.

Use `c` flag with `-t` (eg `-t:c`) to enable native
clipboard access for terminal mode.

## Clipboard tools
[toclip](https://pushbx.org/ecm/download/toclip.zip)
is an open-source (GPL) tool for clipboard access.

[wclip](https://www.horstmuc.de/int/wclip22.zip)
is another tool for manipulating the DOS clipboard content.

Both tools come with a manual, so please refer to it for
the usage examples.