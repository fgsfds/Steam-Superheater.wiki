**Q:** What's the purpose of this app?

**A:** Main purpose is to provide an easy way to install must have fixes and patches for Steam games that are broken or have troubles running on modern systems.

**Q:** Where do fixes come from? Who is curating them?

**A:** Currently, fixes database is curated by me. If the fix can be installed as is without any tweaking, I take it directly from the dev's GitHub if fix's license allows it. If it needs some work, I repack it and put it in my fixes repo: https://github.com/fgsfds/SteamFD-Fixes-Repo

**Q:** What fixes are currently available?

**A:** Current fixes can be seen here: https://github.com/fgsfds/SteamFD-Fixes-Repo/blob/master/README.MD

**Q:** Does it need access to my Steam account and/or Steam credentials

**A:** No, it gets a list of installed games from `.acf files` located in the Steam libraries without using Steam account info. Moreover,  it doesn't even require admin rights to work.

**Q:** Does it collect and share any sensitive information with anyone?
**A:** It sends crash logs which include your OS version, Superheater version and exception stack trace to my ftp for further investigation. Nothing else it collected or shared.

**Q:** Why should we trust you to not put malware inside the app or fixes?

**A:** Everything, including app's source code and fixes archives, is open and can be reviewed. Each fix can also be run though tools like VirusTotal before installing.

**Q:** What are the future plans for the app?

**A:** Linux and Deck support are currently top priority. I'm also considering making plugins for Playnite and Decky. Multiple repositories support will also be added some time in the future.