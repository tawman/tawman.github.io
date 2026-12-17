---
layout: single
title: "Why My Daily Driver Is Omarchy"
date: 2026-12-17 08:00:00 -0600
categories: linux development
tags: omarchy linux arch hyprland series-omarchy
permalink: /:year/:month/:title/
---

Two minutes to install. Three and a half hours before I noticed the time.

On the evening of Monday, September 7th, I took some space from my Windows SSD, made a new partition,
and installed [Omarchy](https://omarchy.org) alongside Windows as a dual boot.
The installer started at 9:02 PM. Setup finished at 9:04 PM. By 9:07 I was logged in, and my first
session ran three and a half hours, not because something was broken, but because everything worked
and I kept finding things I liked.

This is the first post in a short side thread to my
[OpenRig series](/2026/12/from-one-agent-to-a-team/). Everything in that series runs on this desktop,
so it seemed fair to explain why.

## Decades of trying

My history with desktops is long and a little restless:

- **The early years:** an Apple IIe first, then Unix, DOS and Windows/Mac OS (my first Mac was a Mac IIsi in 1991).
- **1996:** Red Hat Linux on a Gateway 2000. At work we used X terminals connected to Sun
  workstations, so my home desktop matched my work desktop exactly. I loved it.
- **2003 onward:** .NET development, which made Windows the one constant through every other change,
  on real hardware or in a VM.
- **2011-2021:** a decade on macOS as my development environment, with Windows running alongside in a
  VM for the .NET work. macOS was polished, Unix underneath, and stayed out of my way.

Over those years I came back to Linux more than once. Every time, I spent the first week configuring
instead of working: drivers, fonts, choosing and tuning a window manager, dotfiles copied from someone
else's repo. I'd get it mostly right, and the rough edges would wear me down.

**Omarchy is the first Linux distro in all those years that got it right the first time.** I don't
expect to boot into Windows or need a Mac again.

## What it actually is

Omarchy is an opinionated setup on top of Arch Linux with the Hyprland tiling window manager. The
opinion is the point. Someone already made the hundred small decisions (the terminal, the fonts,
the keybindings, the theme, the bar, the screenshot tool, the default apps), and made them well. You
start from a finished desktop and change what you want, rather than building one from parts.

A few things won me over in that first session:

- **Keyboard first, everywhere.** Windows tile themselves. Workspaces are a keystroke away. My hands
  rarely leave the keyboard, which matters when most of my day is terminals.
- **It's pure eye candy, right out of the box.** "Looks good" undersells it. The themes are
  beautiful and consistent across the terminal, the bar and the apps, and switching one switches
  everything.
- **It stays current.** I started on Omarchy 4.0.2 with the stock Arch kernel. Three months later
  I'm on 4.6.1 with its own kernel, and the updates have been uneventful.
- **It's easy to make it yours.** The bar takes small plugins written in QML. I've published two:
  a [UPS status widget](https://plugins.omarchy.org/plugin.html?id=io.github.tawman.nut-ups) and a
  [one-button ScanSnap scanner](https://plugins.omarchy.org/plugin.html?id=io.github.tawman.scansnap).
  Each one went from idea to an Omarchy plugin submission in under an hour, built with an agent.
  That story gets its own post later.

## It replaced Windows and the Mac, not just complemented them

The real test of a daily driver isn't the window manager. It's whether everything else you use all
day simply works. On Omarchy it does, and it looks as good as the Windows and Mac versions:

- **Voice dictation, when I want it:** I hold F9, talk, let go, and the words land wherever my cursor
  is. I'm still a hands-on-keyboard guy, but it's there, and it works everywhere.
- **Development:** VS Code, JetBrains Rider, .NET, Node.js, git and Docker.
- **Work and meetings:** Slack, Zoom, Google Meet, Microsoft Teams, Chrome and Chromium.
- **Everyday:** Spotify, YouTube, YouTube TV, Google Messages, Gemini and Bluetooth devices.
- **Creating:** screenshots, screen recording, video editing and image editors.
- **Local AI:** a local model for jobs like video transcription, plus text-to-speech so my agents can
  read "needs you now" items aloud.
- **Corporate compliance:** the endpoint security and compliance agents a company requires run on it
  too.
- **Hardware:** my ScanSnap scanner, which I'd always run from Windows, now scans to searchable PDF
  from the bar. My old HP LaserJet prints too, with a little friction; I print so rarely that I haven't
  bothered to smooth it the way I did the scanner.

There was no list of things I had to give up. That's the part I didn't expect.

## Why it fits running a team of agents

My main workstation, which I call Ender, runs more than two dozen AI agents in terminal panes. That
workload wants exactly what Omarchy is good at: lots of terminals, fast switching between them, and a
desktop that never asks for attention. Inside those terminals I run **herdr**, a terminal multiplexer
built for coding agents: it groups the agents into workspaces and panes, and shows at a glance which
ones are working, waiting on me, or done. Tiling gives every herdr window a place, and the keyboard
moves me between agents without hunting for a window.

The surprise was how well the agents and the desktop get along. They can read and change the same
configuration files I can, so "make the bar show my decision queue" turns into a plugin, and "why is
this window rule wrong" gets an answer from the agent sitting next to it.

I run the workstation itself the same way. Claude comes with an Omarchy skill, so a Claude session
is my desktop's DevOps team: I say what I want changed (a keybinding, a monitor layout, a new app,
the bar) and it makes the change the Omarchy way, or I ask how something works and it shows me.

## What's next in this thread

Short posts, one day after each OpenRig post:

1. **Why my daily driver is Omarchy** (this post)
2. **Terminals as a team wall:** where every agent has a pane
3. **DevOps for my desktop:** Claude with the Omarchy skill runs the workstation
4. **Plugins in under an hour:** how the UPS and ScanSnap plugins got built
5. **Being reachable without watching a screen:** push alerts and a voice for "needs you now"
6. **When the desktop fights back:** the honest bits, and how they got fixed

If you've bounced off Linux on the desktop before, as I did more than once, this one is worth a
weekend. In my case it took two minutes.
