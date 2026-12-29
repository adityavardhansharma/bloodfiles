# How fast it is

Measured from 23 to 27 December 2026 on one laptop: Ryzen 9 4900HS, 16 GB, Hyprland 0.57, btrfs. Medians.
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
| Copy files | 345 | 365 | 940 | 1,494 | 1,546 |
| Copy a folder | 334 | 381 | 502 | 831 | 1,483 |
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
| Copy files | 53 | 60 | 99 | 153 |
| Copy a folder | 33–40 | 43–46 | 48 | 153 |
| Move | 51 | 61 | 65 | 2,806 |
| Move to another drive | 70 | 74 | 148 | 2,380 (recorded) |
| Trash | 67 | 100 | 139 | 947 |
| Restore | 53–59 | **65–71** | 60 | 2,436 |
| Undo a copy | 52 | 85 | 127 | 1,544 (recorded) |
| Merge a folder, replacing all | 81 | 137 | 740 | 4,451 (recorded) |
| Trash 1,000 files with one name | 61 | **129** | 117 | 2,324 |
| Copy beside 1,000 copies | **5.2** | **9.0** | 4.4 | 71 |

Bold: behind EchoFiles. Copying a folder and restoring were measured again on 29 December, in both
orders: whoever comes after EchoFiles pays for what it left to write. Copying beside 1,000 copies is
behind by less than the 2 ms that starting the program takes.

## The command line

Whole runs by turns on 26 December, with `ef`'s app and our keeper in memory. The laptop's clock
changes, so rows compare within themselves and not with each other. Bold: behind.

| | efblood | ef | fd |
|---|--:|--:|--:|
| Best 20 | 5.7 | 8.6 | |
| One letter, best 50 | 17.7 | 56 | |
| All matches | 5.5 | 9.5 | |
| Count everything | 23 | 186 | |
| No match, with suggestions | 23.4 | 26.1 | |
| Two words and an ending | 4.5 | 8.0 | |
| Regular expression | 4.4 | 6.2 | |
| By size (`ef` also reads four files in a cache folder) | 5.6 | 154 | |
| `fd` a project | 6.6 | 10.1 | 15.3 |
| `fd -u` a project | 6.7 | 14.3 | 16.1 |
| `fd --live -u`, whole drive | 93 | 117 | 153 |
| recent | 4.1 | 5.6 | |
| map | 6.3 | 13.6 | |
| why | 2.9 | 3.8 | |
| Summary | 25 | 47 | |
| Duplicates, 811 lines | **8.0** | 13.4 | the running helper answers when there is little to read |
| 1,000,000 files: best 50 of 500,000 | 16 (12 with keeper) | 34 (recorded: **10.9**) | |
| 1,000,000 files: make the index | 119 | 196 (recorded: 132 and 185) | |

Without the keeper, and right after it starts, a search for a name that doesn't exist reads more
from the disk: 110–185 ms.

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
| tar.xz, one stream (95 MB, 240 MB unpacked) | **2.16** | 1.96 | | |
| zip | 0.24–0.25 | 0.82–0.87 | 0.64 | 8.3 |
| 7z, our own | 0.65–0.73 | 2.25 | 12.7 | 93 |
| 7z, another's (the same files) | **2.86** | 2.67 | | |

One stream can only be read from front to back, on one core. There the usual library has its inner
loop written by hand in assembly, and ours is 7 to 10 percent behind it.

"There" is `bsdtar`. Ours packs on all cores and `bsdtar` on one, which is most of the difference.

## Servers

Milliseconds against a server on the same machine, so there's no network in it. 400 MB in one file, a
list of 1,000 names, 1,000 small files.

