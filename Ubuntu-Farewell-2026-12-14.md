# `sudo goodbye ubuntu`

## A forensic farewell to the GNOME installation I raised

**14 December 2026 · Ubuntu / GNOME Shell 50.1 · Wayland · One ordinary laptop · One extremely extraordinary mess**

> Some people reinstall Linux because something stopped working. Today I am reinstalling Linux because I finally understand what I want from it — and because looking at what I have done to this installation has become an adventure of its own.

Today was supposed to be a migration day. Back up a few files, write Fedora KDE to a 16 GB pendrive, keep the data partition, install a new operating system, and get on with life. Instead, I ended up conducting a forensic investigation of my own computer. Every terminal command opened another little door into the past. Every directory contained something I had forgotten, something I had experimented with, or something with a name so ridiculous that I could not possibly explain it to a sensible system administrator.

This is not an autobiography of my entire year. It is the story of **what I found today**, in the hours before saying goodbye to Ubuntu and GNOME. It is a record of a machine as it existed at the end of this chapter, including the contradictions, the ridiculous names, the software, the technical experiments and the emotional attachment I did not expect to feel when I was about to replace it.

I wanted a cleaner operating system. What I found was a monument to curiosity.

---

## 01 — The task that should have taken one afternoon

The destination was Fedora KDE Plasma Desktop. The existing system was Ubuntu, with GNOME as my current desktop, running on Wayland. I had already tried KDE on Ubuntu, and had been considering what an ideal Linux workstation might look like: a coherent desktop, sensible defaults, a stable development environment, good performance, modern system components, and enough freedom to experiment.

I wanted to move away from the collection of overlapping desktop configurations I had accumulated. I wanted Btrfs for the new Linux installation, a native package manager supplemented by Flatpak, a desktop that did more of what I wanted without requiring a collection of shell extensions, and a machine that was pleasant to use every day.

But I did not want to erase everything. My laptop has a 512 GB-class Kingston NVMe SSD (476.9 GiB of reported capacity), and a separate 200 GiB NTFS data partition inherited from Windows. That partition was going to survive the move. The old Windows reserved and recovery partitions, on the other hand, had outlived their purpose in my Linux-only setup.

The original disk layout looked like this:

| Partition | Reported size | Contents / role |
|---|---:|---|
| `nvme0n1p1` | 260 MiB | FAT32 EFI System Partition, mounted at `/boot/efi` |
| `nvme0n1p2` | 16 MiB | Microsoft reserved partition |
| `nvme0n1p3` | 275.2 GiB | Ubuntu, ext4, `/` and home on the same filesystem |
| `nvme0n1p4` | 892 MiB | Old Windows recovery partition |
| `nvme0n1p5` | 200 GiB | NTFS `ddrive`, personal archive and migration backup |
| `nvme0n1p6` | 603 MiB | Windows recovery tools |

The machine is an HP Laptop 15s-fq5xxx with an Intel Core i3-1215U (two performance cores, four efficiency cores, eight threads), 8 GB DDR4-3200 RAM, and UEFI boot. Diagnostics reported one occupied memory slot and Secure Boot disabled. The installed Ubuntu system had a roughly 16 GiB swap file. At one point `free -h` showed 7.4 GiB total RAM, 4.0 GiB used, 3.5 GiB available and practically no swap usage. It was a working laptop, not a datacenter.

The data partition reported 133 GiB used and 68 GiB available. The initial home directory measured 114 GiB. That was the point where a routine migration became a detective story.

The USB was already being written by Fedora Media Writer while the investigation continued. The backup was made selectively, then I confirmed that I had saved what I considered important. The day's plan was to preserve `ddrive`, not erase the whole drive. None of today's terminal inspection commands proved that the new installation had already happened. This story ends before that destructive step.

## 02 — The first shock: where did the storage go?

The initial home-directory inventory told a story in gigabytes.

| Directory | Reported size at the first inspection |
|---|---:|
| Downloads | 34 GiB (later 27 GiB, then selected content reduced further) |
| VirtualBox VMs | 27 GiB |
| Videos | 25 GiB |
| `.local` | 13 GiB |
| `.cache` | 7.3 GiB |
| `.config` | 3.6 GiB |
| `.docker` | 1.2 GiB |
| `.codex` | 578 MiB |
| Applications | 505 MiB |
| `.var` | 438 MiB |
| Music | 359 MiB |
| `aws` | 265 MiB |
| `.vscode` | 265 MiB |
| `snap` | 239 MiB |
| `.nvm` | 232 MiB |
| Documents | 90 MiB |
| Pictures | 52 MiB |
| Learning | 20 MiB |

My `.local/share` was dominated by Trash. My `.config` included 2.7 GiB of Chrome data, 453 MiB of Brave data, 169 MiB of VS Code data, 94 MiB of Edge data, 83 MiB of Cursor data, and 58 MiB of Antigravity data. System data under `/var/lib` included approximately 9.5 GiB of Flatpak files, 8 GiB of Snap files and 1.6 GiB of containerd files. There was a great deal of reproducible software, and relatively little irreplaceable source code by comparison.

The default Docker context showed no volumes. There was also a Docker Desktop context. I explained that I had been learning, not running anything important in Docker. The two VirtualBox VMs were called `machine_3` and `kubu4`; I did not need either. I did not want to migrate Codex or Gemini configurations either. The idea was to start fresh, not carry the entire weight of the previous system into its successor.

The first selective encrypted archive appeared on D drive at around 148 MiB for the containing directory. It was rather amusing to compare that to the initial 114 GiB home directory. The things I actually wanted to take with me were far smaller than the pile of things I had installed, downloaded, cached, duplicated or experimented with.

The audit also exposed an important distinction: a file being small does not mean it is unimportant, and a file being large does not make it valuable. A private key can be worth more than a 20 GiB course directory. A little Python application can represent more effort than an entire downloaded ISO collection.

## 03 — My filesystem had several personalities 💀

The most delightful part of the day was not the storage analysis. It was reading my own filenames.

