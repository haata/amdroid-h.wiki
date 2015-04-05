# **Status Report - June 5th 2010** #

##HaaTa
Interesting things happened this week, for my own sanity, I won't mention the worst of them.

New Ampache client for Android, Lullaby. I had no idea this was being developed, so it caught me by suprise, sorta. Amdroid development was stalled for so long, that it should've been expected.
I really like the MediaPlayer object used, so I've integrated it already in Amdroid :D. I also like the Album art handlers, but I'll wait for a little bit before integrating them into Amdroid.
Only 9 days left of my cycling trip to Fukuoka. After that, I'll be stupid busy for at least 3-4 days (days are planned to the half hour...). Though the long flight from Japan to Toronto should give me lots of time to code (I just won't have internet access :P).

**This Week:**

* Code, lots of code :D
* Wrote a new Video object, that derives from a new object called Media (with is the super class of Song). This should clear up any playlist issues for Song and Video. I tweaked the Song object a bit too (e.g.  added the time property)
* Wrote a new Playlist object that separates some of the mess out of Amdroid. It contains ALL of the logic required to retrieve Next/Prev songs (Random and Loop are integrated into the class). Once we figure out the playlist management details (saving multiple playlists) then I'll extend it some more.
* Integrated the Player object from Lullaby into Amdroid. The code itself just looks better, and is well organized (mostly), which is lightyears ahead of what was in Amdroid before :P. Should buffer a little bit better (not much though).
* Wrote a bunch of API stuff for song buffering. My new plan is to have a variety of buffer styles available to the user depending on their choice. The ring buffer is probably the fastest, and most memory efficient. For simplicity in getting the whole thing working I'll probably start with a file buffer (saved to the SD card or something).

**Next Week:**

* Maybe work on the buffering
* Integrate the global media player from iix's branch (I broke the current one, and don't want to fix the mess/garbage :P)
* Start to look at integrating SQLite list caching
* More backend cleanup work (I want it sparkly clean :D), this way adding GUI features, isn't such a pain
* If it isn't difficult, integrate MTGap's media player controls into the Lullaby Player object


##MTGap

**This Week:**

* Worked some more on the video playback with the new Player code from Lullaby.

**Next Week:**

* I'll be off from school, but I'm expecting that I'll be busy.

##iix

**This Week:**

* Haven't been making any real progress. Started looking into some serious cleaning of the new code I've added but did not find the strength to actually make the needed changes :-). I'm not happy with the way I've implemented the BaseActivity and the some of the xml layouts. 

**Next Week:**

* Same as last week (if I find time ofcourse), with one addition (the last bullet):

* Put variables for shuffle, repeat and album art in our “SharedPreferences” so we will remember the settings even if amdroid is “completely” killed.
* Put the currently playing song information back in in a textview in our sliding drawer. 
* Start looking into landscape layouts if time is given.
* Add a textview right below the "tabs" to display where in the structure we are at. It will also host a small spinning progressbar to display that we are "working". 



##yokmama
Though this is a personal matter.
My company is established in the middle of this month. 
It followed a procedure for the law this week. 
Next week's too.
There was work to be going to write the book on the android by September it and this year and the document creation for that was done. 
Anyway, the android is interesting now. :)

**This Week:**
  * I grappled it with Gitorious.Mr. Jacob helps immediately before giving up.
  * Because the amount is a little, it reserves it though string.xml that existed in the current source code was translated. 

**Next Week:**
* commit translated string.xml.
* Fix some bugs.


# **Replies/Comments** #

##iix

haata: I think we might have done some double work as I also have been messing with the playlist object. I have put all GUI (for the new sliding drawer) into static media and all logic regarding how to change songs into GlobalMediaPlayerControl. I did also put logic there from the old playlistActivity class since that made the most sense. Also I do initialize the GlobalMediaPlayerClass inside our amdroid class as a static variable so all our activities can access the "changing" logic. I think I briefly mentioned this in the last status update, but I fear I wan't very specific.

I haven't pushed the code for those changes but I will do that. Also since I'm quite slow in my progress now maybe it would be good to start lifting in some of the GUI code (if we chose to go for the track I've gone) into your repo? I'm not sure if I would ever consider it to be good enough to be merged otherwise ;-). 

##HaaTa
iix: Yeah, there's probably been some duplicate work. My goal was to split off the playlist from the GUI. The code is good, and I'm happy with the result (it's easily extendable too).
I'm going to start integrating the GlobalMediaPlayerControl, as it seems pretty stable.