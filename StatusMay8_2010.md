# Status Report - May 8th 2010 #

##HaaTa
I'm always busy it seems, even on holidays...oh well got some stuff organized.

**This Week:**

* We had a big overview on iix's proposal for the UI
* Organized the wiki (a lot)
* Finished the [caching report](http://gitorious.org/amdroid-h/pages/FeatureCaching) (finally...it's really big)
* Answered some questions

**Next Week:**

* I'm going to be really busy these next two weeks, so I don't know if I'll be able to get to any coding
* I can squeeze research like SQLite no problem
* Write some more wiki's, like a git usage guide for the project
* Maybe some more details on building Amdroid-h (I really only do dev in Linux, so anyone else willing to write a guide on their own platform?)
* As always, read my emails, I try to respond quickly

We really need a coding standards guide...but I really don't want to write one atm. So just try and keep the coding styles consistent. If need be, I'll fix it up during the merging.
Maybe, maybe set up an IRC channel. Once I get back to Canada in June/July chatting should get a lot easier :P.


**Note:** You can use HTML tags here so things like images are good. If you need a place to store the images, just use the amdroid-h-bin repo, or whatever. Look at last week's report for more details.
Also feel free to create wiki pages as needed (to create one, just go to to a wiki page that doesn't exist). 


##MTGap

**This Week**

* Worked on media buttons (Almost Done)

**Next Week**

* Finish media buttons
* Fix issues with media buttons and notifications
* Look into resolving issue with the seekbar and timer (iix noted this below) 
* Got sidetracked and I'm now attempting to pull tv shows off of my TiVo DVR into ampache from a nice interface 
* Possibly start video support for amdroid, so I can actually watch the shows from my dvr (Opinions?) 

I'm a little busy again this week, and won't be available at all next week, so I don't have much time for anything at all. I started working on interface for ampache to connect with my TiVo using cURL, and so far the results aren't that great as I'm having trouble with the authentication to connect to it. I plan on fixing up the media buttons and devising a new way to control the notifications and will hopefully commit those this weekend. 


##iix

**This Week**

 ** Continue with the development of the new GUI and the basic features **

 * Create browsing music part (Almost Done)
 * Create global music control (sliding drawer) (Almost Done)
 * Currently playing

 ** Try to at least create a skeleton for the rest of the gui **

 * Songsearch 
 * Playlists
 * Dash


I will leave the dash for now and instead work on getting the basic features working in the new GUI. That way everyone can join in on adding new features as soon as they feel like it. 

So far I have noticed two oddities: 

1. If pressing pause and then play again the seekbar and the time stops updating. (From a quick test this seem to have been the same way in the old GUI as well). 
2. The "setTextFilterEnabled" for listview with an ArrayAdapter does not work very well with Adapters beeing dynamically updated. When filtering with an array adapter a copy of the actual data is made for filtering on and then displayed. The copy seems to be cached in some way and I have not found a good way to clear it when updating the real data. It might be that we need to create a custom filter. (This is broken by me, the new GUI, since we no longer spawn a new activity when browsing for music). 


# Replies/Comments #

##iix

Haata I agree that we would need some coding standards. At least so we can setup our formatters to autoformat in the same way :-) .


##MTGap

iix, I've noticed that seekbar issue before and plan on investigating the problem and hopefully resolving it while working on changing the way I control notifications and the play/pause for media buttons. Coding standards would be nice, since I really have very little idea what I'm doing with java and most of it is just guessing on my part :)  .


##HaaTa

Ok, Coding Standards looks like a pretty universal request. I'll start building a document then, maybe even this week if I can allocate some time.
I'll use my preferred coding standard as a base, then we can discuss from there on various things. This can be a touchy topic for some people (e.g. me and space tabs), but I'm going to do it by whoever has the best argument, not the loudest voice. Though I'm sure it won't get to that :P.
Also, if your editor supports auto-formatting options (e.g. // ex:tabstop=4 shiftwidth=4 expandtab:) we can setup all documents with them so you don't have to mess with your global syntax settings. Most editors support this sort've thing, so let me know what you're using (I use vim).

MTGap, the video thing sounds neat. It's related to ampache so yeah, go for it. For best results you'll probably want to link into the caching work (ring buffer) I'm going to be doing. It should clear up a lot of problems, but it's going to take some planning (and lots of testing), so don't rely on it for video to work with amdroid. You can imagine the ring buffer as a layer sitting over top of the Media Player object, that you can choose to use or not (with some additional controls).