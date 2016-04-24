There are multiple methods that poe.trade uses to detect that a user is online.  If any of the following are true you do not need to depend on Acquisition's 'Auto-Online' feature:

1. Your character is on the ladder for the specific league you're playing
1. You have at least one premium stash tab set to 'public'
   * There is a private GGG api to detect online status of users for this case

If neither of those are true then you need to set up 'Auto-Online' in Acquisition.

There is already an existing reddit thread that goes into the details of how to use this feature in Acquisition and I won't repeat the information here:
   * https://www.reddit.com/r/pathofexile/comments/3xyrx1/guide_trading_with_acquisition_if_youre_not_on/

One thing to note however - Acquisition will look for a running POE process and will *NOT* mark you as online if it is actively running. 