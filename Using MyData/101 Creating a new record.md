# Creating a new record


Well I guess this explains itself, just click the "new record" button, and the system will ask you to give the record a name. Please note, MyData works in names and not in ID numbers. I chose this approach, because MyData was originally only set up to handle the data of my own games, and I simply can't remember numbers, and since Lua has a very nice table system anyway, I didn't need to, plus when exporting record by record, names were also handier than numbers.

A few notes about record names:
- All record names will be converted to uppercase. This was also to prevent any errors in case senstive systems, it's just easy to remember that everything is in upper case.
- MyData record names may only contain letters, numbers and underscores. Any other kind of character will cause MyData to reject the name and throw an error.
- And when I say letters I only mean roman letters without umlauts or accent marks. The c-cedille is also not taken.

Once you entered the name, just press the "Go for it" button, and the record will be created, if there's any default data known, it will be automatically put in the respective records.


