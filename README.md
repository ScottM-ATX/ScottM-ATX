# Scott McInnis

I live in Austin, Texas, and work at Dell. Outside of work I build software for my own house: a self-hosted home theater, and the lab it runs on.

I don't hand-write most of this code. I direct [Grok Bot](https://grok.com) agents — I set the product direction, write the specs, test on real phones and screens in the house, and iterate until it feels right. The apps themselves run entirely on my hardware, with no AI involved at runtime. The code is private and self-hosted for now.

## Scottflix

Scottflix is a Docker app I run on my Ubuntu home server. It's the remote, the lobby display, and the lighting for my theater.

From my phone I control an R_Volution player. A few screens around the house show what's playing — artwork, title, and when it ends — or a calendar when nothing is on. If the doorbell rings, that view pops up on those screens. Movie Experience and Movie Over trigger Home Assistant lighting, and can fire automatically at the start and end of a film. The app also uses my Plex and Jellyfin libraries for artwork and watch status.

I later split the calendar out as Lobby Calendar, a standalone Docker app with seasonal themes, so it can run on its own.

## Scottflix screenshots

These are rendered from the live app's own pages. The now-playing poster and details are from a real movie playing at the time. Calendar events, sync user names and titles, and the sync libraries are demo data, and anything about my network or home is left out.

| | |
|---|---|
| <img src="images/controller-playing.png" width="260" alt="Scottflix Controller on a phone while a movie plays"><br>**Controller** on my phone mid-movie: transport, navigation pad and status. | <img src="images/controller-lighting-shortcuts.png" width="260" alt="Controller lighting shortcuts sheet"><br>**Lighting shortcuts:** Movie Experience and Movie Over buttons that trigger Home Assistant automations. |
| <img src="images/guest-controller.png" width="260" alt="Scottflix Guest Controller"><br>**Guest Controller:** a stripped-down remote for visitors with the now-playing art, end time, play/pause and volume. | <img src="images/settings-playback.png" width="260" alt="Scottflix settings for playback and Movie Over"><br>**Settings:** auto Movie Experience and Movie Over, minimum movie length, and credits sync. |
| <img src="images/custom-logos.png" width="260" alt="Scottflix custom logos and badge order page"><br>**Logos page:** choose badge order, hide badges, make them white or replace them (default badges shown). | |

| |
|---|
| <img src="images/sync-desktop.png" width="640" alt="Scottflix Sync desktop page with demo data"><br>**Sync** on the desktop (demo data): daily sync, recent changes, and library settings. |
| <img src="images/sync-desktop-preview.png" width="640" alt="Scottflix Sync Preview on the desktop with demo data"><br>**Sync Preview** (desktop, demo data): a banner shows how many titles would change, before anything is written. |
| <img src="images/sync-desktop-libraries.png" width="640" alt="Scottflix Sync library settings on the desktop with demo data"><br>**Sync libraries** (desktop, demo data): choose which movie and TV libraries are included. |
| <img src="images/sync-desktop-attention.png" width="640" alt="Scottflix Sync needs-attention view on the desktop with demo data"><br>**Needs attention** (desktop, demo data): titles Sync skipped because it found more than one possible match. |
| <img src="images/lobby-card-now-playing.png" width="640" alt="Lobby Card now playing"><br>**Lobby Card** on a wall display: poster, logo, ratings, format badges and when the movie ends. |
| <img src="images/lobby-calendar-christmas.png" width="640" alt="Lobby Calendar in the Christmas theme"><br>**Lobby Calendar** in its Christmas theme, with demo events. |
| <img src="images/lobby-card-idle.png" width="640" alt="Lobby Card idle logo screen"><br>The idle screen when nothing is playing. |

**Guest Controller.** A separate, simpler link for visitors that shows what's playing and only has play/pause and volume. It's a convenience for guests, not a lock. It installs as its own home-screen app.

**Sync.** A once-a-day job (3:30 AM) that copies watched status between my Plex and Jellyfin libraries, with a primary service, per-library switches, Preview before it writes and Undo for the last run.

## What's next

I'm starting on backup and disaster recovery for the lab: a way to rebuild the server and its apps on a new box, installable Scottflix packages at major releases, and a smart movie-file backup that only copies what changed.

I also started a small read-only vehicle dashboard in the same self-hosted style. It's still early — design and data sources, not a live app yet.

[X @Scott_McInnis](https://x.com/Scott_McInnis)
