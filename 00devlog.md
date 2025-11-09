Collection of pages for logging development and decisions

### 2025
#### [July 12](07.12) 
- Define project, gather requirements, start defining tech stack
- ~3hrs
#### [July 13](07.13)
- Worked on some user stories and thought more about the requirements
- ~1hr
#### [July 14](07.14)
- Researched vercel, serverless, outstanding questions from July 12 post. Decided on a tech stack (Keeping it simple with Next.js and Sqlite, not going serverless)
- ~1hr
#### [July 15](07.15)
- Set up the Next.js app, added a sql-lite db, served hello, world! from the db
- 1.5hrs
#### [July 16](07.16)
- started basic UI for `PickCard`, learned a bit about appRouter
- 0.75hrs
#### [July 17](07.17)
- Mostly worked on styling the card, set up a very basic zero state for the active user & non active user.
- 1hr
#### [July 18](07.18)
- Built out a basic schema & seeded the data all in [DBeaver](https://dbeaver.io/)
- 1.5hr
#### [July 19](07.19)
- Set up an endpoint to read actual data from the DB, hooked it up to the front end. Made a bit of a mess with my interfaces/props but I'll organize that after I get a proper API client class to inherit from. Need to define some routes and start using a JWT. Did some research about JWTs and understand them way better now. Very cool
- 3.5hrs
#### [July 20](07.20)
- Made sign & verify Jwt functions using jose. Unit tested with vitetest
- 3hrs
#### [July 21](07.21)
- Make simple login that sets auth_token, make wrapper to pass user info to handlers, update pick route to use new pattern
- 2hrs
#### [July 22](07.22)
- Move login to it's own SSR page, refactor Home to SSR, in the middle of refactoring picks to use SSR
- 2hrs
#### [July 24](07.24)
- Refactor picks to SSR, set up project on laptop and wrestle dependencies (should have spent that hour containerizing)
- 2.5hrs
#### [July 28](07.28)
- Live from Paris: Make reusable buttons, Start working on input form
- Make reusable buttons, Start working on input form
- 1.5hrs
#### [August 19](08.19)
- Back home, a recap of what was done so far. Didn't get a ton done, was busy traveling
- Load theme data to use
- ??? hrs
#### [September 5](09.05)
- Getting back into a groove
- Pick & Theme submission is working, nothing wild. Using cookies to store non sensitive data is pretty cool.
- ~6 hrs this week, don't remember how much if any since last post.
#### [September 7](09.07)
- Got auth working with Auth.js! was pushing off auth for a while, and now I wish I started with it! I rolled a lot of the important parts of my auth before finally biting the bullet and researching auth. In the middle of ripping out some of the stuff I wrote I considered just rolling forward with writing my own as this is a silly hobby project, but oh well. The simple JWT stuff lives in the git history.
- Probably left some messes when moving from my jwt stuff to Auth.js, will clean up classes as I go. I think jwt was one of my only unit tests so far and it's gone :grimacing: 
- ~8hrs between yesterday and today
#### [September 16](09.16)
- Account creation & redirect is done. I also added a header and am moving the login logout features to a profile button that displays a popover. I added a todo.md to track what needs to be done in the current feature branch and future branches as things come up.
- ~6 hrs over the past week
#### [September 27](09.27)
- added a todo to track features as branches, finished and merged in `create-account-and-login` 
- ~3 hrs since last update
#### [November 8](11.08)
- Group management is done (aside from editing details), users can create a group, join a group, invite others to groups with link or a uuid that expires after an hour 
- ~15 hrs since last update