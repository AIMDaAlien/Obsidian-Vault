---
tags: [homelab, storage, zfs, debian, hardware, backup, reliability]
created: 2026-12-25
publish: true
summary: "How my home server decides where to keep things: fast drives for busy stuff, two matching drives for photos, one huge drive for everything big."
---

# How My Server Stores Stuff

> [!info] Where this is at
> 2026-12-26. It's built and everything is running on it. All the drives passed their tests, and all 4,841 photos and videos match the fingerprints saved when they were uploaded. Snapshots and nightly backups are on too, and I've tested getting the photos and their database back from the backup. The second copy in the spare room comes later.

## What This Is

I have a computer at home that runs my own version of a bunch of things you'd normally pay a company for. My photos, file syncing, smart home stuff, a private search engine, my websites.

All of that has to live somewhere. This note is about where, and why it isnt just one big drive.

I'm also moving off Unraid, which is the paid system the server used to run. The new one is Debian. It's free, and all the settings are plain text files, so an AI agent can read the whole setup and help me run it.

## The Short Version

Think of a workshop. You keep the tools you use all day on the bench. You lock the valuable stuff in a safe. The big boxes go in the warehouse out back.

Same idea here. 8 drives, split into 5 areas.

![[images/home-server-storage-map.svg|760]]

- **The engine** runs the server. If it dies I reinstall it. Annoying, but nothing of mine is on it.
- **The workbench** is 3 fast drives working as a team. Apps and databases are constantly reading and writing tiny things, so they get the speed.
- **The safe** is 2 drives holding the exact same thing. Photos go here because I cant retake them.
- **The warehouse** is 1 massive drive. Mac backups, downloads, old archives.
- **The spare room** is an older drive that'll hold a second set of backups.

## What Happens When I Take a Photo

This is my favorite example because one photo uses almost every area.

```mermaid
flowchart TD
  A["I take a photo"] --> B["Immich, my photo app,<br/>picks it up"]
  B --> C["Original photo<br/>goes in the safe, on 2 drives"]
  B --> D["Small preview and the search info<br/>go on the workbench"]
  D --> E["Scrolling is quick, because<br/>it only loads the small ones"]
  C -->|"every night"| F["Copy in the warehouse"]
  D -->|"every night"| F
  F -.->|"after that"| G["Second copy in the spare room"]
```

When it's all done, every original photo sits on 4 different drives.

## How Much Room There Is

![[images/home-server-storage-capacity.svg|760]]

You might notice the numbers are smaller than what's printed on the drives. A 16 TB drive shows up as about 14.5. Nobody stole it. Drive makers and computers just count a terabyte differently.

The workbench and the safe also give up some room on purpose. That's the price of a drive being able to die without me losing anything.

## The Clever Bit

The safe is easy to understand. Two drives, same files. You get the room of 1.

The workbench does something smarter. It has 3 drives and i get the room of 2, but any 1 of them can still die. It works because of basic math.

![[images/home-server-storage-parity.svg|720]]

The real thing spreads that total across all 3 drives instead of keeping it on one, but the idea is the same.

There's one more trick. Every time the server saves something, it also saves a little fingerprint of it. When it reads the file later, it checks the fingerprint. If a drive quietly messed something up, the server notices and fixes it from the other drive.

## What It Doesnt Protect Me From

- **The house.** Every copy is in one building. A fire or a break-in could take all of it. I'm skipping an off-site copy for now. When i add one, photos go first.
- **The warehouse drive dying.** Downloads and archives only have 1 copy. My Mac backups are there too, but the Mac still has the real files.
- **Me deleting something.** The safe copies my mistakes to both drives instantly. Snapshots will fix that, and those get set up with the nightly backups.
- **Old drives.** The two in the safe have been running for about 7.6 years each. That's exactly why there are two.

---

# The Nerdy Bit

Everything past here is specs and numbers. If you came for the workshop story, you're done.

## Rig

| Part                 | What it is                                            |
| -------------------- | ----------------------------------------------------- |
| **CPU**              | Intel i5-13600K, 14 cores, 20 threads                 |
| **RAM**              | 128GB DDR4-3200, 4x 32GB, no ECC                      |
| **Motherboard**      | MSI PRO Z690-A WIFI DDR4                              |
| **GPU**              | RTX 3060, not used by anything yet on the new system  |
| **Drive controller** | LSI SAS2308, runs the SAS hard drives                 |
| **OS**               | Debian 13.8, kernel 6.12                              |
| **Storage**          | OpenZFS 2.3.9                                         |
| **Apps**             | Docker Compose, all the settings kept in one git repo |

## Drives

