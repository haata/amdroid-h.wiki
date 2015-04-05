# **Status Report - June 12th 2010** #

##HaaTa
Didn't get as much coding done as I would have liked, but got done some nonetheless :D. I'll be canceling my phone contract tomorrow :o, because I'm leaving Japan on Wednesday, and don't really need it anymore :P.
I'll probably not have a 3G plan for at least a few months, unless I get something that works well across Canada (and isn't too expensive).
Fear not, I will continue to work on Amdroid as time permits. Still have Wifi to test things out with.

**This Week:**

* SQLite backend :D. Yup finished it. Not really tested yet, but it's been committed for all to see. I'll put together some examples pretty soon. The design should allow for multiple servers to be used, once I get around to spec'ing it. Only made database classes for Artists and Albums. Currently Songs is the only other useful one I could use (but do we really need it?) due to the limitations of the XML API.
* Merged in MTGaps changes changing more of the Song references to Media, and preparing a video playing function.

**Next Week:**

* Move back to Canada :D :,(
* Since I won't have any internet on my long flight to Toronto, I'll probably work on the localplay functionality, so I can do some GUI merging of iix's code (can't really test without a server), and do some SQLite integration now that the backend is done.
* Once I'm back in Canada, I probably won't be checking email as often (no 3G), I'll still check it a bunch of times through out the day, usually. However, it will probably be easier to chat with me (well it'll be more difficult for yokmama :P)


##MTGap

**This Week:**

* Not much. I was busy as I expected.

** Next Week:**

* Once again I'll be busy, but after next week my summer should be open.
* I almost have notifications working, but I'm having issues compiling. 
* I'm going to try my best to get video working, and my TiVo script finally done.

##iix

**This week: **

* Started to improve the base activity. I've mainly created a "AmpacheListView" which is used inside our activities. The class handles the queueing of ampache requests and updating of it's own data. This way I hope the code will be much cleaner. All fetching will now be done in intervals of 100, not only artist, albums and tags. 

**Next Week: **

* Continue the work done previous week. Since I probably won't have time to do more than that I won't write more down this time. Once I am satisfied with the "GUI code" I will start with adding back features again. 


##yokmama


# **Replies/Comments** #