# How fast it is

Measured on 23 December 2026 on one laptop: Ryzen 9 4900HS, 16 GB, Hyprland 0.57, btrfs. Medians.
"Recorded" is EchoFiles' own benchmark on the same laptop (its `bench/` folder); Nautilus was 50.2 then
and is 51.1 now. Milliseconds unless it says otherwise.

What to know when reading it:

- `efblood` is timed from starting the program to its end, about 2 ms of which is starting. EchoFiles
  and Nautilus are timed inside a running engine.
- EchoFiles waits until the disk has everything (`syncfs`) before it says it's done; `efblood` doesn't,
  like `cp` and Nautilus. The column "flushed" is `efblood` with the same wait.
- The phone was an emulator or a program that pretends to be one. Nothing here says how fast a real
  phone on Wi-Fi is, and nothing was compared with EchoConnect.

## Files, 10,000 at once

| | efblood | flushed | EchoFiles today | EchoFiles recorded | Nautilus recorded |
|---|--:|--:|--:|--:|--:|
| Copy files | 418 | 487 | 883 | 1,494 | 1,546 |
| Copy a folder | 312 | 335 | 441 | 831 | 1,483 |
| Move | 438 | 490 | 580 | 623 | 29,948 |
| Move to another drive | 610 | 622 | 1,457 | 1,755 | 25,171 |
| Trash | 506 | 601 | 853 | 1,394 | 14,537 |
| Restore | 444 | 517 | 628 | 977 | 30,047 |
| Undo a copy | 431 | 508 | 804 | 1,240 | 9,792 |
| Merge a folder, replacing all | 826 | 917 | 7,644 | 10,724 | 34,727 |
| Trash 10,000 files with one name | 511 | 570 | 875 | 853 | 127,340 |
| Copy beside 10,000 copies | 5.6 | 9.6 | 5.4 | 4.2 | 242 |

## Files, 1,000 at once

| | efblood | flushed | EchoFiles today | Nautilus today |
|---|--:|--:|--:|--:|
| Copy files | 49 | 100 | 103 | 153 |
| Copy a folder | 37 | **85** | 47 | 153 |
| Move | 51 | 61 | 65 | 2,806 |
| Move to another drive | 70 | 74 | 148 | 2,380 (recorded) |
| Trash | 62 | 130 | 135 | 947 |
| Restore | 56 | **66** | 60 | 2,436 |
| Undo a copy | 52 | 85 | 127 | 1,544 (recorded) |
| Merge a folder, replacing all | 81 | 137 | 740 | 4,451 (recorded) |
| Trash 1,000 files with one name | 61 | **129** | 117 | 2,324 |
| Copy beside 1,000 copies | **5.2** | **9.0** | 4.4 | 71 |

Bold: behind EchoFiles.

## The command line

Whole runs, with `ef`'s app and our keeper in memory.

| | efblood | ef | fd |
|---|--:|--:|--:|
| Best 20 | 3.3 | 5.9 | |
| One letter, best 50 | 12.4 | 32.8 | |
| All matches | 4.1 | 7.6 | |
| Count everything | 18 | 142 | |
| No match, with suggestions | 16.0 | 16.9 | |
| Two words and an ending | 3.0 | 5.5 | |
| Regular expression | 3.3 | 5.0 | |
| By size | 3.7 | 99 | |
| `fd` a project | 4.2 | 7.3 | 13.3 |
| `fd -u` a project | 4.5 | 10.5 | 13.3 |
| `fd --live -u`, whole drive | **82** | 71 | 108 |
| recent | 2.4 | 3.1 | |
| map | 5.9 | 9.8 | |
| why | 3.1 | 4.4 | |
| Summary | 16 | 38 | |
| Duplicates, 811 lines | **9.5** | 9.0 | |
| 1,000,000 files: best 50 of 500,000 | 16 (12 with keeper) | 34 (recorded: **10.9**) | |
| 1,000,000 files: make the index | 119 | 196 (recorded: 132 and 185) | |

## The window

From starting the program to its window, to a picture that stands still (with the compositor's own
animation), memory, and processor time. Each started with an empty home of its own.

