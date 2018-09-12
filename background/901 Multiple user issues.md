# Multiple users issues

MyData has NEVER been set up to be used by multiple users in one go, and I strongly recommend against it!!
Since MyData uses text based files for its own management and exports to textbased platforms (although binary based platforms are possible, strictly speaking), version managers like SVN and GIT should take them fine, that's not the issue, but...

MyData won't pick it up when MyData files are being modified by others while you work on them, and that can lead to rather "funny" issues when multiple persons work on MyData on the same database at the same time, so that's why I recommend against it. 
It is basically fine to have two users manage two database files at the same time, but keep in mind that one file can add the records of one database to another, and if you used this functionality, then this can also be an issue.

MyData was set up as a one-person tool after all, so if you plan to use it in a project with multiple coders, it's probably a good idea to have only one person manage MyData and if it's needed to have multiple persons for this job, to have good maintenance rules to prevent issues.
MyData is a primitive tool, and it was meant to be primitive... This is one of the cons this tool brings you should be aware of.