I do not have one naming convention. Apparently I have several, each living in a different part of the SSD.

### The respectable engineer

`cloud-journey`, `health_check.sh`, `system_audit.sh`, `thermal_test.sh`, `phone_audit.sh`, `terraform-test`, `servicescripts`, `pre-flight.sh`, `mini-docker.sh`, `micro-docker.sh`, `AGENTS.md`.

These are fairly sensible names. They describe a tool, a purpose, or an experiment. A person looking at these names might reasonably assume that the owner of this machine practices a consistent engineering discipline.

Then they would scroll down.

### The desi system administrator

- `windows ka kachra` — a Windows profile archive named with absolute honesty.
- `cloud_sikhne_wala` — an actual second Linux user's home directory, named for somebody learning cloud.
- `hisab kitab.ods` — a spreadsheet that needs no elaborate product branding.
- `Taswire` — a photo collection.
- `making the phone dumb` — the name of an Android package-management experiment.
- `chai_wala_erp` — a tiny directory in the D drive trash.

A corporate naming policy could never achieve this combination of clarity, humor and cultural specificity. `cloud_sikhne_wala` might be my favorite Linux username. Why create `cloud-lab-user-01` when the purpose can be communicated in three words?

### The civilization architect

`mohit_complete_system.md`, `mohit_execution_system.md`, `mohit_roadmap.md`, `journey114`, `114_roadmap`, `Hacker_Monk_Manifesto`, `DEverse.md`, `train_challange.md`, and the magnificent archive `DATA OF PHONE ON 27 AUGUST 2023 BEFORE INFINITY`.

Apparently creating a simple learning plan was insufficient. I needed a complete system, an execution system, a roadmap, a prerequisite map, a tracker, a field manual plan and a field manual draft. There are even posters for the system. Some plans appear in multiple directories and in phone backups.

The phrase *before infinity* sounds like a major historical epoch. I will not attempt to explain it here. It deserves to remain a mystery.

### The experimental chaos mode

`f`, `file`, `file1`, `file2`, `fiele1`, `fiele2`, `fiele3`, `out.txt`, `grep`, `Untitled`, `New folder`, `again`, `test`, `tree.md`, `tree.txt`, `treeofddrive.md`, `tree_d_ddrive.md`, `kachrawindowsdesktoptree.md`.

I have documentation of the filesystem inside the filesystem. There are several different tree dumps. There are duplicate tree dumps in Trash. Even the inventory of clutter became clutter.

The shell scratch files are understandable: when testing AWK, Bash, file operations or loops, a temporary filename need not become an eternal design decision. The problem is when every temporary filename becomes permanent.

### The Unicode department

And then there is this:

```text
😂😊😭😥🤔🤢🥺😠😏😒😩/
├── 🥺.🥺
├── 😂
├── 😂.😂
├── 😊.😊
├── 😏.😏
├── 😒.😒
├── 😠.😠
├── 😥
├── 😥.😥
├── 😩.😩
├── 😭.😭
├── 🤔.🤔
├── 🤢.🤢
└── m.txt.md
```

Why restrict myself to `.txt`, `.md`, `.json` and `.yaml` when the filesystem is perfectly capable of holding a file called `😂.😂`?

I am not claiming that these are functioning file formats. They are simply names in the directory listing. But as a little Unicode experiment, they are glorious. `m.txt.md` is the only file in that collection apparently still trying to behave like a normal citizen.

One more discovery: my `Desktop` contained a symbolic link called `Desktop` pointing back to the same Desktop. Desktop inside Desktop. The path that would never end if followed recklessly. I had achieved Desktop inception.

## 04 — The home directory as an engineering laboratory

What initially looked like random clutter became more intelligible once I looked at the project directories.

### Git, workshops and the portfolio

`Learning` contained `git_github_workshop`, `26T2-git-github-workshop`, portfolio and day-one assignment repositories, and another directory called `redirect`. The portfolio held HTML pages, CSS, README, temporary files and a debug log. The other exercise directory held `deployment_plan.txt`, `meeting_notes.txt`, `notes.txt`, `progress.txt`, `schedule.txt`, `status_report.txt`, `tasks.txt` and `team_updates.txt`.

The `.git` directories were visible in the project scan. That proves local repositories existed; it does not prove everything had been committed or pushed. This is a recurring distinction throughout today's investigation: the names suggest what I was exploring, but no directory listing can certify the quality or authorship of the actual code.

### The application development multiverse

There were Jinja2 experiments under `Learning/JInja2` and `Learning/jinja2_for_proj__trek`. There was a trekking-management application, with `app.py`, `database.py`, `templates`, `static`, a report, a README and `trekking.db`.

Where did I put it? **Videos.**

There was another version under `Documents/114_roadmap/Project-1/app`. There was an application project under `mad 1 proj` on D drive, with an `hms.db` database. There were other copies in Trash. And a JavaScript portfolio repository under `DUAL BRAIN LABS/Portfolio/dualmindlabs`.

I had source code in Learning, Documents, Videos, Downloads, D drive and the recycle bin. An extraordinarily distributed architecture, except that the nodes were folders on the same laptop.

### `scEXP`: where the shell got tested

This was one of the more authentic scratch directories. It held Bash exercises under `bashScript` and `oppe`, editor experiments, files for AWK and text-processing, CSV inputs, generated directories and many temporary outputs. `oddeven.sh`, `case.sh`, `loop.sh`, `func.sh`, `combine.sh`, `week5.sh`, `wish.sh` and `main.sh` were among the visible script names.

The numbered directories and deliberately uninteresting input files make sense for testing the shell. This was a laboratory, not a finished software package. The new system can retain that freedom while putting it under an explicit `Labs` directory instead of scattering it throughout home.

### `114_roadmap`: infrastructure experiments

