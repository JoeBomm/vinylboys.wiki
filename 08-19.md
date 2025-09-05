_August 19, 2025_

--
Back from my 3 week vacation with a summary of what I was able to get done here and there while away.

I would find some small chunks of time to work on this project while my partner was getting ready for the day, mid day nap from too much walking or avoiding the heat, waiting at airports, on a plane, etc.

Over the last few weeks I made the pick page display a form to input the theme if there is no active theme but it's the current user's turn. I f it's not the current user's turn it displays the user's whose turn it is to everyone else. Pretty basic, but this required me getting theme data, building a pick order scheme, and some pages.

I really like the pick order scheme, it's just a table with each user in the group, and when they last picked. To find whose turn is next, we just grab the user with the oldest last picked date. This might make it harder to manually adjust order or something in the future, but I'm not concerned about that for now.

So not a ton was done, but the goal was obviously vacation and travel.

Now that I have theme data (still answering some questions on when to load that and how to share that across client and server state) I want to make the pick form submit a pick, and then the theme form submit & start the next theme. After that the bare bones MVP will be finished and I can do some refining and adding, getting auth working and getting my group's historical data in.