# CK Discord Presence Privacy Policy

Last updated November 27, 2026

This policy covers the CK Discord Presence World of Warcraft Retail add-on and its Windows companion, version 0.1.0. The add-on and companion use gameplay information to generate your Discord Rich Presence. The project does not operate a server that receives gameplay data and does not use the software to track you for advertising, run analytics, or sell your information.

## What the software processes on your computer

- **Game window.** The companion checks window titles to find the WoW window. It captures that window’s client area temporarily in memory and samples a narrow strip of pixels that the add-on renders. The companion does not save or upload those images, read game memory, or extract chat from the capture.
- **Gameplay details.** The add-on can encode your character name and realm, class and specialization, level, faction, race, guild name, WoW region, zone and subzone, instance name, type and difficulty, party or raid size and capacity, and AFK or dead status. The packet also includes a sequence number and the WoW server time. Race and guild are excluded from the strip by default. The strip is visible in the game window and can be included in a screenshot or stream of that window.
- **Local settings and diagnostics.** WoW saves your add-on preferences in `CKDiscordDB`. The companion reads your Application ID and preferences from `companion/config.json` by default. It holds the most recent decoded packet in memory while running. Normal console output can include the activity text. Debug mode and `--once` can print decoded fields, including fields that are not sent to Discord. The companion does not create a capture or log archive. If you save, redirect, or share the output, it can persist wherever you put it.

## What goes to Discord

The companion sends the configured Application ID, the companion’s process ID, and the formatted activity to your local Discord desktop client. The activity can include your character name and realm, level, class and specialization, zone and subzone or instance name and difficulty, group type and size, and whether you are AFK or dead. Depending on your configuration, it can also include a session start time for the elapsed timer, image keys and hover text, and a button label and link. The raw pixel packet, race, faction, guild name, and WoW region are not sent as gameplay fields by the current formatter.

Discord handles storage and visibility of the activity on its service. People who can see your activity depend on your Discord sharing settings. Discord’s own retention and data controls apply to copies it holds. If you follow a link from an activity card, the destination site’s terms and privacy policy apply. [Discord Privacy Policy](https://discord.com/privacy) · [Discord’s activity sharing and history controls](https://support.discord.com/hc/en-us/articles/7931156448919-Activity-Sharing-on-Discord-FAQ)

## How to control sharing and delete data

- **Choose fields.** Use `/ckd status` to see your settings and `/ckd toggle <field>` to change available fields. `/ckd privacy streamer` hides character name, realm, and guild from the strip. Turn off `show_elapsed_time` in the companion config and restart the companion if you prefer to omit the timer.
- **Stop sending updates.** Close the companion to stop publication. During normal shutdown, it attempts to clear the current status from Discord. `/ckd off` hides the strip, but the companion can continue to show a generic WoW status and can keep the last decoded details briefly until its telemetry timeout expires. Use Discord’s activity sharing settings to manage who can see your activity.
- **Remove local data.** After closing the companion and WoW, you can delete `companion/config.json`, the add-on’s `ck-discord.lua` SavedVariables file in WoW’s account `SavedVariables` folder, any backup of that file, and any console output you saved. Remove the optional startup shortcut with `companion/uninstall-startup.ps1`.
- **Manage data on Discord.** Use Discord’s profile activity controls to clear activity history or contact Discord for data requests about information it holds. Only Discord can handle deletion requests for the copies it holds.

## Contact

Project operator — Corekilla/Redwolfeey

Privacy questions and data requests — USE issues on this repo.

If you contact us, we use your contact information and the material you choose to send to respond and resolve your request. We keep that correspondence as needed to handle the request or meet legal obligations. You can use the same contact to ask for access, correction, or deletion of information you provided to us. We will publish policy revisions here with an updated date.
