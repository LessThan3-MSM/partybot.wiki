Deployment

***

If a new version of the JS is ready to be deployed the following steps must be taken:
* Log in to the server. 
* Upload the new JS to the server.
* Use **!partyexport** in Discord to save the latest check-in info to file.
* Stop the currently running JS (command: forever list, forever stop #)
* Start the new JS up (forever start partybot.js)

PartyBot Commands

***
* **!partylist**: This will list all currently created parties.
* **!partydetail** _{Party ID}_: This will list details for the specified party.
* **!partycreate** _{OPTIONAL: Party ID}_: This will allow creation of a new party.
* **!partyresize {Party ID} {Party Size}**: This will set the size of the party (default 6.)
* **!partydisband {Party ID}**: This will disband the specified party.
* **!partydisbandall**: This will disband all parties.
* **!partyjoin {Party ID}** _{OPTIONAL: User}_: This will allow the user to join the specified party.
* **!partyautojoin** _{OPTIONAL: User}_: This will enroll the user in the first available party slot.
* **!partyleave** _{OPTIONAL: User}_: This will allow the user to leave their party.
* **!partytoggleevent**: This will toggle the hot time event for timer purposes.
* **!partysethtch**: This will set hot time announcements to display on the current channel.
* **!partycheck** _{OPTIONAL: User}_: This will toggle the party status of you (or the specified user).
* **!partymotivate**: Motivate your party!
* **!hottommy**: Motivate your party NSFW!
* **!partyaddmotivation {URL/Text}**: This will add a motivation.