# Goblet of Fire Privacy Policy

Grzegorz Kaszuba operates Goblet of Fire as a private test bot on a Discord server with only the operator as a human member. For privacy questions or requests, contact grzegorz97kaszuba@gmail.com.

## Data used in the test

The bot receives Discord commands to test the League of Legends 1v1 queue. Its SQLite database on the operator's computer stores Discord user IDs, display names or manually entered guest names, Riot IDs supplied for testing, queue positions and session history, and notification preferences. The bot uses these details to manage the queue, prevent duplicate sign-ups, and test player callouts and notifications. It checks Riot ID format locally and does not connect to Riot accounts.

## What goes through Discord

Discord handles bot commands, replies, channel messages, and DMs. The test server's callout channel displays a mention or guest name when an entry is popped. Moderator responses and notifications can contain the Riot ID. Player reminders are sent by DM when enabled. Use `/ign` for private entry. With `!ign -h`, the bot attempts to delete the original command message after Discord receives it. See [Discord's Privacy Policy](https://discord.com/privacy).

## Retention and deletion

A session reset clears queue entries and session history from the bot's active database. Saved Riot IDs, account records, and notification preferences remain across resets. The operator will remove the local test database when the test ends. A reset or deletion of the local database does not remove messages already sent through Discord.

Contact grzgorz97kaszuba@gmail.com to ask about data held by the bot or request access, correction, or deletion. Use `/denydm` to turn off player DMs.

This policy describes the solo local test. The operator will update it before inviting other testers or moving the bot to hosted infrastructure.
