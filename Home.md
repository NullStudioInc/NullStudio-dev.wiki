# NullStudio Wiki

Welcome to the official wiki for [NullStudio](https://github.com/RDXFGXY1/NullStudio)!  
Here you'll find documentation, guides, and information about our Discord bots: NullTracker and Null-Music.

---

## 📖 Table of Contents

- [Overview](#overview)
- [NullTracker](#nulltracker)
  - [Features](#nulltracker-features)
  - [User Guide](#nulltracker-user-guide)
  - [Release Notes](#nulltracker-release-notes)
- [Null-Music](#null-music)
  - [Features](#null-music-features)
  - [Bot Commands](#null-music-bot-commands)
- [Contribution & Community](#contribution--community)
- [Support](#support)

---

## Overview

NullStudio is a collection of advanced, modular Discord bots designed for server management, moderation, and music playback.  
Our bots are open-source, easy to use, and built with the latest Discord API features.

---

## NullTracker

### NullTracker Features

- **Real-Time Logging:** Tracks and logs member joins/leaves, bans, kicks, role changes, voice channel activity, channel changes, and more.
- **Role & Permission Monitoring:** Advanced analysis and alerting for sensitive role/permission changes.
- **Modular Design:** Enable only the logs/features you need for your server.
- **Audit Log Integration:** See who made changes and when.
- **Performance & Security:** Optimized for speed, reliability, and robust error handling.
- **Easy Setup:** Hybrid command system with both text and slash commands.

### NullTracker User Guide

See the full guide [here](https://github.com/RDXFGXY1/NullStudio/blob/main/NullTracker/Help/NullTracker%20-%20Complete%20User%20Guide.md).

**Setup Example:**

- Set up a log channel for member changes:
  ```
  @setlogchannel members join_leave
  ```
- Use `/reset_channel` to quickly reset or update log assignments.

**Log Types:**
- **Messages:** content_modifications, pinned_messages, bulk_deletions, reaction_changes
- **Voice:** connections, state_changes
- **Members:** join_leave, bans_kicks, timeouts, profile_changes, role_updates
- **Roles:** created, deleted, updated
- **Server:** appearance, community_updates, safety_settings
- **Moderators:** warnings, automated_actions, purges
- **Channels:** lifecycle, permissions, slowmode
- **Integration:** webhooks, bot_management
- **Emojis:** emoji_log_type

### NullTracker Release Notes

#### v1.1
- New `/reset_channel` command for easier log management.
- Only admins with "Manage Channels" can use.
- [Full Release Notes](https://github.com/RDXFGXY1/NullStudio/blob/main/NullTracker/About%20Bot/Releases/NullTracker%20v1.1%20-%20Channel%20Log%20Reset%20Command)

#### v1.0
- Advanced Security Role Monitor with risk assessment, smart batching, audit log integration.
- Performance & memory improvements, new permission monitoring, better error handling.
- [Full Release Notes](https://github.com/RDXFGXY1/NullStudio/blob/main/NullTracker/About%20Bot/Releases/NullTracker%20v1.0.md)

---

## Null-Music

### Null-Music Features

- **YouTube Streaming:** Play audio from YouTube with search or direct links.
- **Dynamic Queue:** Add, skip, shuffle, or loop tracks.
- **Personal Playlists:** Create, manage, and share your playlists.
- **Lyrics Fetching:** Get lyrics for currently playing songs (when available).
- **Slash Commands:** Modern, easy-to-use interface.
- **Auto-Disconnect:** Leaves empty voice channels automatically.

### Null-Music Bot Commands

See all commands [here](https://github.com/RDXFGXY1/NullStudio/blob/main/NullFrequance/Commands/Bot%20Commands.md).

**Common Commands:**
- `/play <query>` – Play a song or add to the queue
- `/pause`, `/resume`, `/skip`, `/stop` – Control playback
- `/queue`, `/nowplaying` – View what's playing and the queue
- `/loop <mode>`, `/shuffle` – Loop or shuffle songs
- `/playlist create/add/list/show/delete/load` – Manage playlists
- `/lyrics` – Get lyrics (if enabled)

---

## Contribution & Community

NullStudio is open-source and welcomes contributions!  
Join our [Discord Server](https://discord.gg/Cav4uhqJf8) for support, feature requests, and community discussions.

- To contribute, open an issue or pull request on [GitHub](https://github.com/RDXFGXY1/NullStudio).

---

## Support

If you need help or have suggestions, please:
- Open an [Issue](https://github.com/RDXFGXY1/NullStudio/issues)
- Join the [Support Discord](https://discord.gg/Cav4uhqJf8)

---

**NullStudio Team**