```text
114_roadmap/
├── cloud-journey/
│   └── bash_scripts/health_check.sh
├── devops/
├── files/
├── linux book  original/
├── linux book  original (Copy)/
├── Project-1/
│   └── app/
│       ├── Dockerfile
│       ├── requirements.txt
│       └── trekking.db
├── Roadmaps/
├── servicescripts/
└── train-with-shubham/
    └── node-todo-cicd/
        ├── Dockerfile
        ├── docker-compose.yaml
        ├── package.json
        └── terraform/
            ├── main.tf
            └── terraform.tf
```

There were repositories nested inside repositories. There were roadmaps inside roadmaps. There was a copy of the original Linux book alongside the original Linux book. But there was also a clear thread: applications, containers, provisioning, service scripts and health checks.

The D drive contained `Cloud_DevOps_Road/terraform-test`, about 855 MiB in total, with Terraform configuration and state files. The size might reflect downloaded providers, but today's output did not establish that. Terraform state is not harmless clutter just because the experiment is old, and cloud resources do not disappear when the local OS is formatted.

### Mini Docker and the Alpine root filesystem

Of all the technical material, this was one of the most interesting finds.

```text
Learning/Mini_docker/minidocker/
├── mini-docker.sh
├── micro-docker.sh
├── pre-flight.sh
├── demo/
│   ├── cp1/run.sh
│   ├── cp2/run.sh
│   ├── cp3/run.sh
│   ├── cp4/run.sh
│   └── cp5/run.sh
└── slides/Makefile
```

There was also `paradox-workshop/rootfs`, an Alpine-style root filesystem with its own `bin`, `dev`, `etc`, `proc`, `sys`, `usr` and `var`, plus `alpine-minirootfs.tar.gz` and a preflight report. Downloads contained the mini Docker workshop study guide, Linux tool-building proposals and a speaker script for DEVERSE.

This suggests a much more interesting area of learning than simply installing Docker Desktop: exploring what sits underneath container tooling. The exact mechanisms implemented by the scripts were not inspected today, so I will not claim they implement particular namespace or cgroup features. Still, the presence of those files captures the direction of my curiosity.

### The Android laboratory

My laptop did not remain the only device being experimented upon. `phone_inventory` contained `making the phone dumb`, with package inventories before and after changes, removal records, storage reports, and an `useyesno.csv`. There were `phone_check`, `phone_audit.sh`, `adb_history.txt`, and ADB configuration artifacts.

In the trash I later discovered `phone_forensics`, `phone_debug`, `phone_after_reboot`, another `phone_inventory`, CPU-sorted reports, filtered process snapshots, memory reports and compressed copies of diagnostic output.

Apparently I approached my phone as another system to inspect: inventory it, change something, compare it, record what happened. Whether every change was wise is a separate question. The naming alone is worth a tribute.

### The laptop laboratory

`thermal_test.sh`, `thermal_20260812_180852.csv`, `system_audit.sh`, `system_audit_2026-07-28_12-46-30.txt`, `phone_audit.txt`, `package_review.csv`, `package_review_detailed.csv`, `high_cpu.txt`, `batery.txt` — the filenames tell their own story.

The trash later revealed `thermal_test_v2.sh`, `sys_test.sh`, a timestamped glmark2 benchmark log and another thermal CSV. There were `stress`, `stress-ng`, `lm-sensors`, `sysstat`, `glmark2-x11`, `evtest`, `libinput-tools`, `ddcutil`, `ddcui` and `i2c-tools` installed. My modest i3 had apparently become the subject of considerable scientific curiosity.

It would be genuinely interesting to compare the old and new installations under a controlled workload. But today was an inventory, not a controlled benchmark. I did not collect enough evidence to declare one desktop universally faster than another.

## 05 — The D drive: a digital civilization in 133 GiB

The mounted NTFS archive was the partition I was keeping. Its size breakdown was more interesting than the operating system itself.

| Top-level collection | Reported size |
|---|---:|
| `rec data` | 44 GiB |
| `backup z9 25 nov 2026` | 25 GiB |
| `downloaded MUSIC & VEDIO DATA` | 13 GiB |
| `iso files` | 12 GiB |
| `Hems` | 9.6 GiB |
| `Tech courses` | 7.2 GiB |
| `windows ka kachra` | 4.9 GiB |
| `YT DLP downloads` | 4.3 GiB |
| `.Trash-1000` | 3.7 GiB |
| `IIT M BS` | 3.1 GiB |
| `video content study` | 2.5 GiB |
| `JEE` | 1.4 GiB |
| `Cloud_DevOps_Road` | 855 MiB |
| `book` | 778 MiB |
| `Transformationheight` | 644 MiB |
| `Research` | 82 MiB |
| `doc` | 62 MiB |
| `tools for windows` | 52 MiB |
| `coding files` | 27 MiB |
| `Wallpaper` | 20 MiB |
| `backup of ubuntu` | 16 MiB |

All sizes are rounded and the subdirectory totals are not additive with their parents. About 69 GiB came from the two largest personal archive collections alone. The archive has old camera pictures, family and personal recordings, screenshots, farewell collections, academic files, phone backups and other material. Those are the things no package manager can reinstall.

There is a rather beautiful contrast here. On the Ubuntu system, I was willing to throw away operating system components, test environments and caches. On the other partition, I kept much of my digital history. It looked like chaos, but there was a distinction between the system I could recreate and the material I wanted to keep.

### The Windows fossil record

`windows ka kachra` contains an old Windows profile-like collection: Contacts, Documents, Downloads, Favorites, OneDrive, Pictures, Python environments, `_viminfo`, `wsl`, Mechvibes customization and assorted application remnants. There were two old Git repositories in the OneDrive tree, `CommunityPulses130` and `Odoo-community-pulse-`.

The archive title is funny, but some of the material inside it might still be useful. Windows being obsolete for my current setup does not make every document created there obsolete.

The D drive also has `tools for windows`, Android platform tools, Rufus and old ISO images. It is a small museum of earlier computing environments.

### The academic library

