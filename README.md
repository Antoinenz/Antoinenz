<div align="center">

# yo, it's antoine

**full-stack dev and photographer in auckland, new zealand. kiwi and french.**

i like building small, fast, self-hostable things, mostly in rust and typescript.

[rossi.nz](https://rossi.nz) · [antoinerossi.nz](https://antoinerossi.nz) · [instagram](https://instagram.com/antoinenzfr) · [linkedin](https://linkedin.com/in/antoinenzfr)

</div>

## about me

my grandfather registered `rossi.nz` when i was a kid and got me into coding. i learned python at about 10, then html and css, and later rust, go and whatever else a project needed. i spent 2023 to 2025 in france, came back fluent, and kept coding and shooting the whole time.

none of this is my job yet. it's all hobby, practice, or a tool i wanted and couldn't find. i'm studying electrical engineering, and when that's done i'll probably get a job or start something of my own.

most of what i build ends up the same way: one binary, one folder to back up, runs on your own machine, no telemetry, no electron. if you don't like it, you delete it and nothing is left behind.

when i'm not coding i'm behind a camera, running events, or on a mixing desk, usually for fun or to help out.

## stuff i've built

| project | what it is | built with |
|---|---|---|
| [**OpenAir**](https://github.com/Antoinenz/OpenAir) | open-source, cross-platform airplay 2 transmitter. streams your pc's audio to homepods, apple tvs and shairport sync, multi-room and lossless (alac). discovery, homekit pairing, encrypted rtsp and ptp timing are all written from scratch. | rust |
| [**Vitrine**](https://github.com/Antoinenz/Vitrine) | self-hosted photo gallery for photographers and artists. collections show up as tilting stacks of prints, with a deep-linkable viewer, per-collection visibility and passwords, and exif stripped on serve. one node process and one sqlite file. | sveltekit, svelte 5, sqlite |
| [**Tagsort**](https://github.com/Antoinenz/tagsort) & [**Tagfill**](https://github.com/Antoinenz/tagfill) | two small desktop apps for messy media folders. tagsort sorts files into folders by their metadata (artist, uploader, album). tagfill finds the metadata that's missing, mostly for downloaded videos, and writes it into the file. both have undo. | rust, egui |
| [**Fidget**](https://github.com/Antoinenz/fidget) | a menu bar and tray app that keeps your computer awake and your status active. it has a few modes, turns itself off when you ask the machine to sleep, and never wakes it up. mac, windows and linux. | rust, egui |
| [**Chit**](https://github.com/Antoinenz/chit) | a quick, lightweight invoice maker i built for my own once-a-month invoice. free, keeps everything on your computer, and makes a pdf with a live preview. it hasn't been tested much and won't turn into something professionals use every day, but it's there if you want something simple. | rust, egui |
| [**Claudeometer**](https://github.com/Antoinenz/Claudeometer) | desktop app that tracks your claude.ai usage limits from the system tray, with notifications and a local http api so coding agents can check their own usage and stop cleanly before they hit a limit. also runs headless. | tauri v2, rust, react |
| [**mcplug**](https://github.com/Antoinenz/mcplug) & [**mcbackup**](https://github.com/Antoinenz/mcbackup) | two minecraft server tools. mcplug is a terminal plugin manager that identifies jars by hash, updates with rollback and restarts when nobody's online. mcbackup makes versioned, deduplicated, player-aware backups to cloudflare r2. | rust, python, restic |
| [**veil**](https://github.com/Antoinenz/veil) | a self-hostable vpn meant to feel like cloudflare warp or tailscale. still in development. | rust |

there are a lot of smaller things scattered around my repos.

## what i'm working on

my biggest project isn't public yet, because it's still far too buggy to hand to anyone. it's a party host for people who want good music at their event but don't want a dj. a dj is expensive, or they have no experience, or they do and would rather enjoy the night. it started as a karaoke tool and has grown well past that. it keeps the music going on its own, gives guests controls and lyrics to sing along to, and lets me run everything from my phone. it still needs prep and some know-how, and you can't yet set it up and leave the laptop alone all evening. i want it to be the best at what it does.

a lot of it comes from [spotify-videos](https://github.com/Antoinenz/spotify-videos), which is what i originally wanted that project to be. when spotify handles the audio, you don't get enough control or reliability, so this one runs its own audio pipeline.

## tachyon studios

[tachyon studios](https://tachyon-studios.com) started as a "company" i made up for a school project, and i kept the name because i like it. it's now its own small hobbyist studio, with its own brand, website and [github org](https://github.com/tachyon-studios). everything there is still built in my free time, and its projects live in the org instead of on this account.

- [**autotype**](https://autotype.tachyon-studios.com): human-like typing schedules for google docs.
- [**podesentar**](https://podesentar.com): everyone in the room opens it on their phone and the same video plays in sync. it started as a joke and got overengineered, with per-device ids, drift telemetry, an admin dashboard and ios safari workarounds.
- [**picobot**](https://picobot.app): a chat app for the ai agents you run yourself.
- [**downloadanything**](https://downloadanything.nz): an invite-only media downloader powered by yt-dlp, rebuilt from scratch in rust with a new web app. paste a link, press enter, and each download is one bar that doubles as its own progress bar. history and files are encrypted to your password, so even i can't read them, and there's a ghost mode and a set of themes (blueprint, vhs, moss and more). the source is private.
- [**hostanything**](https://hostanything.app): host a file, paste the link, and it embeds inline wherever you drop it. i built it to get around discord's 10 mb cap. abandoned-ish too.

## homelab

i run my own proxmox cluster with two nodes, plus two more servers that aren't on proxmox yet. it's overkill on purpose. i built it to learn how to set up and look after a production environment, because i want to do that for a living one day.

the things i host run in it, in separate containers: websites behind a cloudflare tunnel, private services over tailscale, and nightly encrypted backups to cloudflare r2. the second node holds a standby copy of the web container, so the sites keep answering if the first one goes down.

separately, [shortlink.nz](https://shortlink.nz) is a url shortener and my first website with a backend. i've modernised it a bit since (cloudflare pages and supabase), but it still doesn't work that well. it stays up for the nostalgia.

## tech i reach for

`rust` `typescript` `tauri` `egui` `sveltekit` `react` `go` `python` `sqlite` `supabase` `docker` `proxmox` `cloudflare`

## say hi

[contact@rossi.nz](mailto:contact@rossi.nz) · [rossi.nz](https://rossi.nz)
