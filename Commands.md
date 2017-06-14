**Current Commands for Bot Version 1.16.2.21517**

Commands are separated into different Modules. 

**Command Syntax:** $command _or_ @MogiiBot#1772 command.

You can also run some commands in the Direct Messages to the bot. To do so, simply use command with no prefix.

# Command List Legend
_{ } Shows mandatory parameters_

_[ ] Shows optional parameters_

_( ) Shows aliases for the command_

# Module Legend
1. [Jump to: User Modules](#User-Modules)

# User Modules
## Help Module
$help _- Sends a message linking back to this WIKI page, containing a list of all the commands available._

$support [message] _- Sends a support message to the support team. Please only use it if you have any issues with the bot!_

## Info Module
$stats _- Returns some statistics about the bot._

$hotlines _- Sends links containing suicide prevention hotlines into the chat the command was issued._

$poll _- Sends the poll link users are asked to fill out first time joining._

$website _- Sends a link to the forums._

$currentvalue _- View the current value for buying and selling chips._

$minecraftip ($ip) _- Sends the Minecraft IP address into chat._

$vote _- Sends the voting links for Minecraft into the chat._

$email _- Posts the email for MogiiCraft into chat._

## Public Module
$hug {@user} _- Send a virtual hug to a friend!_

$setabout {about message} _- Set your about message that others can see._

$about [@user] _- Sends the about information about the user into chat. If no user is specified, your about information is sent._

$setpronouns {pronouns} _- Set your pronouns so that others can see them._

$setname {name} _- Set your name so that others can see it._

$setgender {gender} _- Set your gender so that others can know._

$setmcusername ($setminecraftusername, $mcreg, $mcregister) {minecraft username} _- Assigns your Minecraft username with your Discord username._

$setxbox {gamertag} _- Assign your Xbox Gamertag with your Discord username._

$setpsn {psn} _- Assign your PSN with your Discord username._

$setnintendoid {id} _- Assign your Nintendo ID with your Discord username._

$setsteam {steam id} _- Assign your Steam ID with your Discord username._

$suggest {message} _- Make a suggestion for the bot._

## Fun Module
$dice [Amount of dice to roll] _- Rolls x amount of 6-sided dice and returns the number it lands on in chat. 1 dice is rolled if no value is entered._

$dice20 ($d20) _- Rolls a 20-sided dice and returns the number it lands on in chat._

$flipcoin ($flip, $tosscoin, $coinflip) _- Flips a coin, returning the landed state whether it is heads or tails._

$approve _- Sends an image into the chat showing that Harold Approves._

$nice _- NOICE image is sent._

$hehe _- Hehe!_

$disagree _- Disagree image is sent._

$why _- y tho_

$groot _- Sends an image of baby Groot dancing._

$answer ($question) _- The answer to life, the universe and everything._

$noticeme _- Try your luck to see if Senpai will notice you. Notice Me Senpai!_

$coins [@user] _- Returns the amount of coins the specified user has. If no user is specified, your coins are returned._

$givecoins {@user} {coins} _- Share your coins with the specified user._

$quote _- Get a random quote from the list set by the staff._

$music _- Get a random link from the list set by the staff._

$gitgud _- git gud._

## Leaderboard Module
$leaderboard coins _- Prints out the leader-board containing the top users with the most coins._

$leaderboard chips _- Prints out the leader-board containing the top users with the most chips._

## Gamble Module
$buychips {chip amount} _- Buy the specified amount of chips._

$sellchips {chip amount} _- Sell the specified amount of chips._

$buyslots {amount of chips to use} _- Play the slots game with the specified amount of chips._

# NSFW Modules for NSFW Server Members
**Warning: The following command(s) gather images from a website rated 18+! By issuing the command(s), you agree that you  are 18 years or older. I am not responsible for what you see or get from issuing these command(s).**

## NSFW Module
$rule34gamble ($34gamble) _- Generates a random ID and returns an image from the Rule34 Website. (18+)_

# Admin Modules
## AdminModule
$say {message} _- Echos the message back into the channel, making the author the bot. The command message will be deleted if the required permissions are present._

$togglesenpai _- Toggles the $senpai command._

$togglequotes _- Toggles the $quote command._

$playing {message} _- Changes the playing message for the bot._

$twitch ($streaming, $twitchstreaming) {twitch.tv link} {playing message} _- Buts the bot into Streaming Mode if a twitch.tv link is provided, and also changes the playing message to the message sent._

$welcome {@user} _- Send the introduction messages into the assigned channels to welcome the user to the server. Command is available just in-case for some reason the bot fails to welcome a new user._

$awardcoins {@user} {coins} _- Award the mentioned user the specified amount of coins. An award message is also posted._

$finecoins {@user} {coins} _- Fine the mentioned user the specified amount of coins. A fine message is also posted._

$setwelcome ($setwelcomemessage, $sw) {welcome message} _- Custom set the welcome message which is used to greet new users._

$testwelcome {@user} _- Replies to the channel the command was issued, testing the welcome message out with the mentioned user._

$addquote {quote} _- Add a quote to the database._

$listquotes _- Returns a list of the quotes along with the ID that the quote was assigned in the database._

$editquote {quote id} {quote} _- Update a quote on the list._

$deletequote {quote id} _- Delete the quote from the database._

$addvotelink {link} _- Adds a $vote link to the database._

$listvotelinks _- Returns a list of the voting links along with the ID that the link was assigned in the database._

$editvotelink {vote link id} {link} _- Update a voting link on the list._

$deletevotelink {vote link id} _- Delete the vote link from the database._

$addmusic {link} _- Adds a $music link to the database._

$listmusic _- Returns a list of the music links along with the ID that the link was assigned in the database._

$editmusic {music link id} {link} _- Update a music link on the list._

$deletemusic {music link id} _- Delete the music link from the database._

$mclist _- Gets a list of all the Minecraft usernames that have been assigned to a Discord username._

$toggleunknowncommand _- Toggle the "Unknown Command" message when the bot doesn't recognise the command typed._

## Force Module
$force about {@user} {about description} _- Force change the about message for the user mentioned._

$force name {@user} {name} _- Force change the name message for the user mentioned._

$force pronouns {@user} {pronouns} _- Force change the pronouns for the user mentioned._

$force gender{@user} {gender} _- Force change the gender message for the user mentioned._

$force minecraftusername {@user} {username} _- Force change the Minecraft username message for the user mentioned._

$force coins {@user} {coins} _- Force change the coin value for the user mentioned._

$force xboxgamertag {@user} {gamertag} _- Force change the xbox gamertag for the user mentioned._

$force psn {@user} {netword name} _- Force change the psn for the user mentioned._

$force nintendoid {@user} {nintendoid} _- Force change the nintendo id for the user mentioned._

$force steamid {@user} {steamid} _- Force change the steamid for the user mentioned._

## Set Module
$set status online (online: active, green) _- Sets the bot's status to online._

$set status donotdisturb (donotdisturb: dnd, disturb, red) _- Sets the bot's status to do not disturb._

$set status idle (idle: afk, yellow) _- Sets the bot's status to idle._

$set status invisible (invisible: hidden, offline, grey) _- Sets the bot's status to invisible._

$set rule34 {value} _- Set the max gamble id for the rule 34 gamble game._

$set leaderboardamount {value} _- Set the amount of users that appear in the leader-boards._

## Send Module
$send channelmessage (channelmessage: cmessage, channelmsg) {channel id} {message} _- Sends a message to the channel specified._

$send privatemessage (privatemessage: pm, dm, directmessage) {@user} {message} _- Sends a private message to the user specified._

# Server Owner Modules
## Server Owner Module
No commands yet.

# Bot Owner Modules
## OwnerModule
$prefix {prefix} _- Change the prefix on **ALL** of the commands._

$setupdatabase _- Sets up the database, adding all the users to the database. **For setup and installation purposes only**!_

$botignore {@user} _- Toggle if the bot ignores the specified user._

$setcointochipratio {value} _- Sets the amount of coins a single chip costs._

$setchiptocoinratio {value} _- Sets the amount of coins a single chip sells for._

$addteammember {@user} _- Add the user to the Development and Management team._

$removeteammember {@user} _- Remove the user from the Development and Management team._

$addmythicalcuddlesmember {@user} _- Add the user to the MythicalCuddles team._

$removemythicalcuddlesmember {@user} _- Remove the user from the MythicalCuddles team._

## ConfigModule
$setconfig {command} {ulong value}

Commands include:

nsfwserverid _- Set the NSFW Server ID._

rule34gamblechannelid _- Set the Channel ID for the Rule34 Game._

mogiicraftserverid _- Set the Main Server ID._

welcomechannelid _- Sets the Channel ID for the Welcome Channel._

logchannelid _- Sets the Channel ID for the Main Server Log._

minecraftchannelid _- Sets the Channel ID for the MineCraft related chat._

supportchannelid _- Set the Channel ID for the support messages to be forwarded to._

suggestchannelid _- Set the Channel ID for the suggest messages to be forwarded to._

ownerlogchannelid _- Sets the Channel ID for the Backup Log._