`IIT M BS` was surprisingly structured: DBMS, docs, foundation terms, MAD 1, MLF, PDSA, System Commands, mathematics previous-year questions and other course material. `JEE` holds an earlier layer of educational history. `coding files` contains CS50, HTML, basic Python, sorting and binary-search exercises, a `Jarvis` experiment and the numbered directories of a Python course.

Then I looked at Downloads: `DBMS.pdf`, `dbms.pdf`, `DBMS (1).pdf` all the way through `DBMS (8).pdf`, plus `dbms_merged.pdf`. The careful academic taxonomy had broken down completely. And even after merging the PDFs, the source copies were still around. In Trash there were multiple attempts to split the merged file into different page ranges.

I also had a small resume multiverse: a master PDF, versions for Google, backend and cloud infrastructure, Cloud DevOps variants, August versions, an editable DOCX, and numbered copies — including `Resume-13.pdf`. That is continuous integration and continuous resume deployment, apparently.

### Music, games and everything else

The D drive includes a substantial music and video collection, bhajans, recordings, chord material, music-production and guitar courses, as well as technical courses. My home Music directory included practice recordings and chord sheets. `Hems` contained Grand Theft Auto Vice City, an Essential Pack, graphics mods and other mod archives.

I also collected books about computing, mathematics, productivity and other subjects, and offline videos using yt-dlp. The library was much broader than merely Linux. Today I was only changing the operating system beneath all of that.

## 06 — The final excavation: the Trash grew to 33 GiB 🗑️

At first it was 13 GiB. By the last inspection it was **33 GiB**, containing **34,556 files**, with reported deletion timestamps from 20 February 2026 to 14 December 2026. The separate D drive Trash was another 3.7 GiB. The earlier and later values are different snapshots taken during cleanup, not contradictory measurements of the same instant.

| Item in Ubuntu Trash | Size |
|---|---:|
| `DevOps Engineer in 3 Months (DATE)` | 20 GiB |
| `ocr` | 5.7 GiB |
| `foundation` | 2.6 GiB |
| Bhooth Bangla movie file | 2.5 GiB |
| `PDSA` | 1.5 GiB |
| `cafe code` | 479 MiB |
| `gen ai practice` | 34 MiB |
| `report.txt` | 24 MiB |
| Ventoy archive | 19 MiB |
| `phone_forensics` | 15 MiB |
| `Obsidian Vault` | 5 MiB |

The most astonishing part was the 20 GiB DevOps collection. The numbered files extended up to 130 and covered Linux, networking, AWS, Azure, Git, Ansible, Terraform, Docker, Kubernetes, CI/CD, Jenkins, GitHub Actions, Python, AI-assisted DevOps, observability, Prometheus, Grafana, logging and distributed tracing. At the very bottom was `organize_devops.sh`.

I automated the organization of the learning material about automation, then put the collection in the Trash. That sentence alone justifies this entire repository.

The `ocr` directory held four split DBMS PDFs and a 2160p South Indian movie, Karuppu. Was I trying to extract relational algebra from the subtitles? No terminal output could answer that. The filesystem has chosen to preserve the mystery.

`Obsidian Vault` contained `Untitled`, `Untitled 1`, `Untitled.canvas`, `Untitled 1.canvas` through `Untitled 5.canvas`, `Untitled.base`, `create a link.md`, and `Welcome.md`. An entire attempt at a personal knowledge system, reduced to a handful of unnamed canvases in the recycle bin. There may be other vaults; this was the one I found today.

The trekking project turned up again and again: multiple numbered submission folders, multiple ZIP files, `trekking-management-app.2`, three `JhutJGvSDb` directories, `project`, `Project-1`, and `proj backup`. The last one held `templates (Copy)` and `templates (Copy 2 stable and spacing done)`.

That last name captures the exact emotional moment of a programmer who has finally fixed the spacing and is no longer willing to risk losing it. Forget semantic versioning. We have **stable and spacing done**.

There was `cafe code` and `code cafe`, `git workshopt`, `gen ai practice`, a discarded `.git` directory, `antigravity_builds`, `files (2)` with a set of seven motivational posters and a PDF, `laptop experiments`, `phone_after_reboot`, `phone_debug`, `phone_forensics`, and `phone_inventory`. Even the discarded experiments were more interesting than I expected.

On D drive, the trash contained `Lec`, a copy of Barfi, a Camera directory, `again`, machine-learning lectures on Octave, linear regression, logistic regression and regularization, an old `yt-dlp.exe`, tree dumps, `chai_wala_erp`, and a `New folder`.

There is one serious lesson in the midst of this joke: the Trash contained `.env` and `.env.local` filenames. Old credentials do not become invalid merely because their files are deleted. A public technical journal should never expose their contents. The names and sizes can tell the story without publishing secrets.

The trash did not need to be emptied for a clean system installation. I had already decided what to retain. The point of today's last excavation was to see what I had once considered disposable — and to laugh at the fact that even my garbage had a curriculum.

## 07 — GNOME: the child I raised 🥺

The extension inventory was the moment the whole story finally made sense. My current session reported `ubuntu:GNOME`, `wayland` and GNOME Shell 50.1. It also reported 38 extensions: 31 in the user extension directory and seven in the system directory. Of these, 26 were enabled, but only 24 were active. One was out of date, another in an error state, and 12 were disabled.

This was not a stock desktop. It was a project.

