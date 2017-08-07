![version1.23.0](http://i.imgur.com/Sn41XHz.png)

***

* Added more configuration variables to make guilds have their own individual welcome messages, along with log channels and welcome channels.
* Added a user extension to easily load the coins from the database.
* Added HandleMusicReactions to change the $listmusic command into a menu style.
* Added $image to allow the user to get a random image from the database that had been added by a staff member.
* Added $addimage to allow staff members to add images to the database.
* Added $listimages to post the Ids of all the images in the database in a menu styled list.
* Added HandleImageReactions to allow the user to navigate the menu for $listimage.
* Added $deleteimage to allow staff to remove an image from the database.
* Added $editimage to allow staff to edit the link for an image in the database.
* Added $force without parameters to show the syntax along with available options to the user.
* Added $set without parameters to show the syntax along with the available options to the user.
* Added $send without parameters to show the syntax along with the available options to the user.
* Added $coins and $mogiicoins to the list of aliases for $purse/$wallet

***

* Moved reaction methods to ReactionHander class to sort the reaction event and make it more neater.

***

* Changed $setwelcome to be a server owner command instead of an admin command.
* Changed $listmusic from a list to a menu styled list, allowing more Ids to be shown to the user.
* Changed the $about footer layout to show the footer icon only if the user has some text in their footer.

***

* Fixed an issue with $listtransactions where the user was given an option go to page 3 from page 2, even though page 3 wouldn't exist.
* Fixed an issue where staff members couldn't send messages via MogiiBot by mentioning the channel they wished the message would be sent to.

***

* Removed the original $coins/$mogiicoins command layout.

***