MyData is not able to create new databases or to maintain its structure. All it can do is allow you to enter and maintain the data itself.
So before you actually start using MyData you'll need to create one. MyData uses (originally unix formatted) plain text files for that.

Any text editor able to save in plain text will do, and yeah, even programming IDEs should do, although at the moment I wrote this there were no syntax highlighters for MyData.
Since MyData also uses this file to save the actual data in, best is to use a text editor able to detect modifications and reload the file as a result, or to not have any database open while the one you are currently maintaining in MyData is in session.

Now MyData uses blocks or chunks or whatchamacallit to set up the structure and config. Below I'll name those in short. Each will have their own page were I go into the deep of those.
Also note that any line prefixed with a hashtag "#" will be ignored by MyData (which is handy for commenting your database or to 'dummy' some code).

- [SYSTEM]
  - Here you can put up some system variables MyData can use for configuration purposes. 
  - Please note any variable you can define MyData doesn't know will be ignored in the Mono version, and lead to an error in the original BlitzMax version.
  - If you want to export your database to Lua, Python, JSON or any other format MyData may support in the future, this is also the block where you can define your output directories.
- [PAGE]
  - This is part of the structure. You can put multiple field on each page. 
  - Please note your own screen limits. MyData will NOT take that into account and if you put on more fields or stuff than your screen can show, you may get some very funny results.
  - The previous point was one of the reasons to put up a multi-page system, but, I also chose this setup for allowing to keep the database properly organized and viewable.
- [ALLOW]
  - Not present in the initial version of the Mono version of MyData (it is in BlitzMax), but once present it can disable/enable pages/fields under certain conditions
- [RECORDS]
  - This must ALWAYS come last, and you should NEVER add it yourself, nor should you edit any data here when you are not sure of what you are doing. Each time MyData saves its data, it will ignore everything that comes prior to this line and remove everything that comes after it, so it can put in the current data.
  - I guess it goes without saying that adding comments with # in this section is also pretty senseless.

Once you've set up your database's structure, you can start up MyData, load the database file, and see the results, and start entering the actual data.
- You can use the 'save' button to save while working
- When closing MyData, everything will be saved accordingly
- Saving will also trigger all export drivers configured in yoru [SYSTEM] block, updating all stuff accordingly.

And that is the basic flow of how MyData works.