| Extension | Final state | What I was trying to achieve |
|---|---|---|
| Emoji Copy | Active | Search and copy emoji; an appropriate companion to my emoji filesystem |
| Blur my Shell | Disabled | Blur, transparency and visual effects |
| Clipboard Indicator | Active | Clipboard history and convenient copying |
| Status Area Horizontal Spacing | Active | Compact status icons |
| Bluetooth Battery Meter | Disabled | Battery indicators for supported peripherals |
| Hide Activities Button | Active | Remove the button from the top bar |
| Dash2Dock Animated | Active | An animated application dock |
| Force Quit | Active | A convenient way to terminate a frozen window |
| Space Bar | Active | i3-like workspace bar, workspace labels and navigation |
| Add to Desktop | Active | Put launchers on the desktop |
| Coverflow Alt-Tab | Active | Coverflow-style task switching |
| Compiz alike magic lamp effect | Active | Dramatic window minimization |
| Tweaks & Extensions in System Menu | Disabled | Quick access to customization |
| Just Perfection | Disabled | Fine control over Shell appearance and behavior |
| Simple net speed | Out of date | Network speed in the panel |
| Apps Menu | Active | Categorized application launcher |
| User Themes | Disabled | Load custom shell themes |
| Battery Health Charging | Disabled | Charging limits on supported hardware |
| Do Not Disturb While Screen Sharing Or Recording | Active | Suppress notifications during demonstrations |
| Top Bar Organizer | Active | Rearrange panel items |
| Transparent Top Bar | Active | Adjustable panel transparency |
| GSConnect | Active | Phone integration |
| Vitals | Active | Sensor data, temperatures, resource and network information |
| Brightness control using ddcutil | Active | Control compatible external monitors |
| AppIndicator and KStatusNotifierItem Support | Error | System tray integration |
| Dash to Panel | Disabled | Traditional taskbar layout |
| Dash in Panel | Disabled | Put applications in the top panel |
| Tiling Assistant | Disabled | Additional snapping functionality |
| Tiling Shell | Disabled | Advanced tiling and layouts |
| Burn My Windows | Disabled | Elaborate window closing animations |
| Impatience | Active | Faster animations |
| Desktop Icons NG (DING) | Active | Desktop file icons |
| SNAPD Permission Prompting | Active | Ubuntu Snap permission prompts |
| Snapd Search Provider | Active | Search for available Snaps |
| Ubuntu Tiling Assistant | Active | Ubuntu's snapping implementation |
| Ubuntu AppIndicators | Active | Ubuntu's tray implementation |
| Ubuntu Dock | Disabled | The default Ubuntu dock |
| Web Search Provider | Active | Web search from the shell |

Two AppIndicator implementations were enabled, but one reported `ERROR`. Simple Net Speed reported `OUT OF DATE`. There were three tiling extensions installed, although only the Ubuntu version was enabled. Multiple dock and panel approaches remained installed, with Dash2Dock Animated active and Ubuntu Dock disabled. The inventory does not prove that those duplicates caused crashes, but it clearly shows the accumulated alternatives.

The most revealing extensions were Space Bar, Vitals, the DDC brightness control, GSConnect, Gromit-related workflow choices and Do Not Disturb during screen sharing. I wanted a workspace-oriented desktop, live hardware information, control of my peripherals, a connection to my phone, and a way to present without distracting notifications.

And then there were Coverflow Alt-Tab, Magic Lamp and Impatience. I wanted elaborate animations and I wanted them over quickly. Maximum aesthetics, minimum patience. It is a remarkably human set of requirements.

The irony was obvious: a large portion of these customizations were intended to give me the sort of desktop flexibility I was seeking from KDE. Panels, tray icons, desktop launchers, clipboard history, virtual desktops, system monitor widgets, phone integration, global themes and configurable window effects — many of these are ordinary Plasma concepts. Not every third-party GNOME behavior has an exact KDE equivalent, but I no longer needed to recreate all 38 extensions just to get a comfortable starting point.

GNOME did not owe me any of this. I asked it to be a little bit of GNOME, a little bit of Windows, a little bit of i3, a little bit of Compiz, a little bit of macOS and a little bit of KDE. Somehow I still called it my little GNOME.

## 08 — Reconstructing the last desktop

The settings dump revealed an odd but personally recognizable visual identity.

| Setting | Observed value |
|---|---|
| Desktop | `ubuntu:GNOME` |
| Session | Wayland |
| Accent | Blue |
| Color scheme preference | `prefer-light` |
| GTK theme | `Yaru-wartybrown-dark` |
| Icon theme | `Yaru-dark` |
| Cursor | `breeze_cursors`, size 24 |
| Interface/document font | Noto Sans, 12 |
| Monospace font | Hack, 12 |
| Titlebar font | Ubuntu Sans Bold 11 |
| Clock | 24-hour, date shown, seconds hidden |
| Battery percentage | Shown |
| Hot corners | Disabled |
| Animations | Enabled |
| Window controls | `icon:minimize,maximize,close` |
| Focus | Click, with smart new-window focus |
| Workspaces | Dynamic; stored count 4 |
| Scaling feature | `scale-monitor-framebuffer` |
| Dock schema position | Bottom |
| Dock schema max icon size | 52 px |
| Dock schema height fraction | 0.53 |
| Dock schema behavior | Auto-hide, intelligent hide, click to minimize |
| Dock schema shortcut | Super+Q |

The saved dock settings belong to the Dash-to-Dock schema; the actual active dock was Dash2Dock Animated, so I cannot pretend all of these values exactly described what was on screen at the final moment. This is a configuration record, not a screenshot.

The mix of a Breeze cursor, Yaru dark theme, blue accent, Noto Sans, Hack and Ubuntu Sans titlebars is itself a miniature hybrid distribution. There were no custom theme directories reported by the scan, and the local icon directory contained `hicolor`. Meanwhile `.config` held KDE, Plasma, KWin, Hyprland, GNOME, GTK, Qt and XFCE artifacts. I had a visual history as well as a software history.

My pinned applications were Brave, VS Code, Nautilus, GNOME Terminal, Chrome, Settings, Gedit, Extension Manager and VirtualBox. Extension Manager was important enough to get permanent dock space. Most people pin their work applications. I pinned the application that lets me change the way the work applications appear.

The custom keyboard shortcuts were particularly specific:

| Shortcut | Gromit-MPX action |
|---|---|
| F9 | `gromit-mpx --toggle` |
| Shift+F9 | `gromit-mpx --clear` |
| Ctrl+F9 | `gromit-mpx --visibility` |
| Alt+F9 | `gromit-mpx --quit` |
| F8 | `gromit-mpx --undo` |
| Shift+F8 | `gromit-mpx --redo` |

