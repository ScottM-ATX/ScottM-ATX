# Scott McInnis

I live in Austin, Texas, and work at Dell. Outside of work I build software for my own house: a self-hosted home theater, and the lab it runs on.

I don't hand-write most of this code. I direct [Grok Bot](https://grok.com) agents — I set the product direction, write the specs, test on real phones and screens in the house, and iterate until it feels right. The apps themselves run entirely on my hardware, with no AI involved at runtime. The code is private and self-hosted for now.

## Scottflix

Scottflix is a Docker app I run on my Ubuntu home server. It's the remote, the lobby display, and the lighting for my theater.

From my phone I control an R_Volution player. A few screens around the house show what's playing — artwork, title, and when it ends — or a calendar when nothing is on. If the doorbell rings, that view pops up on those screens. Movie Experience and Movie Over trigger Home Assistant lighting, and can fire automatically at the start and end of a film. The app also uses my Plex and Jellyfin libraries for artwork and watch status.

I later split the calendar out as Lobby Calendar, a standalone Docker app with seasonal themes, so it can run on its own.

## What's next

I'm starting on backup and disaster recovery for the lab: a way to rebuild the server and its apps on a new box, installable Scottflix packages at major releases, and a smart movie-file backup that only copies what changed.

I also started a small read-only vehicle dashboard in the same self-hosted style. It's still early — design and data sources, not a live app yet.

[X @Scott_McInnis](https://x.com/Scott_McInnis)

<!--
Screenshot ideas to add later (not included yet):

1. Scottflix Controller on a phone (portrait), mid-movie: poster, title, transport controls, and the Movie Experience / Movie Over lighting buttons.
2. Lobby Card now-playing, landscape, on one of the lobby screens: artwork, title, and end time. A movie is clearer than a TV episode.
3. Lobby Calendar in landscape with the current seasonal theme (Christmas as of early December: garland, presents, evergreen branches, soft snow).
4. Optional: the same Lobby Card with the doorbell pop-up, cropped so the card UI is visible but the house and anyone at the door are not identifiable.

These four views (phone Controller, Lobby Card, Calendar) already appeared on a one-pager Scott approved in October. Avoid screenshots that show local URLs, IPs, settings/tokens, or the interior layout of the house more than necessary.
-->
