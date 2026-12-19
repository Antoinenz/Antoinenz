<div align="center">

# yo, it's antoine

**full-stack dev and photographer in auckland, new zealand. kiwi and french.**

i like building small, fast, self-hostable things, mostly in rust and typescript.

[rossi.nz](https://rossi.nz) · [antoinerossi.nz](https://antoinerossi.nz) · [instagram](https://instagram.com/antoinenzfr) · [linkedin](https://linkedin.com/in/antoinenzfr)

</div>

## about me

my grandfather registered `rossi.nz` when i was a kid and got me into coding. i learned python at about 10, then html and css, and later rust, go and whatever else a project needed. i spent 2023 to 2025 in france, came back fluent, and kept coding and shooting the whole time.

none of this is my job yet. it's all hobby, practice, or a tool i wanted and couldn't find. i'm studying electrical engineering, and when that's done i'll probably get a job or start something of my own.

most of what i build ends up the same way: one binary, one folder to back up, runs on your own machine, no telemetry, no electron.

when i'm not coding i'm behind a camera, running events, or on a mixing desk, usually for fun or to help out.

## stuff i've built

| project | what it is | built with |
|---|---|---|
| [**OpenAir**](https://github.com/Antoinenz/OpenAir) | open-source, cross-platform airplay 2 transmitter. streams your pc's audio to homepods, apple tvs and shairport sync, multi-room and lossless. the whole protocol stack is written from scratch. | rust |
| [**Vitrine**](https://github.com/Antoinenz/Vitrine) | self-hosted photo gallery for photographers and artists. collections show up as tilting stacks of prints, with a deep-linkable viewer and per-collection passwords. one node process and one sqlite file. | sveltekit, sqlite |
| [**Tagsort**](https://github.com/Antoinenz/tagsort) & [**Tagfill**](https://github.com/Antoinenz/tagfill) | two small apps for messy media folders. tagsort sorts files into folders by their metadata. tagfill finds missing metadata on the web and writes it into the file. both have undo. | rust, egui |
| [**Fidget**](https://github.com/Antoinenz/fidget) | a menu bar and tray app that keeps your computer awake and your status active. mac, windows and linux. | rust, egui |
| [**Chit**](https://github.com/Antoinenz/chit) | a quick, lightweight invoice maker i built for my own once-a-month invoice. free, and everything stays on your computer. it hasn't been tested much and won't turn into something professionals use every day. | rust, egui |
| [**Claudeometer**](https://github.com/Antoinenz/Claudeometer) | tray app that tracks your claude.ai usage limits, with a local http api so coding agents can check their own usage and stop before they hit a limit. | tauri, rust, react |
| [**mcplug**](https://github.com/Antoinenz/mcplug) & [**mcbackup**](https://github.com/Antoinenz/mcbackup) | two minecraft server tools: a plugin manager that updates with rollback, and versioned, player-aware backups to cloudflare r2. | rust, python |
| [**veil**](https://github.com/Antoinenz/veil) | a self-hostable vpn meant to feel like cloudflare warp or tailscale. still in development. | rust |

there are a lot of smaller things scattered around my repos.

## what i'm working on

my biggest project isn't public yet, because it's still far too buggy to hand to anyone. it's a party host for people who want good music at their event but don't want a dj, because a dj is expensive, or they have no experience, or they'd rather enjoy the night. it started as a karaoke tool and has grown well past that. it keeps the music going on its own, gives guests controls and lyrics to sing along to, and lets me run everything from my phone. it still needs prep and some know-how, and you can't yet leave the laptop alone all evening. i want it to be the best at what it does.

a lot of it comes from [spotify-videos](https://github.com/Antoinenz/spotify-videos), which is what i originally wanted that project to be. when spotify handles the audio you don't get enough control or reliability, so this one runs its own audio pipeline.

## tachyon studios

[tachyon studios](https://tachyon-studios.com) started as a "company" i made up for a school project. it's now its own small hobbyist studio, with its own brand, website and [github org](https://github.com/tachyon-studios) where its projects live. everything there is still built in my free time.

- [**autotype**](https://autotype.tachyon-studios.com): human-like typing schedules for google docs.
- [**podesentar**](https://podesentar.com): everyone in the room opens it on their phone and the same video plays in sync. it started as a joke and got overengineered.
- [**picobot**](https://picobot.app): a chat app for the ai agents you run yourself.
- [**downloadanything**](https://downloadanything.nz): an invite-only media downloader powered by yt-dlp, rebuilt from scratch with a new web app. history and files are encrypted to your password, so even i can't read them. the source is private.
- [**hostanything**](https://hostanything.app): host a file, paste the link, and it embeds inline wherever you drop it. built to get around discord's 10 mb cap. abandoned-ish.

## homelab

i run my own proxmox cluster with two nodes, plus two more servers that aren't on proxmox yet. it's overkill on purpose. i built it to learn how to set up and look after a production environment, because i want to do that for a living one day.

my sites and services run in it, in separate containers behind a cloudflare tunnel, with nightly encrypted backups to cloudflare r2 and a standby web container on the second node.

separately, [shortlink.nz](https://shortlink.nz) is my first website with a backend. it doesn't work that well, but it stays up for the nostalgia.

## tech i reach for

`rust` `typescript` `tauri` `egui` `sveltekit` `react` `go` `python` `sqlite` `supabase` `docker` `proxmox` `cloudflare`

## say hi

[contact@rossi.nz](mailto:contact@rossi.nz) · [rossi.nz](https://rossi.nz)
