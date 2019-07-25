This is for anyone that wants to clone the changes to DAVE either to contribute or just to screw around in DAVE.  The vanilla branch can also be used to revert to vanilla branches for making/testing your own things.

### Important Notes About the DAVE repository
* There is only enough changes for ceos_data.ccd to compile
* To compile startpos you will need to have the mod's main pack file in the data/ directory and set to type Movie

### General Steps:
1. Backup everything in the raw folder
2. Empty your raw folder
3. Clone the DAVE repository to that folder (https://github.com/ZadesSC/tt3k_dw9_dave.git)
4. Add everything back **except the db/ folder**
5. Open DAVE and play around

### Detailed Steps:
I'll add more details here for people not used to git and want to play around in DAVE and get into modding TW or so.  I'll be using GitHub Desktop for this as its easily available and easy to use and we are using GitHub after all.  You can choose your own git manager, I personally just use either the Linux command line or SourceTree but the choice is up to you.

Your assembly_kit folder should be at: <steam_location>\SteamApps\common\Total War THREE KINGDOMS\assembly_kit\raw_data

1. Create a GitHub account if you haven't done so already
2. Make sure you have a clean install of the TT3K Assembly Kit
3. Go to your assembly_kit/raw_data/ folder and backup the contents to somewhere on your computer
4. Delete all the contents in assembly_kit/raw_data/
5. Download and install [GitHub Desktop](https://desktop.github.com/)
6. Login using your GitHub account and then click "Clone a repository from the Internet..."
[[images/[GUIDE]-Cloning-This-Repository-for-DAVE/step6.png]]
7. Go to the URL tab and enter the DAVE repository's URL and the location of the raw folder and hit Clone
The URL of the DAVE repo: https://github.com/ZadesSC/tt3k_dw9_dave.git
[[images/[GUIDE]-Cloning-This-Repository-for-DAVE/step7.png]]
8. Now go to your backup you made you 3 and copy everything back **except for the db/ folder**, your end result should look something like this:
[[images/[GUIDE]-Cloning-This-Repository-for-DAVE/step8.png]]
9. Open DAVE and go to "Local Changes" -> "Display Local Changes" to see that local changes has been added into DAVE
[[images/[GUIDE]-Cloning-This-Repository-for-DAVE/step9.png]]