A screen-annotation tool was not simply installed; it had six custom keyboard shortcuts. That is the kind of workflow detail worth documenting before leaving a desktop behind.

## 09 — All the desktops, all at once

For a long time I described this as an Ubuntu GNOME installation with KDE experimentation. Today's package list exposed the rest: GNOME, KDE Plasma, XFCE, and Hyprland. Also Hyprlock, Hyprpaper, Waybar, Mako, Wofi, Qt and GTK configurations, multiple notification and portal components, GDM and SDDM traces. Hyprland is a compositor rather than a conventional full desktop environment, but all four represent different approaches to the Linux desktop.

The number of installed desktop stacks is not proof of a broken system. But it does explain why I wanted the next installation to begin with one coherent desktop, rather than inherit several generations of experiments.

The installed software list exposed a similar phenomenon everywhere:

| Function | Competing choices accumulated |
|---|---|
| Browser | Chrome, Brave, Firefox, plus Edge configuration remnants |
| Terminal | GNOME terminal environment, Konsole, Ghostty, kitty |
| File manager | Nautilus, Dolphin, other generic file-manager launcher entries |
| Editor | gedit, Kate, KWrite, Text Editor, Vim, VS Code, Cursor, Antigravity |
| Screenshot | Shutter, Flameshot, Spectacle |
| Video | VLC, SMPlayer, Dragon Player |
| Virtualization | GNOME Boxes, VirtualBox, libvirt/QEMU |
| App management | App Center, Discover, Software, Software Updater |
| PDF | Document Viewer, Okular |
| Images | Image Viewer, Gwenview, ImageMagick |
| Monitoring | Vitals, Htop, Resources, System Monitor, Sysprof |
| System configuration | GNOME Settings, KDE System Settings, XFCE Settings Manager |

The 132 graphical application names included actual applications, launchers, settings panels, aliases and desktop utilities. It would be incorrect to call them 132 independent applications. Nonetheless, that is an astonishing launcher list for an 8 GB machine.

## 10 — The software museum, in detail

The package manager reported 3,586 installed DEB packages. That figure includes dependencies, libraries and system components, not just applications that I chose. The manually marked package list included desktop metapackages, base tools and a wide range of experiments.

There were eight Flatpak applications:

| App | Version reported | Size reported |
|---|---|---:|
| Vintage Story | 1.22.7 | 136.7 MB |
| Tux Fishing | 1.4 | 63.9 MB |
| Obsidian | 1.15.0 | 671.9 MB |
| Red Eclipse | 2.0.0 | 1.1 GB |
| SuperTuxKart | 1.5 | 829.8 MB |
| Fedora Media Writer | 5.3.2 | 4.0 MB |
| Parabolic | 2026.5.0 | 806.6 MB |
| Speed Dreams | 2.4.2 | 210.8 MB |

Every one was reported as originating from Flathub. The app sizes do not include all shared runtime costs or explain the entire Flatpak directory. The Fedora Media Writer was the only application in that list actively helping retire the rest of the installation.

Snap had 21 listed entries including base and runtime packages: `bare`, `cheese`, `core20`, `core22`, `core24`, `core26`, `desktop-security-center`, `firefox`, `firmware-updater`, `gnome-42-2204`, `gnome-46-2404`, `gtk-common-themes`, `icon-theme-breeze`, `mesa-2404`, `mesa-2604`, `prompting-client`, `smplayer`, `snap-store`, `snapd`, `snapd-desktop-integration`, and `xonotic`. Some of these are dependencies, not apps. Four generations of core bases and two generations of GNOME runtimes told a story of an ecosystem that had grown organically.

My global NPM list was comparatively modest: Node v24.14.0 under NVM, Corepack 0.34.6 and npm 11.9.0. System Python's `pip list` included Flask, Jinja2, SQL-related tooling, requests, cryptography, PyAudio, PyQt6, PyGObject, psutil, rich, Pillow, yt-dlp and many distro-owned dependencies. I should not treat that entire system package list as a project requirements file. Project dependencies deserve their own isolated environments.

There was an `Applications/Antigravity-x64` portable directory and an Antigravity package entry; `/opt` held Notebook, Brave, containerd, Docker Desktop and Google directories. Local binaries and symlinks included AWS CLI, `aws_completer`, Docker, Ollama, pnpm, pnpx and shorter aliases. A user-local Codex symlink pointed into the standalone package. The different installation methods were another layer of accumulated history.

### The tools that made the laptop more than a laptop

`adb`, `evtest`, `libinput-tools`, `input-remapper`, `piper`, `ddcutil`, `ddcui`, `i2c-tools`, `efibootmgr`, `f3`, `glmark2-x11`, `mesa-utils`, `lm-sensors`, `stress`, `stress-ng`, `sysstat`, `htop`, `wl-clipboard`, `xclip`, `wtype`, `ydotool`, `ffmpeg`, `imagemagick`, `yt-dlp`, `cifs-utils`, `nfs-common`, `mtp-tools`, `exfatprogs`, `curl`, `wget`, `sqlite3`, `terraform`.

That selection is revealing because it stretches from file systems and storage to display hardware, USB flash testing, input events, system load, network shares, media manipulation, Android administration and cloud infrastructure. The presence of a tool cannot prove how deeply I used it, but it shows the range of questions I was willing to ask the machine.

And, of course, `figlet` and `fortune-mod`, because enterprise infrastructure is obviously incomplete without ASCII banners and random fortunes.

### The games nobody expected

Vintage Story, Tux Fishing, Red Eclipse, SuperTuxKart, Speed Dreams, Xonotic and Lugaru HD. Along with the Vice City archive on D drive, these show a laptop that was also a place to relax and try native Linux gaming. I had a penguin racing game, a penguin fishing game and more than one arena shooter. The operating system was supposed to be a platform for life, not merely a tool for writing code.

## 11 — A host for everything (on 8 GB RAM)

The system service inventory contained 76 enabled unit files and the user service inventory 26. Enabled is not the same as running; conditional units and session-dependent services may not have been active at all. Still, the list was impressive.