| | | here | there |
|---|---|--:|--:|
| FTP (vsftpd), curl | one file to disk | 205–211 | 698–812 |
| | read through the folder; curl throws it away | **195–232** | 123–132 |
| | write | **375–422** | 336–378 |
| | list | 14–18 | 12–21 |
| | small files, down | 170–271 | 596–865 (eight connections: 414–536) |
| | small files, up | 201–232 | |
| FTPS (vsftpd), curl | read | 381–392 | 364–398 |
| | write | **486–617** | 449–530 |
| | list | 21–22 | 23–28 |
| SMB, sealed (Samba), smbclient | read | **370–383** | 324–352 |
| | write | 357–380 | 446–511 |
| | list | 22–29 | 3–34 |
| | small files | 327 | 591 |
| SFTP, OpenSSH (test build) | read | 526–662 | 626–635 |
| | write | 693–866 | 836–886 |
| | list | 57 | 166 |
| | small files | 166 | 1,160 |
| SFTP, 20 ms away (test build) | read | 1,259–1,291 | 5,277 |
| | write | 1,795–1,825 | 5,230–5,340 |
| | list | 324 | 747 |

From 28 December, except one file to disk and small files over FTP (the 26th) and the server 20 ms
away. The servers are the real ones, and `smbclient`'s start is left out. Ours goes through a mounted
folder, as every program sees it, and theirs doesn't: what comes is copied twice more. What's left is
the servers' own work. Two connections at the same time read over SMB no faster than one, and
sealing FTPS on four processors took more of them and no less time.

## Pictures and films

Milliseconds to decode one picture of 12 megapixels, by turns, the middle of 15 runs. Both on all
cores; "one thread" is ffmpeg held to one, which is no slower for a single picture except with AV1.

| | here | there |
|---|--:|--:|
| H.264 | 76 | ffmpeg 78, one thread 81 |
| H.265 | 70 | ffmpeg 113, one thread 120 |
| VP9 | 53 | ffmpeg 97, one thread 105 |
| AV1 | **59** | dav1d 55 with its start, ffmpeg 55, one thread 93 |
| A frame of a film, 640×360 | 4–25 | |
| Raw photo | 8–130 | |
| Sound: tags, cover, waves | 0.04–3; FLAC 19–21 | |
| Font | 5, with Chinese 32 | |

For each bit of work theirs are still quicker: their inner loops are written by hand for each
processor, and on one core dav1d needs about two thirds of our time. Ours makes up for it by spreading
a single picture over the cores. The pictures are the same, bit for bit, on all 42 streams that have
something to be compared with.

Making a GIF from a film takes 0.57 s here and 7.7 s with ffmpeg's palettes, closer to the film.
A 12 megapixel JPEG is written in about 6 ms, at ffmpeg's quality or better for the same size.

### Playing a film, next to mpv

Processor time while a film plays in a window, in percent of one core, and memory. mpv both ways:
with the graphics card's decoder and without.

| | here | mpv, card | mpv, no card |
|---|--:|--:|--:|
| VP9, 1080p, 60 a second | 6.6 %, 236 MB | 15.2 %, 314 MB | 79.6 %, 404 MB |
| H.265, 10 bit | 6.6–7 %, 207 MB | 15.6 %, 338 MB | 87.6 %, 568 MB |
| H.264 with sound | 9.8 %, 185 MB | | |
| AV1, 1080p, 60 a second | 42–49 %, 270–316 MB | no card here has it | 55 %, 409 MB |
| Television in halves, 1080i, H.264, shown without combs | 36.5 %, 354 MB | | 45.7 %, 524 MB, 22 pictures dropped |

The card decodes films here too, asked directly through the driver. The rows above are from before
AV1 and H.264 were made faster on 28 December.

### Without the card: H.264 and AV1

Decoding alone, on 28 December. Millions of processor cycles on one thread, the best of three.
ffmpeg needs about 270 of its own just to start, which counts for much in the short films and for
nothing in long ones: the last column leaves them out.

| | here | there | there, once started |
|---|--:|--:|--:|
| H.264, 1080p, 90 pictures | **1,654** | ffmpeg 1,667 | 1,400 |
| H.264, 1080p, 90 pictures, at many bits | **2,448** | ffmpeg 2,481 | 2,210 |
| H.264 in halves, 1080i, high quality, 377 pictures | **16,846** | ffmpeg 15,061 | 14,790 |
| AV1, 1080p, 151 pictures | **2,633** | dav1d 1,680 | |
| AV1, 10 bit | **978** | dav1d 651 | |

