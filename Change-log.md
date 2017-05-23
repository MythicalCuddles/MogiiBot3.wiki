Started to make a change-log when Version 1.13 was released, therefore the earliest change-log will be for Version 1.13

# MogiiBot Change-log - **Version 1.16.2.21517**

* Added more socials to $about including Xbox and PSN usernames, Nintendo ID and Steam ID.

* Changed $buychips to be a user command. Users can $buychips to buy a specified amount of chips to play games with.

* Added $sellchips to allow users to sell their chips that they have or won in games.

* Added $buyslots as a game that users can play. Match two emotes in the middle row to 

* Added $currentvalue to allow users to see the current exchange rate for coins and chips.

* Added social commands to allow users to add more information about their accounts - $setxbox, $setpsn, $setnintendoid, $setsteam


# MogiiBot Change-log - **Version 1.15.0.21517**

* Added ServerMod to the permissions list. For future use.

* Added a new method in the extension class for games.

* Fixed an issue with $force commands where a response was not given to the current channel.

* Bot Owner commands added to spice up $about.

* Changed $dice to now roll x amount of 6-sided dice inputted by the user.

* Added $disagree

* Added an alias for $givecoins so users can now just use $pay.

* Fixed an issue where the bot would get coins for posting messages.


# MogiiBot Change-log - **Version 1.14.0.20517**

* Added config string ChangelogLink to link to the changelog.

* Added config option PostedLastMonth to be used in the future.

* Added a Dictionary for Reactions to be used in future polls.

* Added an extension to fix the issue with the C# Random Class.

* Fixed an issue with the $twitch command which allowed staff to input a twitch link without proper formatting. To come back to in the future for improvements.

* Twitch command messages now get deleted when the bot has preformed the command.

* Added a class to handle the configuration variables that were not editable.

* Changed $dice to allow the user to input the amount of sides they wish to have. The default is 6.

* Added $dice20 for the user to be able to roll a 20-sided dice.

* Changed $dice, $dice20 and $flipcoin to be using the new extension added to fix the Random Class.

* Added variables within the Music Handler to allow it to be formatted similarly to the quotes command. For future improvements. 

* Updated the $approve link to fix the embed issue when the command was issued.


# MogiiBot Change-log - **Version 1.13.0.15517**

* Added $togglequotes to allow a staff member to toggle the $quote command.

* Changed the way $quote works, allowing it to be toggled and not displaying the last quote sent.

* Configuration variables have been updated to state which channel id is being used.

* Changed $awardcoins to prevent a staff member from being able to award negative coins.

* Added $finecoins to allow a staff member to fine a user a specified amount of coins.

* Added totalcoins to $stats

* Changed the way the coin system awards coins. Coins are now only awarded if the message is **not** a command.

* Added leaderboards for coins and chips. ($leaderboard coins/chips)

* Added $leaderboardamount to allow staff members to set the amount of users that get displayed in the leaderboards.

