# Paimon Bot — Privacy Policy

Last updated: 27 December 2026

## What we process
- **Message content:** processed in memory to detect private data (passwords, tokens, card, national ID and phone numbers) posted by mistake, and to handle text commands and requests typed in a bot-created channel. Text typed as a request in that channel is sent to the relevant search provider to fulfil it. We do not save message content to our database and we do not use it to train AI or machine learning models.
- **Moderation logs:** when such a message is removed, the bot sends the sender, channel and data type (never the message text) to the alert channel chosen by the server admins, and posts a short notice in the channel where it happened. This log stays inside Discord.
- **Member data:** when a member joins or changes their profile in a server, the bot checks their username, display name and nickname for private data and alerts server moderators. Names are not saved to our database.

## What we store outside Discord
- Server settings: server, channel and message IDs, and which detection types admins turned off.
- IDs of users who opted out.
- Items users choose to save to their personal list, linked to their user ID.
- Temporary session state used to resume the bot after a restart, which can include the requesting user's ID and name.
- Operational console logs containing server names/IDs, usernames and command names.

We do not sell data or share it for advertising.

## Your choices
- `/privacy optout` stops the bot from processing the content of your messages. `/privacy optin` turns it back on.
- Server admins can change detection settings with `/secret`. These settings are deleted when the bot is removed from the server.
- To request access to or deletion of your data, contact us at https://discord.gg/uGk8QcZMRs