The machine was configured for Docker and containerd; libvirt, QEMU and VirtualBox; Ollama; cloud-init; Snap; input remapping; ratbagd; audio; printing; power management; NetworkManager; OpenVPN; iSCSI; RPC; and the standard Ubuntu operating system services. The user side listed Waybar, Hyprpaper, Mako, Baloo, Plasma startup services, GNOME keyring, GNOME IBus integration, PipeWire, WirePlumber, Snap integration, ydotool and others.

The laptop was configured as a workstation, container host, virtualization lab, local AI host, system-administration laboratory and several desktop environments at once. I had not consciously thought of it in those terms until seeing the enabled units together.

Power management also showed TLP and thermald. The new system will use its own coherent defaults rather than blindly transplanting old configuration or enabling multiple potentially overlapping tuning systems.

## 12 — The plot twist: who was really eating the memory?

The last graphical application inventory also included the 35 highest-RSS user processes. Chrome dominated the output. The largest Chrome process had 684,876 KiB of RSS, about 669 MiB. Two more were around 356 and 351 MiB. Dozens of other Chrome processes were also listed, many around 100–200 MiB each.

GNOME Shell showed 311,312 KiB, about 304 MiB. Nautilus showed 283,324 KiB, about 277 MiB. Dolphin was also running, at 183,992 KiB, about 180 MiB. GNOME Software was at 180,768 KiB, about 177 MiB. Even while I was saying goodbye to GNOME, I had both file managers open.

It would be a mistake to add all the RSS numbers and call the result the browser's exact memory footprint: shared pages can be counted in more than one process. It would also be a mistake to conclude that GNOME itself was solely responsible for memory pressure from this snapshot. The browser and the rest of the workload matter. This was not a controlled idle test and says nothing definitive about GNOME versus KDE performance.

Poor GNOME. I had been judging it for the expenses of the entire household. 🥺

There was another surprise: the failed system services check earlier had returned zero. The actual crash reports included Input Remapper, Light Locker, Shutter and a Waybar media-player script. They were evidence of individual utility crashes, not proof that the core operating system had failed. I had certainly encountered problems, but the machine was still running and serving as my daily environment at the end of all of it.

## 13 — What the backup audit uncovered (and what it did not)

Today's inspection was not merely entertainment. It also helped identify things that the initial selective backup command might not have included: a second Linux home directory, the trekking application under Videos, academic files under Downloads, local notes, private credential files outside the usual directories, a custom model file, some musical practice recordings, old diagnostic results and scheduled tasks.

There was even a file named `pas.txt` beside the encrypted backup. If that file contained the password, it would undermine the practical benefit of keeping an encrypted archive on the same partition. Its contents were not inspected. Likewise, credential-looking filenames were not proof of what they contained, and the contents of keys, tokens, passwords and recovery codes were never part of the supplied logs.

The backup status in this story is based on my own confirmation that I had saved the important material. The audit did not independently establish that every file was recoverable, that the second user had no valuable data, that every Git repository had been pushed, or that another physical copy of my data existed. The D drive remains on the same physical SSD; preserving that partition is the essential installer precaution. It is not a substitute for an independent backup.

I was done making backup decisions by this point. The story is a tribute, not a demand to spend the entire day repeating backup commands. The audit was useful because it showed me what I had accumulated and what could be left behind.

## 14 — A few awards for this particular filesystem 🏆

| Award | Winner |
|---|---|
| Most honest archive name | `windows ka kachra` |
| Best Linux username | `cloud_sikhne_wala` |
| Best system administration project | `making the phone dumb` |
| Best new file extension | `😂.😂` |
| Most dramatic historical classification | `DATA OF PHONE ON 27 AUGUST 2023 BEFORE INFINITY` |
| Most ambitious personal document | `mohit_complete_system.md` |
| Most recursive desktop | `Desktop/Desktop` pointing back to Desktop |
| Most unexpected development workspace | The trekking application inside Videos |
| Best version control substitute | `templates (Copy 2 stable and spacing done)` |
| Most unexpected OCR input | A 4K movie beside four DBMS PDFs |
| Most meta automation | `organize_devops.sh` in a discarded 20 GiB course collection |
| Most ambitious knowledge vault | Six untitled Obsidian canvases |
| Most determined career artifact | `Resume-13.pdf` |
| Best motivational infrastructure | Seven posters in the Trash |
| Most persistent companion | Extension Manager, pinned to the dock |
| Greatest survivor | Ubuntu itself |

This isn't a technical ranking. It is a little affectionate roast of the things I found today. Some folders were perfectly sensible scratch spaces; some names are funny precisely because they describe their contents so well. I do not need to remove the personality from the next filesystem to improve its organization.

## 15 — What I want to take forward

The old machine revealed a pattern: I appreciate systems, documentation and deliberate design, but I also like to experiment freely. Both can coexist. The mistake would be making every experiment a permanent part of the workstation or treating every educational download as proof of learning.

I want the Fedora host to be the stable foundation. Active work can live under `Projects`, scratch experiments under `Labs`, current education under `Learning`, reusable tools under `Scripts`, and Downloads can be a temporary inbox. Larger archives can stay on the data partition while I decide how to reorganize them safely later. The active Linux workspace can take advantage of native filesystem permissions and symlinks on Btrfs. I do not need to tidy 133 GiB of personal archives in the middle of an OS migration.

The proposed Fedora setup is deliberately modest at the start: KDE Plasma, its native panel and task manager, Dolphin, Konsole, Kate, Okular, Spectacle, KDE Connect, System Monitor, DNF5 and Flatpak; one or two browsers; the tools I genuinely use. VS Code, Python, Git, Node, SQLite, Gromit-MPX, OBS Studio, EasyEffects, VLC, Parabolic, yt-dlp and ADB can return when useful. Docker or Podman, libvirt/QEMU, Terraform, AWS CLI and AI tools can be installed when a real task needs them. No obligation to immediately reconstruct the entire software museum.

