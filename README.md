# vrc-friend-bot

A Discord bot that monitors VRChat friends, sends activity notifications, and tracks in-game activity statistics for your all friends.

[日本語](README.ja.md)

## Features

- **Online/Offline Notifications** — Notifies you when a registered friend logs in/out.
- **Location Tracking** — Notifies you when a registered friend moves to another world or instance. Also shows the information of the world and instance.
- **Status Change Notifications** — Notifies you when a registered friend's VRChat status or status description changes.
- **Login Statistics** — Records in-game login times, login counts, and time spent in-game for all VRChat friends.
- **Automatic Friend Synchronization** — Synchronizes the VRChat friend list at startup, after WebSocket reconnections, and every six hours.
- **Activity Analysis** — Displays login frequency by hour, time spent in-game, and VRChat status usage based on time spent in each status through `stats`.
- **Mention Settings** — Controls Discord mentions in online notifications globally or individually for each friend.
- **Language Switching** — Switches the bot's display language between Japanese and English using `/lang`.

### In-game Activity vs. Web Activity

VRChat treats in-game login activity and website activity as separate events.

This bot focuses exclusively on in-game activity.

- Logging in through the VRChat website alone does not trigger an online notification.
- Web-only activity is not counted as an in-game login.
- Offline notifications are sent when a registered friend previously detected in-game leaves VRChat.

## Requirements

- Python
- A Discord bot account
- A VRChat account
- The Python packages listed in `requirements.txt`

## Installation

### 1. Create a Discord Bot

1. Create a bot application through the Discord Developer Portal.
2. Configure the necessary permissions and invite the bot to your server.
3. Prepare the IDs required by the configuration.

### 2. Configure Environment Variables

Use `.env.example` as a template and create your own `.env` file.

Configure the following environment variables:

| Variable | Description |
|---|---|
| `DISCORD_TOKEN` | Discord bot token |
| `GUILD_ID` | Discord server ID |
| `MAIN_CHANNEL_ID` | Main channel ID |
| `OWNER_ID` | Discord user ID of the bot owner |
| `VRC_USERNAME` | VRChat username |
| `VRC_PASSWORD` | VRChat password |
| `VRC_USER_AGENT` | User-Agent used for VRChat API requests |
| `STATS_TZ` | Time zone used for statistics (optional; defaults to `Asia/Tokyo`) |

### 3. Install Dependencies

Install Python and the required packages:

```bash
pip install -r requirements.txt
```

### 4. Run the Bot

Make sure all required project files are in the same directory, then run:

```bash
python bot.py
```

## Usage

### 1. Friend Management

Use the following slash commands in the configured main channel.

| Command | Description |
|---|---|
| `/add target:` | Registers a VRChat friend for Discord notifications. A dedicated text channel is created under the `VRC-Friends` category. |
| `/remove target:` | Removes a notification registration. Removing a friend does not delete their dedicated channel or message history. |
| `/list` | Displays the notification-registered friend list. |

**Important:** Removing a friend only stops Discord notifications. Activity statistics continue to be collected while the user remains a VRChat friend.

### 2. Login Statistics

Use:

```text
/stats
```

The results depend on the channel and options used.

| Usage | Result |
|---|---|
| `/stats` in the main channel | Statistics for all currently notification-registered friends. |
| `/stats` in a friend-specific channel | Statistics for that particular friend. |
| `/stats who:` | Statistics for the selected friend, regardless of notification registration status. |
| `/stats days:` | Limits the statistics to the specified number of days. |

The statistics include:

- Login frequency by hour.
- Total in-game login count.
- Total time spent in-game.
- VRChat status usage percentages.
- Individual friend statistics when viewing multiple friends.

**Note:** A friend who is already in-game when first detected may be recorded as a resumed session. This contributes to time spent in-game but does not count as a newly detected login.

### 3. Mention Settings

Use `/mention` to control whether Discord mentions are included in online notifications.

| Command | Description |
|---|---|
| `/mention state:on` | Enables mentions in online notifications. |
| `/mention state:off` | Disables mentions in online notifications. |
| `/mention state:reset` | Resets an individual friend's setting to the global setting. |

The target depends on the channel where the command is used:

- **Main channel:** Changes the global setting.
- **Friend-specific channel:** Changes the setting for that particular friend.

Individual settings take priority over the global setting.

The `reset` option is only available in friend-specific channels.

Mentions are enabled by default.

### 4. Language Switching

Use `/lang` to change the bot's display language.

| Command | Description |
|---|---|
| `/lang code:ja` | Switches the display language to Japanese. |
| `/lang code:en` | Switches the display language to English. |

The language setting is shared by the bot and stored in its database.

The selected language is retained after restarting the bot.

The default language is Japanese.

**Note:** Translations are provided for supported messages. Text without an available translation is displayed in Japanese.

## Important Notes

- Only the configured bot owner can use the management, statistics, language-switching, and mention-setting commands.
- Friend management commands must be used in the configured main channel.
- Commands must be used in the main channel or a friend-specific channel.
- VRChat API access is subject to authentication requirements and rate limits.
- Initial VRChat authentication may require two-factor authentication (2FA).
- Activity tracking begins when the bot first detects a friend. Historical activity from before tracking began cannot be reconstructed.
- You can maintain activity records even after removing someone from Discord notifications.
- Statistics are based on events received and state reconciliation performed by the bot. They are not an official VRChat activity history.
- For continuous, long-term tracking, running the bot on a server that can stay online 24/7 is recommended.


## Security

The `.env` file contains sensitive information, including your Discord bot token and VRChat credentials.

Never share or publish your `.env` file.

## Version

`1.4.0`

## Authors

- [vor_ges](https://github.com/vor-ges)
- [nur_ieren](https://github.com/nur-ieren)

## License

This project is distributed under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) (SPDX: `PolyForm-Noncommercial-1.0.0`).

- Noncommercial use, modification, and redistribution are permitted for personal use, hobbies, research, educational institutions, nonprofit organizations, and public institutions.
- Commercial use, including use for business purposes by companies, is not permitted.
- When redistributing this software, you must include a copy of the license terms (or the URL above) and the following `Required Notice` line.
- This is a source-available license, not an open-source license as defined by the Open Source Initiative (OSI).

`Required Notice: Copyright (c) 2026 vor_ges and nur_ieren`