| Area     | Drive                | Size  | Link or speed  | Hours on | Written so far |
| -------- | -------------------- | ----- | -------------- | -------- | -------------- |
| `system` | Samsung MZVKW512     | 512GB | PCIe 3.0 x4    | 6,352    | 49.6TB         |
| `fast`   | Micron MTFDKBA512TFH | 512GB | PCIe 4.0 x4    | 466      | 4.0TB          |
| `fast`   | WD SN740             | 512GB | PCIe 4.0 x4    | 1,385    | 28.3TB         |
| `fast`   | SK hynix PC801       | 512GB | PCIe 4.0 x4    | 98       | 2.1TB          |
| `safe`   | Seagate ST2000NM0045 | 2TB   | SAS, 7200 rpm  | 66,774   | -              |
| `safe`   | Seagate ST2000NM0045 | 2TB   | SAS, 7200 rpm  | 66,702   | -              |
| `bulk`   | WD WUH721816AL5204   | 16TB  | SAS, 7200 rpm  | 5,024    | -              |
| `spare`  | HGST HUS724040ALA640 | 4TB   | SATA, 7200 rpm | 58,850   | -              |

A dash means i didnt note that number down. About 2TB of what's written on the Micron and the SK hynix is just my own testing.

## How It's Laid Out

| Pool | Layout | Raw | Usable | Can lose |
|---|---|---|---|---|
| `system` | ext4, single drive | 512GB | 0.44 TiB | 0 |
| `fast` | RAIDZ1, 3 drives | 1.5TB | about 0.93 TiB | 1 |
| `safe` | mirror, 2 drives | 4TB | about 1.8 TiB | 1 |
| `bulk` | single drive | 16TB | about 14.5 TiB | 0 |
| `spare` | single drive | 4TB | about 3.6 TiB | 0 |

ZFS keeps a little for itself, so the real numbers land slightly under these.

Every pool uses `ashift=12`, `compression=lz4` and `atime=off`. A few folders get their own settings:

| Dataset | Setting | Why |
|---|---|---|
| `fast/db` | `recordsize=16k` | Postgres works in 8K pages, so small blocks mean less wasted reading and writing |
| `safe/immich` | `recordsize=1M` | Photos are big and get read start to finish |
| `bulk/timemachine` | `recordsize=1M`, `quota=1.5T` | Time Machine eats every bit of room you give it |
| `bulk/downloads` | `recordsize=1M` | Big files again |

**Why a mirror for photos and RAIDZ1 for apps?** With 2 drives a mirror is the obvious pick, and rebuilding one is just a straight copy. With 3 small SSDs, RAIDZ1 gets me 2 drives of room instead of 1, and SSDs are quick enough that the extra math doesnt matter for what i run.

**Why is `bulk` ZFS if it's just 1 drive?** It can take `zfs send` copies from the other pools, and it still catches corruption. It just cant fix it alone.

## What The Tests Said

Before trusting a drive i make it prove itself. The Micron and the SK hynix got completely filled 4 times with different patterns, and every single block got read back and checked.

| Drive | Test | Average write | Average read | Bad blocks |
|---|---|---|---|---|
| Micron | 4 full passes, 1h 2m | about 840 MB/s | about 1,600 MB/s | 0 |
| SK hynix | 4 full passes, 41m | about 1,090 MB/s | about 3,630 MB/s | 0 |
| WD SN740 | full test, done earlier | - | - | 0 |
| Seagate, one of the 2 | full read, all 2 TB | - | about 166 MB/s on average | 0 |

Those are averages over the whole drive from `badblocks`, which does one thing at a time. It's a health check, not a speed benchmark. The drives can go faster than that.

One of the Seagates was the reason for the extra test. It restarted itself 31 times in 8 days while the identical one next to it restarted 0 times. No bad sectors at all. It looks like a bad power connection, so it's on a different plug now.

## What Gets Copied Where

```mermaid
flowchart LR
  subgraph live["Where things live"]
    F["fast<br/>3x NVMe, RAIDZ1"]
    S["safe<br/>2x SAS, mirror"]
  end
  F -->|"zfs send, nightly"| B["bulk<br/>16TB"]
  S -->|"zfs send, nightly"| B
  B -.->|"second copy"| P["spare<br/>4TB"]
```

Dotted means planned, not running yet.

- **Snapshots** on `fast` and `safe`: hourly for 24 hours, daily for 30 days, monthly for 6 months.
- **Scrubs** read everything and check every fingerprint, so quiet damage gets caught early.
- The old 4TB drive still has the full backup from before the move. It doesnt get wiped until everything is back and checked.

## Honest Weak Spots

- **No ECC memory.** If the RAM flips a bit before ZFS makes the fingerprint, ZFS will happily protect the wrong thing. For photos there's a second check. Immich saved its own fingerprint of every original when it was uploaded, so all 4,841 items in the library can be checked against that after the move.
- **RAIDZ1 only covers 1 drive.** A second one dying mid-repair takes the whole pool. That's what the nightly copies are for.
- **No off-site copy.** Said it already. Still true.
