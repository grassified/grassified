# ![grassified — developer and Linux tinkerer](assets/profile-header.svg)

**🇺🇸 English** · 🇹🇷 [Türkçe](https://github.com/grassified/grassified/blob/main/README.tr.md)

I'm an IT student from Türkiye. I've been using and tinkering with Linux for
a long time, and I like contributing to open-source projects I use myself.
If something doesn't work the way I'd expect, I usually want to find out why.
Sometimes I get an old machine working again, and sometimes I end up sending
a fix upstream. I care about software freedom and privacy, and I like software
that's reliable, accessible, and runs well on modest hardware. I also want to
be able to understand my own fixes six months later.

## 👀 Things I'm interested in

- **Linux and hardware** · I like customizing KDE, figuring out driver issues, and keeping older machines useful. I'm also interested in what runs well on Linux, both natively and through Proton.
- **Self-hosting and tools** · Containers, home networking, backups, and shell automation. I like figuring out when it's worth automating something. I'm also interested in practical applications of AI.
- **Android and watches** · ROMs, ADB, and watch apps that still work when the connection drops.
- **Music and audio** · I like open-source players, PipeWire, ListenBrainz, and experimenting with turning data into sound. I'm interested in how players are built and what keeps playback smooth.

## 🖥️ Daily setup

`Nobara Linux` · `KDE Plasma` · `Wayland` · `Zsh`

## 👨‍💻 Languages and technologies

**Programming and scripting**

![Rust](assets/stack/rust.svg) ![Kotlin](assets/stack/kotlin.svg) ![TypeScript](assets/stack/typescript.svg) ![JavaScript](assets/stack/javascript.svg) ![Python](assets/stack/python.svg) ![C++](assets/stack/cpp.svg)

I studied Python and C++ as part of my IT education. That's also where I learned about MySQL.

**Web and databases**

![HTML and CSS](assets/stack/html-css.svg) ![MySQL](assets/stack/mysql.svg)

**Platforms**

![Linux](assets/stack/linux.svg) ![Android](assets/stack/android.svg) ![Wear OS](assets/stack/wear-os.svg) ![Web](assets/stack/web.svg)

## 🛠️ Projects I've worked on

### [WristPrompt](https://github.com/grassified/WristPrompt)

I’m building WristPrompt because I want to continue an AI chat from my watch,
keep the history on the device, and choose how I connect. I work on the watch
app and its phone companion. When I add a provider, I aim to keep its settings
and credentials separate and leave the choice to connect with the user. I also
work on saving and restoring chats, making content readable on a small screen,
and testing for regressions.

[Releases](https://github.com/grassified/WristPrompt/releases) · [Development history](https://github.com/grassified/WristPrompt/pulls?q=is%3Apr+author%3Agrassified+is%3Amerged)

### [EarthSona](https://github.com/grassified/EarthSona)

I led Asteronix, the UHRET team that started EarthSona at the 2026 NASA Space Apps
Challenge. We built it so you can explore patterns in archived NASA Earth
imagery by hearing how they change. I helped build the browser player and Studio
and kept working on the project after the hackathon. That includes getting
datasets to load faster and recover after errors, improving reliability on
mobile, making export usable from the keyboard, and preparing releases.

[Development history](https://github.com/grassified/EarthSona/pulls?q=is%3Apr+author%3Agrassified+is%3Amerged)

### [BetterCallSatellite](https://github.com/Efeatagul/bettercallsatellite)

I led CUDATech at the 2026 TUA Astro Hackathon. We built a disaster-response
prototype that puts satellite imagery, obstacle analysis, and route planning
on one map. The idea was to help responders find other ways through when the
usual roads might be blocked. I coordinated the team's work on the prototype.

## ❤️ Open-source contributions

**[Sunder](https://github.com/FrogSnot/Sunder)** is a desktop music player built
with Rust and Svelte. I worked on smooth playback, seeking and fades, and
keeping your place in a track when the audio device recovers. I also helped
integrate Linux media controls through MPRIS and the system tray.
I worked on lyrics, playlist imports and artwork, keyboard controls, and
keeping settings and window state across restarts. My contributions include
fixing races when saving settings, running Rust tests in CI, and writing
architecture and Fedora installation docs.

[My merged contributions](https://github.com/FrogSnot/Sunder/pulls?q=is%3Apr+author%3Agrassified+is%3Amerged)

**[SimpMusic Wear OS](https://github.com/Rahyan/SimpMusic-WearOS)** is a music
player for watches. I worked on keeping the right tracks in offline playlists,
making downloads more reliable, and keeping song details on the watch. I
helped the app reject invalid sessions on startup and keep usable stream
options available after temporary playback errors. I also added regression
tests for storage limits, cleanup, and retries.

[My merged contributions](https://github.com/Rahyan/SimpMusic-WearOS/pulls?q=is%3Apr+author%3Agrassified+is%3Amerged)

**[Lean11](https://github.com/solisinvictum/lean11)** is a Rust tool for
customizing Windows installation images. I helped make ISO builds safer by
protecting existing files during staging and publication. I also worked on
stopping builds when AppX servicing fails, so the last valid checkpoint is
preserved and a partially serviced image can't be published as a successful
build. I wrote regression tests for these fixes and checked them across
operating systems.

[Release notes · v0.4.1](https://github.com/solisinvictum/lean11/releases/tag/v0.4.1) · [v0.4.3](https://github.com/solisinvictum/lean11/releases/tag/v0.4.3)

## 🧭 UHRET

I co-founded [UHRET](https://github.com/uhret), a student community for software,
robotics, electronics, and hackathons. I'm its Executive Vice President. I help
organize our working teams, coordinate student teams preparing for competitions,
and support projects from planning through development. I look for hackathons
and tech events, help with membership and team communication, and support
sponsorship research and outreach.

I help build and maintain our [bilingual website](https://github.com/uhret/uhret.github.io).
I work on how it's put together, how it works on phones, accessibility, speed,
and how people find it in search. I also help with our visual identity, event
calendar, and how we present our teams and projects. On GitHub, I help organize
our repositories, maintain the project catalog, and keep forks in sync
automatically.

## 👥 Community governance

**[Territorial.io News Policy](https://github.com/grassified/territorial-news-policy)** ·
As one of three News Managers, I helped write and introduce the News Station
Constitution. We worked on reporting standards, fair moderation, corrections,
and independent appeals. The repository keeps a public record of policy changes.

**[OpenFront.io News Guidelines](https://github.com/grassified/openfront-news-guidelines)** ·
I wrote the guidelines the community officially adopted for factual reporting,
affiliation disclosures, verification, moderation, and appeals. The news
community later became inactive, and the Discord news channel was removed.