I can still try another compositor, another editor, another container stack, or another filesystem experiment. The idea is to give those experiments a designated home instead of letting them become the host's identity.

The technical lessons from today are small but durable: distinguish installed from running; enabled from active; a local repository from a safely pushed one; a file name from its contents; an apparent benchmark from a controlled comparison; a data partition from an independent backup; and a customization preference from a fundamental operating system defect.

My greatest lesson, though, is not about Linux. It is that a tool can be both a foundation for work and an object of fascination. The challenge is deciding when to stop configuring it and start using it.

## 16 — Goodbye, little GNOME

I thought I would feel nothing about reinstalling. After all, it is a collection of packages, files and configurations. I can install Ubuntu again whenever I want. I can install GNOME again. Nothing prevents me from seeing the same desktop in the future.

But I will never quite see **this** desktop again: the one with the mixed fonts, the blue accent, the animated dock, the workspace bar, the magic lamp, the increasingly crowded status area, the extension that did not work, the other extension that was out of date, the duplicate file managers and the absurd application collection.

I will not see this particular 33 GiB Trash again. I will not see the exact combination of desktop experiments, installed services, little scripts and files I once made for reasons that now seem hilarious. The system is a record of choices that I no longer need to make in the same way.

Today, through terminal output, I looked at it all one last time. The laptop was still functioning. The browser was still open. GNOME was still drawing windows. The new installation media was being prepared. And I felt a little sad.

It is tempting to say I outgrew Ubuntu. That is not quite what I mean. Ubuntu and GNOME did not become obsolete just because my preferences changed. What I outgrew was the particular installation I had made, with its ever-growing layers of experiments. It taught me how to choose a different starting point. That deserves gratitude rather than contempt.

Dear Ubuntu,

Thank you for being a place where I could try things without needing permission. Thank you for tolerating the desktop experiments, the custom shortcuts, the clutter, the package collection, the shell scripts, the cloud laboratories, the benchmarking and the dubious filenames.

Dear GNOME,

I am sorry for expecting you to behave like every desktop environment at once. I gave you 38 extensions, hid your Activities button, changed your cursor to Breeze, installed alternative docks, introduced several tiling implementations, added elaborate animations and then installed an extension to speed those animations up. I even pinned Extension Manager so I could modify you more conveniently.

You were my little GNOME. I raised you into this incredibly specific creature. And now it is time to let you go. 🥺

This is not a condemnation of Ubuntu. It is the closing of a chapter. I am keeping the curiosity, the lessons, the mistakes, the memories and the ability to laugh at my own work. The operating system can be replaced; what I learned from it does not need to be.

And Fedora KDE — innocent, freshly installed KDE, with its beautiful clean panels and an empty home directory — you have absolutely no idea what is about to happen to you. 💀

```bash
# The final lines I want to remember.
printf '%s\n' \
  'Thank you, Ubuntu.' \
  'Thank you, GNOME.' \
  'Same curiosity. Better infrastructure. Less kachra.' \
  'End of chapter one. 🐧'
# After confirming the backups, USB and readiness, shut down normally.
# systemctl poweroff
```

**Goodbye, my first proper Linux home. 🧡**

**Hello, Fedora. 💙**

---

### About this account of the day

Written on 14 December 2026 from the diagnostic outputs and conversation during the migration preparation. Counts, versions, sizes, paths and states are observations from that day, not independently benchmarked or validated claims. Reactions and jokes are literary reconstructions of the discussion. Where a file's contents were not supplied, its purpose is an inference from its name and context. No migration completion, actual deletion, authorship of cloned code, or successful future Fedora configuration is asserted. Sizes are rounded as in the terminal logs. Some commands were depth-limited or truncated by `head`; this was not an exhaustive disk image or recovery scan.


## Supplement — the complete graphical launcher inventory

<details>
<summary>All 132 reported application names</summary>

```text
Accessibility
Add Bluetooth Device
Additional Drivers
Advanced Network Configuration
Akregator
Antigravity
App Center
Appearance
Ark
Bluetooth File Transfer
Boxes
Brave Web Browser
Calculator
Characters
Cheese
Claude
Clocks
Color Profiles
Cursor
ddcui
Default Applications
Desktop
Discover
Disk Usage Analyzer
Disks
Display
Docker Desktop
Document Viewer
Dolphin
Dragon Player
Easy Effects
Emoji Selector
Extension Manager
Fedora Media Writer
File Manager
Files
Firefox
Firmware Updater
Flameshot
Fonts
Fortune
gedit
Ghostty
Google Chrome
Gromit-MPX
Gwenview
Help
Help Center
Htop
IBus Preferences
IDLE
IDLE (using Python-3.14)
Image Viewer
ImageMagick (color depth=q16)
Info Center
Input Method
Input Remapper
JuK
KAddressBook
Kate
KCalc
KDE Partition Manager
KDE System Settings
Keyboard
KFind
kitty
Konsole
KWalletManager
KWrite
Language Support
LibreOffice
LibreOffice Base
LibreOffice Calc
LibreOffice Draw
LibreOffice Impress
LibreOffice Math
LibreOffice Writer
Light Locker Settings
Log Out
Logs
Lugaru HD
Mail Reader
Menu Editor
Mouse and Touchpad
Notebook
Notifications
OBS Studio
Obsidian
Okular
Oracle VirtualBox
Parabolic
Passwords and Keys
Piper
Printers
Qrca
Red Eclipse
Resources
Security Center
Session and Startup
Settings
Settings Editor
Settings Manager
Shutter
SMPlayer
Software
Software Sources
Software Updater
Spectacle
Speed Dreams
SuperTuxKart
Sweeper
Sysprof
System Monitor
System Settings
Terminal
Terminal Emulator
TeXInfo
Text Editor
Timeshift
Tux Fishing
Tweaks
Vim
Vintage Story
Visual Studio Code
VLC media player
Volume Control
Web Browser
WhatsApp Web
Window Manager
Window Manager Tweaks
Workspaces
Xonotic
```

</details>
