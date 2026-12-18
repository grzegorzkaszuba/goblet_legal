# Goblet of Fire Privacy Policy

Grzegorz Kaszuba operates Goblet of Fire and is the controller of personal data processed through the bot to manage League of Legends 1v1 sessions. Contact the administrator at grzegorz97kaszuba@gmail.com for privacy questions and requests.

## What data the bot uses

- **Discord account information.** The bot uses Discord user IDs to identify command users, enforce sign-up limits, check moderator permissions, and deliver messages. It stores a display name with each queue entry. A moderator may also add a Discord member or enter a guest name manually.
- **Riot IDs.** The bot saves Riot IDs submitted by players and copies them into queue entries when they sign up. Moderators may provide a Riot ID for an individual entry. The bot checks the format locally and does not connect to Riot accounts.
- **Queue records and preferences.** The bot stores queue labels, order, and session history, including entries that have been called or removed. It also stores player DM preferences and moderator notification subscriptions.
- **Command inputs.** Discord delivers command messages and slash command inputs to the bot. The bot uses the inputs to carry out commands and saves the values needed for the features above. Data comes from the person using the command, from Discord account information supplied with it, or from a moderator adding or editing a queue entry.

Joining the queue is voluntary. A self-service sign-up requires a saved Riot ID. Player DM reminders are optional.

## Purposes and legal basis

The administrator relies on legitimate interests under Article 6(1)(f) of the GDPR to run community matches, keep the queue fair and orderly, and let moderators administer sessions. This includes optional queue reminders that players turn on themselves. Use `/denydm` to stop future player reminders.

## Storage and sharing

The bot runs on the administrator's personal device and stores its database locally in SQLite. Discord carries commands, replies, channel messages, and DMs through its service. Discord describes its own processing and international transfers in its [Privacy Policy](https://discord.com/privacy).

When a player is called, the bot posts their Discord mention or guest name in the designated callout channel. The callout omits the Riot ID. Authorized moderators can view queue entries and Riot IDs. The bot can send pop details to subscribed moderators by DM and post them in a configured moderator-only channel. Players who opt in can receive their own turn reminder by DM.

Use `/ign` for private Riot ID entry. With `!ign -h`, the bot attempts to delete the original command, but people with access to that channel may see it before deletion.

## Retention

A session reset clears the active queue and its session history from the bot's active database. Saved Riot IDs, account records, notification preferences, and moderator subscriptions carry over so returning players and moderators can use them in later sessions. These records have no automatic expiry. The administrator keeps them while needed for ongoing sessions and removes them when they are no longer needed, when a valid erasure request applies, or when the bot is permanently retired.

Resetting a session or deleting a record from SQLite does not delete messages already sent through Discord. Requests about those messages can also be sent to the administrator, who can address copies within their control.

## Your rights

Contact the administrator using the details above to request access, correction, erasure, or restriction, or to object to processing based on legitimate interests. The administrator may need to confirm that the request relates to your account. You can update your saved Riot ID with `/ign` for future sign-ups. Contact the administrator to correct a Riot ID already recorded in a queue entry.

You can also lodge a complaint with a data protection authority. In Poland, this is the [Personal Data Protection Office (UODO)](https://uodo.gov.pl/en).
