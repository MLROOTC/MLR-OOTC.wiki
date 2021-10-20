1. Review the files changed in the recent changes from a Merge Request. Download those files onto your pc.
> i. Make special note of any changes to config.ini.
> ii. Any script change that imports a module as "src.Cogs." needs to be changed to "Cogs." due to the file structure on the host.
2. Using WinSCP or similar program, log into the host.
> i. credentials to log into the bot can be found on Vultr.com's website. Use the provided IP, provided userID and password saved in ootc's password document. Userid and Password can also be found on Vultr's website.
3. Patch the files that need updating in their appropriate folders. Log out of WinSCP.
4. Login to Vultr.com and go to the server detail page.
5. Open up the web browser console on the top right of the page.
> i. If user has been logged out of the console, login the same way you did for WinSCP.
6. Enter "jobs" into the console to see the scripts currently running in the background.
7. type "fg #" where # is the job# for the scipt discord_bot.py.
8. Press Ctrl+C to end the process.
9. Start the bot up by entering the command: "sudo python3 discord_bot.py &"
10. Test the bot to see if the patch was accepted. Close the console if so.