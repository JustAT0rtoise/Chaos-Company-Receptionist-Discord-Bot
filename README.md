<p align="center">
<img width="498" height="356" alt="image" src="https://github.com/user-attachments/assets/4e968b7f-e4fb-46f4-ad3c-000b6179c36c" />  
</p>

# Chaos Company Receptionist - Discord Bot

## Overview
The Chaos Company Receptionist is a [Discord bot](https://en.wikipedia.org/wiki/Discord#Developer_tools_and_bots) made with C\# and .NET, using the [Discord.Net](https://github.com/discord-net/Discord.Net) wrapper for the Discord API and [MySQL Connector](https://dev.mysql.com/doc/connector-net/en/) to get game data stored on my self-hosted servers. 

Its main purpose is to provide players of my game, Chaos Company, with the ability to view their own or other players' statistics from outside the game.

<!-- TODO: Add a section showing the general flow of how the project works w/ a visual diagram + a video of it working -->

## Purpose of this Repository
This is a public-facing repository of my "Chaos Company Receptionist" Discord bot. This repository is for:
- Reporting issues or suggesting new features.
- Staying up to date with new updates
- Keeping the bot's code private for security and proprietary reasons. However, if you are a recruiter or have other reasons, a request can be made to see the private repository.

## Usage
To use the Discord bot for yourself, join [my Discord server](https://discord.com/invite/wGM3y9N).
> *Since it is currently in development, it might not be online all the time.*

Below are the commands you can _currently_ run:
### /ping
This command is used as an easy check to see if the bot is currently active and running.
- If the bot is running, you will receive a "Pong!"
<!-- Original: width="550" height="143"  -->
<img alt="image" src="https://github.com/user-attachments/assets/e833ca34-0cae-46c8-8176-050105d5ae13" width="35%" height="auto"/>

- Otherwise, you will receive Discord's default "application did not respond" message.

### /employee-data
This command is used to get a player's data from the Chaos Company game. 
- This can be done by either searching for their name: `/employee-data username: SomeUsername`
- Or by searching for their Roblox UserID: `/employee-data userid: 1234567`
<!-- Original: width="384" height="385" -->
<img alt="image" src="https://github.com/user-attachments/assets/a0238b31-66f0-4089-b3f1-c4f8a0b7ab56" width="35%" height="auto" /> 

### /active-server *(in-progress)*
This command is used to get the info of a specific server by specifying its GUID:
`/active-server server-guid: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`

Getting a server's GUID is possible by getting it in-game or with the following command:

### /servers *(in-progress)*
This command is used to list all current active servers and general statistics on the players currently online.

## Next Steps
My current goals for the project are:
- Finish all of the main commands (server data, user data, etc)
- Have the bot have high uptime (this will take the longest, as it has the prerequisite of my homelab being finished along with maintenance costs figured out)
- Add extra capabilities for interaction with the Roblox game (activating in-game events, story elements, etc)
