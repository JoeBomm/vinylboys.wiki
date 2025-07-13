_July 13, 2025_

--- 

Picking up where I left off yesterday, we want to define the MVPs functional and Technical requirements so that they are actionable.

I like user stories, I think they convey a lot of information and help to solidify a feature. While I don't plan on following any specific software development methodologies, I DO want the requirements defined enough such that they COULD be stories a dev could pick up and work on. This helps me avoid pitfalls, drafting the idea first and thinking about how the application comes together, how the data might be served and stored, what APIs I might need to use, etc. (I might end up using github's issues or projects to keep things organized which would end up being kanban like)

This project is kind of cheating if we're thinking about going from idea to product, since my friends have been doing vinyl boys for 4 seasons using a google sheet, that sheet IS the MVP. This helps a TON and I'll start with defining the requirements to have the equivalent of the sheet. Since this is not a very complex application & there already is a sheets MVP, I won't define all of the requirements. This is just a toy project, but I'll work out some of the main flows so I can reference them.

# User Stories

### User submits an album

> As a user, I would like to submit an album that matches the current theme. Optionally, I would like to add a note to my album pick. I cannot submit an album if it's already been picked in my group. I want to submit my album using a form that allows me to search albums by name, the search should return matching album names and if there are more than 1, I should be able to page through the results and select my pick. After I've made my pick, I should not be able to edit it.

This is the most basic flow of vinyl boys, but there are a lot of details that this brings up that have not yet been defined. How are we saving users? is there authentication? How are we saving the albums the user picked? How do we later use the data from the album picks to create cool metrics and reports (not at all in this user story, but it gets the brain working!) I'll try to not get distracted on the extra details the stories don't specifically bring up, but as I see details, I'll draft user stories and flesh this document out. I will not keep track of the drafting stages for this post as it will be a mess and not usable. I just wanted to note my thought process here.

### Viewing the picks for the theme

> As a user, I should have a way to view my current theme, and album picks my group has made. I should also be able to view global/historical picks for my theme, but not until after my album has been submitted. For each pick I expect to see: the user name, the artist, album, year, a link to the album on spotify, and the user's notes.

### Viewing history

> As a user I should be able to view my group's picking history, I expect to see my group's themes sorted chronologically. I want to each member's pick with their notes.

> As a user I should be able to view my pick history, I expect to see my picks sorted chronologically 


### Users should have accounts

> As a user I expect to be able to return to the website and be able to access my information such as group, picks, settings. 

I really like the way the 1001 album generator does this, very simple and seamless like when2meet.com, but very low security, exposes to griefers. Maybe make an optional recovery email like generals.io? If you don't submit your email to recover your account you're exposing yourself to risk, but leave it up to the user? I am hesitant to do full blown user accounts and authentication but logging in doesn't cause much friction if the site remembers you.


One outstanding question I have is about theme submission. When a new group uses the site, we expect the site to serve them themes we have already created. Since my group has obviously already done the themes we created, we need a way to submit new themes for the regular cadence. The original description Tom provided had `MVP can pull from our list of themes` to me, this made most sense as we just provide them a theme without user interaction. But I am thinking about IF a group ran out of themes (or somehow gained the ability to submit their own themes) does now giving the members the responsibility of picking a theme in a round robin fashion cause friction? The experience goes from "Here is your theme, submit albums" for weeks and weeks to "it's your turn to pick a theme!" These are two very different experiences.  I think the best solution is to start off the bat with "It's your turn to pick a theme!" and the users can select from a set of the theme bank.

Part of the fun IS coming up with themes, and maybe users won't like having to pick from our themes, but we won't get as much COOL DATA if there are new themes being submitted all of the time. This isn't as important for MVP, but something to think about.

### Picking a theme

> As a user who's turn it is to pick a theme, I would like a way to select a site provided theme. If I've run out of themes to pick, or I have gained the ability (donation paywall?) to submit themes, I would like to input my new theme to pick. 


## Important requirements not storied because they're simple and I'm getting bored of making stories today
- Groups
  - Creation
    - Name
    - Setting Theme Cadence
  - Inviting members
  - Taking a break/pause (Seasons? Should season length be configurable? one of the best parts of seasons is having many greatest hits playlists instead of one large one
- Badass reports
  - Important to think about, can be thought more about when the basic flow is created. 
- Cool things discovered on 1001AlbumsGenerator
  - Notifications  - Modifying Theme Cadence
  - Links to many streaming services (We don't NEED to be locked on spotify if we're not relying on simple google sheet sharing)
  - Wikipedia info for album + Album covers
  - Stats and summaries
