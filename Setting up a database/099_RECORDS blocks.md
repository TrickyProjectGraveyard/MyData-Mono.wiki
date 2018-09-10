# [RECORDS] block

I will not go into the deep of this block as this is where MyData will do its magic. Here MyData will save all the data and retrieve it.
Now while loading MyData will not care at all whether or not this block comes last, when saving, it will be handy if it's last to prevent damage, although MyData will try to save everything outside of a RECORDS block, best is to keep it last to keep the chances for damages minimal.

Basically all variables are stored like this:
~~~
name=Jeroen
yearofbirth=1975
gender=male
~~~
If you keep up this format you can edit these fields yourself, no problem.

NOTE! Although you can put comments into RECORDS blocks, doing so is useless, as every time you save MyData creates this block anew.

If missing MyData will just assume there is no data available in the database yet, and start with an empty base allowing you to create your first record.
If all other blocks are present, best is just to start MyData with it, and get on the roll.
