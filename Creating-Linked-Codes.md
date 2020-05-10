# DC Code Links
This feature has made possible due to the requests of server owners, mainly made for events/giveaways.
You are able to link your created code to an action.

To put it simply, whenever this code is redeemed, an action will be automatically executed towards the player. 

### Creating a link

Follow these steps:
1. Create your code with **/dc createcode** or **/dc createcodefor**
2. Now simply link your created code with /dc link set <Your code> <Action>


Example:

I have an action called
diamond_rain:
- "give %player% diamond 64"

1. /dc createcode HBD2020 5
2. /dc link set HBD2020 diamond_rain

And that's it!