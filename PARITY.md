# Everything EchoFiles, `ef` and EchoConnect can do

Taken from their own sources on 23 December 2026: every message the window handles, every `ef` command, every Android module. `[x]` works in Blood and has been tried; for the phone that means on an emulator, not yet on a real one. An open box says what's missing. The rewrite is done when every box is ticked.

What stood in for the real thing: an Android emulator for the phone, a simulated radio for Bluetooth, and a pretend Google for Drive. None of them has met the real one yet.

Marked `+` are things the old programs can't do.

## Folders

- [x] List view with name, kind, size and time; sort by any of them
- [x] Grid view
- [x] Column view
- [x] Names first, details once they're known
- [x] Follows changes on disk
- [x] Each folder remembers its view, sort order and icon size
- [x] Icon size: bigger, smaller, default, Ctrl+wheel
- [x] Row density
- [x] A folder's own colour and icon
- [x] Peek into a folder by resting the pointer on it
- [x] Hidden files on and off
- [x] Filter as you type; with subfolders
- [x] Folder sizes
- [x] Thumbnails: pictures, videos, PDFs, fonts
- [x] `+` Thumbnails of raw photos, documents, covers and waves of sound
- [x] `+` How large each file is next to the largest, drawn under its size

## Getting around

- [x] Tabs: new, close, next, open a folder in one
- [x] Two folders side by side; switch side; open in the other side
- [x] Back, forward, up, home, reload
- [x] Path bar with parts to click; type a path
- [x] `~` in a typed path; addresses such as `smb://`
- [x] Sidebar: places
- [x] Sidebar: pinned folders, turning it off
- [x] Sidebar: sections that fold, dragging its edge
- [x] Drives with the room left on them
- [x] Jump to a name by typing
- [x] Command palette (Ctrl+K)
- [x] F1 sheet of shortcuts
- [x] Footer with the keys that matter now, and what's on the clipboard
- [x] 10xer keys (Yazi's)
- [x] Opens a folder given on the command line, in the window that's open or in one of its own (each window is a program of its own)
- [x] Runs in the background, starts at login

## Selecting and file work

- [x] Click, Ctrl, Shift, everything, invert, nothing; dragging a box
- [x] Copy, cut, paste; into a folder; as links; with other programs' clipboards
- [x] Drag and drop inside the window
- [ ] Drag and drop with other programs: written, both ways, but never tried against another program
- [x] Copy and move with progress, pause, cancel
- [x] Conflicts: replace, keep both, skip, for all of them
- [x] To the other side (F5, F6)
- [x] Rename; new folder; new file
- [x] Trash, restore, delete for good, empty
- [x] Undo and redo
- [x] Copy path, name, address, Windows path
- [x] Paste a picture from the clipboard as a file
- [x] Fix names Windows can't hold
- [x] Properties: size, times, owner, mode, Windows attributes; change them
- [x] Open; open with; open a terminal here
- [x] Context menu
- [x] Extract here
- [x] Extract with a password
- [x] Compress to zip and tar.*
- [x] 7z, bzip2, rar; with a password
- [x] `+` Archives open like folders

## Preview and media

- [x] Preview pane: pictures, text, folders, facts
- [x] `+` PDF pages, Markdown, tables, archive contents, sound waves, video frames
- [x] `+` A code viewer: 147 languages, an outline, folds, guides, a map, go to a line, the same word marked, colours shown as colours, the source of pages and drawings; `efblood show`
- [x] `+` What files say about themselves: singer, camera, place, font; `efblood about`
- [x] Decoders of our own or Blood's: PNG, JPEG, WebP, GIF, BMP, TIFF, SVG, AVIF, HEIC, H.264, H.265, VP8, VP9, AV1, MPEG-1, MPEG-2, MPEG-4 part 2 (DivX, Xvid), Motion JPEG; raw photos through the picture inside them. Interlaced H.264, MPEG-2 and MPEG-4 too, shown without combs (as `bwdif` does it, bit for bit; Shift D turns that off). Not: H.264 slice groups (nor does ffmpeg), DivX 3, WMV, WOFF2
- [x] `+` A player: H.264, H.265, VP8, VP9, AV1, MPEG-1/2 (DVDs, recordings), DivX/Xvid and old cameras' Motion JPEG, through the graphics card where it can; captions, tracks, speed; AV1's film grain; captions that are text (SRT, WebVTT, ASS, SSA, LRC, MP4's) and captions that are pictures (Blu-ray PGS, DVD VobSub, DVB; in the film or as `.sup` and `.idx`/`.sub` beside it)
- [x] `+` Sound: AAC, HE-AAC with both its versions, MP3, MP2, Opus, Vorbis, FLAC, ALAC, Dolby Digital and Plus
- [x] `+` `efblood watch`: a film for programs that can't watch one, with times, scenes and what's said
- [x] `+` `efblood watch --voice`: its sound for models that can listen, in pieces that know when they begin
- [x] `+` A picture editor with layers, masks, brushes, text, curves and an unlimited history; all of it in `efblood edit` as well
- [x] `+` Letters that join, stack or run from right to left (Arabic, Hebrew, Indian scripts, Thai) in names, documents, code and on pictures. Not yet: Sinhala, Khmer, Burmese, Tibetan
- [x] `+` GIFs move in the preview and are made from films; `efblood convert film.mp4 gif`
- [x] `+` Pictures into other kinds, by right click and with `efblood convert`

## Storage

- [x] `+` What takes the room: a flow from a folder into its parts, the largest files, kinds, endings, ages, sizes
- [x] `+` What can go: caches, build leftovers, the Trash, old downloads, broken links; and files that are there twice
- [x] `+` What grew and what shrank since the last look
- [x] `+` Memory: which programs hold how much, and ending one
- [x] `+` All of it as `efblood storage` and `efblood memory`, with `--json` and `--csv`

## Searching

- [x] An index of every name, kept current
- [x] The search box: this folder, everywhere
- [x] Results: open, show in folder, act on them
- [x] The phone's files in "everywhere", on the command line
- [x] The phone's files in the window's search; Drive in both
- [x] Settings for the index: folders, exclusions, caches, drives, rebuild

## Drives and Windows

- [ ] Mount, unmount, eject; ask before writing to Windows drives: written, never tried on a real drive
- [x] Drive letters for Windows volumes

## Network places

- [x] SMB, SFTP, FTP, FTPS (`+` WebDAV) of our own, tried against Samba, OpenSSH and test servers
- [x] Look for servers nearby; shares of a server; saved places; logins; copy the address

## Google Drive

- [x] Sign in; several accounts; My Drive, shared drives, single folders as places
- [x] Browse, open, copy both ways, trash and restore, rename the account
- [x] Room left; trouble shown and tried again; leaving safely with uploads under way
- [x] Index and live search; full text; cache size and clearing it
- [x] Google documents saved as files

## Phone, in the window

- [x] Pair by QR code or by hand; forget; several phones
- [x] Over Wi-Fi, USB and Bluetooth
- [ ] Over the internet: only through a VPN such as Tailscale, and that's untested; EchoFiles' own relay was a switch with nothing behind it
- [x] Phone screen: battery, signal, ring, do not disturb
- [x] Photos: grid, sorting, filters, queue, copy, import new ones
- [x] Files of the phone as folders; send files; accept or decline what it sends
- [x] Clipboard both ways, text and pictures
- [x] Notifications: see, dismiss, reply, press their buttons, mute an app
- [x] Texts: threads, write, contacts
- [x] Calls: who rings, mute, answer with a text
- [x] Media controls both ways; laptop battery warnings; laptop commands
- [x] Dictation (EchoScribe) from the phone's microphone
- [x] What the phone may do: files, clipboard, messages, notifications, auto-accept, relay, save folder, its picture

## Settings and the desktop

- [x] General, appearance, search, sidebar, phone, network, Drive, agents
- [x] The system's folder opener and file chooser; tray icon; notifications

## `ef`, as `efblood`

- [x] find with all its filters, live and from the index; `-x`, `-X`; `--json`
- [x] status, related, recent, map, mark, changed, dupes, why, wait, watch by the keeper
- [x] `+` The phone's files by size, date and ending too, not only by name; while it's away as well
- [x] `--drive`, `--drive-live`
- [x] phone photos, videos, media with all times and filters
- [x] phone send, get, ls, find, clip, notify, capture, status, cache
- [x] `+` pack, unpack, thumb, copy, move, trash, restore, undo, sizes: everything the window can do

## EchoConnect, as `echoblood`

- [x] Connection kept in the background, starts with the phone, widget, quick actions
- [x] Pairing: camera QR scan, by hand
- [x] Battery and signal
- [x] Bluetooth link
- [x] Calls, contacts, messages
- [x] Capture: photo and document scan for the laptop
- [x] Clipboard, with the system activities that make it work in the background
- [ ] Do not disturb both ways: from the phone to the laptop works; the other way was never tried
- [x] Laptop commands and laptop media controls
- [x] Files served to the laptop
- [x] Notifications and their buttons and replies
- [x] Photos list, thumbnails and backup
- [x] Ring
- [x] Share to the laptop from any app
- [x] Dictation: microphone to the laptop
- [x] All screens, themes and settings; the playful side of Blood
