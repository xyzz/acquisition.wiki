If you are having a problem with aquisition there are some general steps you can take to resolve a number of common issues.  If you try all these things and are still having problems please read ['Filing a bug'](Filing-a-bug) on how to write a good problem report.

# Search for existing problem reports that are similar to yours
It's fairly likely that someone else has had a similar problem as yours.  There may be 'open' or 'closed' threads that are applicable to your problem.  Go to the [issues](https://github.com/xyzz/acquisition/issues) page and inspect the search box next to the 'Filters' drop down.  You'll notice by default that there are two active filters:
* is:issue 
* is:open 

What you want to do is search for issues related to your own.  It's possible that 'closed' issues address your problem so remove the 'is:open' filter and then add search terms related to your problem (likely you got an error message so put in a few key words from the error message).

You should then have a list of 'open' and 'closed' issues related to your problem.  Look through these threads and see if you can solve your problem based on the information from these other threads.

# Pending Character Renames

If you have any in-game pending character renames that can cause acquisition problems so please complete the rename process.

# Clear your aquisition preferences
There are a number of possible issues that could be related to a corrupted aquisition database.  If you can afford to 'lose' your pricing information and you're prepared to re-setup aquisition there is a reasonbly good chance this might fix your problem.

Acquisition preferences are stored in %localappdata%\acquisition

You can start a 'cmd' shell and run 'cd %localappdata%\acquisition' to get there and find the full path.  To reset simply delete or rename this directory.  If you want to only reset db information for one league see [#276](https://github.com/xyzz/acquisition/issues/276).
