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