So theirs still need less for each picture: ffmpeg's H.264 about 10 to 20 %, dav1d about a third.
AV1 took 3,127 and 1,074 before. Seconds on the clock for the longer H.264 film, and milliseconds for
the first AV1 film:

| Threads | H.264 here | ffmpeg | AV1 here | dav1d |
|--:|--:|--:|--:|--:|
| 1 | **2.03** | 1.94 | | |
| 4 | 0.70 | 0.82 | **345** | 284 |
| 8 | 0.56 | 0.65 | | |
| 16 | 0.47 | 0.59 | **314** | 258 |

AV1 is decoded by our own code from beginning to end, exactly as dav1d does on all 58 test films;
H.264, H.265, VP9 and VP8 exactly as ffmpeg does on the same test streams as before.

### Older films

Decoding alone, one thread, millions of processor cycles. Fewer is better.

| | here | ffmpeg |
|---|--:|--:|
| MPEG-2, 1080p, 60 a second | 5,303 | 5,304 |
| MPEG-2, 4:2:2 test film | 249 | 285 |
| MPEG-2, small test film | 300 | 390 |
| DivX kind, small, B pictures | 93 | 207 |
| DivX kind, small, quarter points | 146 | 236 |
| Xvid, small, bent pictures and quarter points | 158 | 240 |
| DivX kind, 1080p at 108 Mbit/s | 7,182 | 7,208 |
| VP8, 1080p, 91 pictures | **1,144** | 1,109 |
| Motion JPEG, 1080p, 4:2:2, 40 pictures | 672 | 965 |
| Taking the combs out of those | 4,138–4,198 | 3,802–4,388 |

VP8 is right to the last bit on all 17 of the format's own test streams, Motion JPEG on five kinds of
JPEG, and films in halves on every H.264 test stream that ffmpeg can read. The combs are taken out as
ffmpeg's `bwdif` does it, bit for bit; that is its best filter for it.

The small films are over so quickly that ffmpeg's own start counts there.

Every picture is the same as ffmpeg's plain C decoder makes, bit for bit, on all test films (14 of
MPEG-4 part 2), with these exceptions, where ffmpeg isn't what the standard says: two MPEG-2 test
streams whose waves go beyond what's allowed, five H.265 streams with lossless squares, and B pictures
of interlaced MPEG-4 when ffmpeg uses several threads (with one it agrees). Lavc also forgets one
movement where a slice begins, writing as well as reading; for films it wrote ours does the same.

### Sound

Billions of processor cycles for a whole file, ffmpeg held to one thread. Fewer is better.

| | here | ffmpeg |
|---|--:|--:|
| Opus | 2.06 | 2.74 |
| AAC | 0.70 | 1.14 |
| HE-AAC, 7 minutes | 1.63 | 2.18 |
| HE-AAC v2, 7 minutes | 1.34 | 2.17 |
| Vorbis | 0.87 | 1.36 |
| MP3 | 1.25 | 1.49 |
| MP2 | 0.76 | 1.21 |
| FLAC | 0.94 | 1.88 |
| ALAC | 2.72 | 3.63 |
| Dolby Digital | 0.79 | 1.12 |
| Dolby Digital Plus, 7.1 | 1.73 | 1.92 |

HE-AAC differs from ffmpeg's by less than one part in a million. That was checked on eight files
made with Fraunhofer's encoder; none of them used phases or 34 bands, which are written but untested.

## Storage

Everything below a folder with 651,000 files in 67,000 folders, 66 GB, already in memory: 0.39 s, and
`du -s` needs 2.38 s. The totals are the same to the byte.

## Programs in colours

`efblood show --color` next to `bat`, on TypeScript.

| | efblood | bat |
|---|--:|--:|
| 65 KB | 9 ms | 237 ms |
| 19 MB | 0.6 s | 57 s |
| What it defines, 19 MB | 1.1 s | |
