# How to get started once you've added the bot

As you may see, when you added the bot, nothing's happened, or that you need to use /setdata in order to move on! This is because we need to set the data for logging channels. You can also set the verification key and member role, however these are optional.

### In order for members to verify themselves, you'll want to run these two commands:

- /setdata verify-key (your chosen word here)
See verification wiki for more information

- /setdata member-role (@Role)
This sets the member role for verification.

### In order for the bot to have any sort of logging (punishments, chat events, or join/leave), you'll want to run these:

For logging chat actions:
- /setdata chat (#Channel)

For logging moderation actions:
- /setdata moderation (#Channel)

For logging joins & leaves:
- /setdata join-leave (#Channel)