| | | blood_file | EchoFiles | Nautilus |
|---|---|--:|--:|--:|
| Small folder | window | 59 | 137 | 969 |
| | still | 497 | 565 | 1,496 |
| | memory | 30 MB | 98 MB | 244 MB |
| | processor | 140 | 210 | 1,220 |
| 10,000 files | window | 52 | 145 | 1,019 |
| | still | 494 | 587 | 2,805 |
| | memory | 32 MB | 118 MB | 268 MB |
| | processor | 150 | 270 | 3,590 |
| 100,000 files | window | 56 | 176 | 1,032 |
| | still | 505 | 644 | 14,257 |
| | memory | 50 MB | 172 MB | 396 MB |
| | processor | 430 | 770 | 26,950 |

Recorded in September, 100,000 files: EchoFiles 117 to the window, 638 still, 221 MB; Nautilus 504,
10,787, 416 MB.

## The link

Against a pretend phone on the same machine, so this is the protocol's own cost, encrypted: 567 MB/s
sending, 861 MB/s fetching, 2,001 small files at 131 MB/s. The list of 100,000 files on a phone, read,
sent, checked and saved: 0.16 s.

## Archives

Seconds for the same real folder, next to the usual program. Bold: behind.

| | unpack here | unpack there | pack here | pack there |
|---|--:|--:|--:|--:|
| tar | 0.12–0.21 | 0.15–0.17 | | |
| tar.gz | 0.50–0.54 | 0.79–0.82 | 0.57 | 9.1 |
| tar.zst | 0.27–0.32 | 0.35 | 0.73 | 1.45 |
| tar.xz, our own | 0.62–0.75 | 2.2 | 13.1 | 88 |
| tar.xz, one stream | **3.2** | 2.1 | | |
| zip | 0.24–0.25 | 0.82–0.87 | 0.64 | 8.3 |
| 7z, our own | 0.65–0.73 | 2.25 | 12.7 | 93 |
| 7z, another's | **4.3** | 2.9 | | |

"There" is `bsdtar`. Ours packs on all cores and `bsdtar` on one, which is most of the difference.

## Servers

Milliseconds against a server on the same machine, so there's no network in it. 400 MB in one file, a
list of 1,000 names, 1,000 small files.

| | | here | there |
|---|---|--:|--:|
| FTP, curl | read | **331–374** | 164–176 |
| | write | **553–606** | 436–476 |
| | list | **25** | 19 |
| | small files | **1,450** | 1,213 (one connection) |
| FTPS, curl | read | 808–835 | 823–881 |
| | write | **876–1,031** | 790–872 |
| | small files | 2,442–2,513 | 2,492–2,772 |
| SMB, smbclient | read | **527–682** | 298–347 |
| | write | 669–706 | 587–963 |
| | list | 50 | 96 |
| | small files | 498 | 590 |
| SFTP, OpenSSH (test build) | read | 594–599 | 630–637 |
| | write | 847–981 | 909–957 |
| | list | 59 | 143 |
| | small files | 234 | 1,030 |
| SFTP, 20 ms away (test build) | read | 1,259–1,291 | 5,277 |
| | write | **5,589–5,649** | 5,230–5,269 |
| | list | 324 | 747 |

## Pictures and films

Milliseconds for one picture, 12 megapixels unless it says so. "One thread" is the usual decoder held
to one, because ours decodes on one.

| | here | there |
|---|--:|--:|
| H.264 | 236–254 | ffmpeg 223 |
| H.265 | 286 | ffmpeg 309 |
| VP9 | 382–404 | ffmpeg, one thread 374–396 |
| AV1 | **521–563** | dav1d, one thread 57–61 |
| A frame of a film, 640×360 | 4–25 | |
| Raw photo | 17–245 | |
| Sound: tags, cover, waves | 0.04–3; FLAC **45–57** | |
| Font | 5, with Chinese 32 | |

AV1 is nine times slower than dav1d, whose inner loops are written by hand for each processor. The
pictures are the same, bit for bit, on every stream that was compared.

## Programs in colours

`efblood show --color` next to `bat`, on TypeScript.

| | efblood | bat |
|---|--:|--:|
| 65 KB | 9 ms | 237 ms |
| 19 MB | 1.3 s | 57 s |
| What it defines, 19 MB | 1.1 s | |
