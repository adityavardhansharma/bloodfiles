# Everything EchoFiles, `ef` and EchoConnect can do

Taken from their own sources on 23 December 2026: every message the window handles, every `ef` command, every Android module. `[x]` works in Blood and has been tried; for the phone that means on an emulator, not yet on a real one. The rewrite is done when every box is ticked.

Marked `+` are things the old programs can't do.

## Folders

- [x] List view with name, kind, size and time; sort by any of them
- [x] Grid view
- [x] Column view
- [x] Names first, details once they're known
- [ ] Follows changes on disk
- [x] Each folder remembers its view, sort order and icon size
- [x] Icon size: bigger, smaller, default, Ctrl+wheel
- [ ] Row density
- [ ] A folder's own colour and icon
- [ ] Peek into a folder by resting the pointer on it
- [x] Hidden files on and off
- [ ] Filter as you type; with subfolders
- [ ] Folder sizes
- [ ] Thumbnails: pictures, videos, PDFs, fonts
- [x] `+` How large each file is next to the largest, drawn under its size

## Getting around

- [x] Tabs: new, close, next, open a folder in one
- [x] Two folders side by side; switch side; open in the other side
- [x] Back, forward, up, home, reload
- [x] Path bar with parts to click; type a path
- [ ] `~` in a typed path; addresses such as `smb://`
- [x] Sidebar: places
- [x] Sidebar: pinned folders, turning it off
- [ ] Sidebar: sections that fold, dragging its edge
- [x] Drives with the room left on them
- [ ] Jump to a name by typing
- [x] Command palette (Ctrl+K)
- [x] F1 sheet of shortcuts
- [ ] Footer with the keys that matter now, and what's on the clipboard
- [ ] 10xer keys (Yazi's)
- [ ] Opens a folder given on the command line; one running program for many windows
- [ ] Runs in the background, starts at login

## Selecting and file work

- [ ] Click, Ctrl, Shift, everything, invert, nothing; dragging a box
- [ ] Copy, cut, paste; into a folder; as links; with other programs' clipboards
- [x] Drag and drop inside the window
- [ ] Drag and drop with other programs
- [x] Copy and move with progress, pause, cancel
- [x] Conflicts: replace, keep both, skip, for all of them
- [x] To the other side (F5, F6)
- [x] Rename; new folder; new file
- [x] Trash, restore, delete for good, empty
- [x] Undo and redo
- [ ] Copy path, name, address, Windows path
- [ ] Paste a picture from the clipboard as a file
- [ ] Fix names Windows can't hold
- [ ] Properties: size, times, owner, mode, Windows attributes; change them
- [x] Open; open with; open a terminal here
- [x] Context menu
- [x] Extract here
- [ ] Extract with a password
- [x] Compress to zip and tar.*
- [ ] 7z, bzip2, rar; with a password
- [x] `+` Archives open like folders

## Preview and media

- [ ] Preview pane: pictures, text, folders, facts
- [ ] `+` PDF pages, Markdown, coloured code, tables, archive contents, sound waves, video frames
- [ ] Decoders of our own: PNG, JPEG, WebP, GIF, BMP, TIFF, SVG, AVIF, HEIC, H.264, H.265, VP9, AV1

## Searching

- [x] An index of every name, kept current
- [x] The search box: this folder, everywhere
- [ ] Results: open, show in folder, act on them
- [x] The phone's files in "everywhere", on the command line
- [ ] The phone's files in the window's search; Drive in both
- [ ] Settings for the index: folders, exclusions, caches, drives, rebuild

## Drives and Windows

- [ ] Mount, unmount, eject; ask before writing to Windows drives
- [ ] Drive letters for Windows volumes

## Network places

- [ ] SMB, SFTP, FTP, FTPS (`+` WebDAV) of our own
- [ ] Look for servers nearby; shares of a server; saved places; logins; copy the address

## Google Drive

- [ ] Sign in; several accounts; My Drive, shared drives, single folders as places
- [ ] Browse, open, copy both ways, trash and restore, rename the account
- [ ] Room left; trouble shown and tried again; leaving safely with uploads under way
- [ ] Index and live search; full text; cache size and clearing it
- [ ] Google documents saved as files

## Phone, in the window

- [ ] Pair by QR code or by hand; forget; several phones
- [ ] Over Wi-Fi, USB, Bluetooth and the internet
- [ ] Phone screen: battery, signal, ring, do not disturb
- [ ] Photos: grid, sorting, filters, queue, copy, import new ones
- [ ] Files of the phone as folders; send files; accept or decline what it sends
- [ ] Clipboard both ways, text and pictures
- [ ] Notifications: see, dismiss, reply, press their buttons, mute an app
- [ ] Texts: threads, write, contacts
- [ ] Calls: who rings, mute, answer with a text
- [ ] Media controls both ways; laptop battery warnings; laptop commands
- [ ] Dictation (EchoScribe) from the phone's microphone
- [ ] What the phone may do: files, clipboard, messages, notifications, auto-accept, relay, save folder, its picture

## Settings and the desktop

- [ ] General, appearance, search, sidebar, phone, network, Drive, agents
- [ ] The system's folder opener and file chooser; tray icon; notifications

## `ef`, as `efblood`

- [x] find with all its filters, live and from the index; `-x`, `-X`; `--json`
- [x] status, related, recent, map, mark, changed, dupes, why, wait, watch by the keeper
- [x] `+` The phone's files by size, date and ending too, not only by name; while it's away as well
- [ ] `--drive`, `--drive-live`
- [x] phone photos, videos, media with all times and filters
- [x] phone send, get, ls, find, clip, notify, capture, status, cache
- [x] `+` pack, unpack, thumb, copy, move, trash, restore, undo, sizes: everything the window can do

## EchoConnect, as `echoblood`

- [ ] Connection kept in the background, starts with the phone, widget, quick actions
- [x] Pairing: camera QR scan, by hand
- [x] Battery and signal
- [ ] Bluetooth link
- [ ] Calls, contacts, messages
- [x] Capture: photo and document scan for the laptop
- [ ] Clipboard, with the system activities that make it work in the background
- [ ] Do not disturb both ways
- [ ] Laptop commands and laptop media controls
- [x] Files served to the laptop
- [ ] Notifications and their buttons and replies
- [ ] Photos list, thumbnails and backup
- [ ] Ring
- [ ] Share to the laptop from any app
- [x] Dictation: microphone to the laptop
- [ ] All screens, themes and settings; the playful side of Blood
