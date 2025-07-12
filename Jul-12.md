_July 12, 2025_

This first dev log is going to be a bit longer. Below I'll be describing the project, gathering requirements, distilling them into more actionable requirements, talking about the tech stack, and making a plan to get everything going.

--- 

# Introduction 
My friends have a group chat called "Vinyl Boys" where we submit albums for everyone to listen to that fit a theme.

Every 2 weeks a different member selects a theme, each member has 2 weeks to submit an album that fits that theme, and we post our pick (as a spotify album link) in a google sheet & pick 1 or 2 songs from the album of your choice for our "Vinyl Boys Greatest Hits Season X" playlist (but I am very behind on picking my hits. Sorry Tom)

Inspired by https://1001albumsgenerator.com we would like a website where we can do this, instead of manually maintaining a sheet. One of the goals would be to be able to get cool data and insights over time. 

The group was having a conversation about the data of VinylBoys collected from 4 seasons of 5-7 boys picking albums, it will be nice for when we have our website. I am a full stack engineer, a few days before I was thinking about making a site for vinyl boys so I volunteered.

## Purpose
Tom sent a great start for product requirements and I thought this would be a fun project to go from an outline of an idea to a full stack project.

## Requirements

### Gathering Requirements
I'm going to develop this site using the following prompt as product requirements from my friend Tom.

> I imagine VinylBoys2.Men operating a like the 1001 albums site. Start a group, it serves you up a new theme at the start of your chosen cadence (1 week, 2 weeks whatever), MVP can pull from our list of themes. Users in the group submit their albums and the other users in their group see em. Maybe they can rate / review them? And it all records to a back end where it can generate badass reports. If you get through all the pre-made themes  you get to submit your own theme and then your group can keep doing user-submitted themes

I am going to try to distill these and other requirements into functional features. It's going to be a bit of an info dump as I will also use this is a working scratch pad. I don't want to make the process look pretty and clean, my goal is to document what this process really looks like.

![Test](https://github.com/user-attachments/assets/db2e8ebb-ca61-4e5a-90f9-6eec79f5577c)
*This will be the inspiration for the MVPs primary UX experience*

Functional requirements from the current vinyl boys google sheet, this is the core of vinyl boys. Very simple

- Seasons
  - We do Vinyl boys in seasons. It seems to be mostly be a way to take a break. 
- Greatest hits link
- Week Card
  - Week #
  - Week start date
  - Theme Name
  - Pickin' boy
- Pick Card
  - User's name
  - Artist
  - Album
  - Year
  - Spotify Link
  - Notes on their pick

We have impromptu discussions in our group chat, sometimes submit other albums or songs that we didn't pick in the chat, will post other non related music there, etc. I think I'll leave the group chat up to the users, no one wants another place to check chats.  Maybe post MVP could have some sort of group feed/forum style thing so people can just share music and ideas in their group?

Using Tom's description I'm going to make some functional requirements. I'll label some as Post MVP if they don't feel necessary to get the project started

- Start a group
  - Users can create and share a group, users can join a group shared with them, 
  - Post MVP: users can leave a group, users can votekick inactive members
- it serves you up a new theme at the start of your chosen cadence (1 week, 2 weeks whatever)
  - Site delivers them to your group on a time interval. Configurable Time Interval. Available intervals to start (1 week, 2 weeks)
- MVP can pull from our list of themes
  - Site stores list of themes, we can prepopulate with our historic vinylBoys themes
- Users in the group submit their albums
  - Users have ability to submit album, submissions are restricted to 1 album per user per theme
- the other users in their group see em
  - User can see the albums other members in their group have picked
- Maybe they can rate / review them?
  - Users have the ability to rate and review each album pick
  - Users can rate the theme (would be cool to see what themes everyone's favorites are)
- And it all records to a back end where it can generate badass reports
  - Users Submissions are stored in a DB
  - Site can display stats and reports of User/Group/Global metrics for picks and themes
- If you get through all the pre-made themes  you get to submit your own theme and then your group can keep doing user-submitted themes
  - Users have the ability to submit themes, locked behind group finishing pre-made themes

As I've not used the 1001 albums generator myself, I'm going to explore the website to get an idea of it's features to see if there is anything cool we'd like to have on vinyl boys

- https://1001albumsgenerator.com features
  - Very easy to make a user (need to remember your URL)
  - Submit your email for notifications
  - Ability to skip weekends
  - Provides a daily album from the 1001 list
  - Provides links (configurable) to various streaming services
  - Displays album info and link to wikipedia
  - Links to Reviews of album
    - Review page summarizes album, links to wiki, aggregates data (rating, vote count, genres and keywords (keywords seem to come from reviews)
    - Shows user reviews, sortable by Top (ratings from other users) and Date
    - View the author of a review (Author page)
      - Shows lots of data from the user's ratings over time. Albums Rated, Average Rating, Favorite Decade, Done Position(?), Favorite Album, Favorite Genres, Worst Genres, Favorite Artists, Controversial Artists, a list (with album images) of "highest rated albums" which appears to be all albums sorted by rank, lowest rated albums (same but opposite), a short list of most popular reviews, and a button to expand to ALL ratings the user ever submitted
  - Allows user to submit a review
  - Social Platform Sharing links to the album
  - Notification Bell
  - Hamburger menu nav
    - History
      - Shows your groups history in a table
      - #,Album,Artist,Rating,GlobalRating
    - Global Stats
      - displays stats like Votes, Average Rating, Active Projects Active Groups
      - tables (highest and lowest rated albums w/ about 20 rows)
      - Album,Artist,Rating,Votes
      - More Stats Button
        - Decade Stats (displays ratings grouped by decade of album
        - origin stats (displays ratings grouped by origin of reviewer, US, UK, Other)
        - Genre stats (displays ratings grouped by genre)
      - Review Stats button (brings to page of reviews with links to 10 most popular authors)
      - Subgenre stats (gets genres from spotify shows the average rating)
      - Controversial stats (goes to page that displays albums with most divided opinions and their stats
      - Hall of fame (page of groups that have finished the 1001 list and some of their stats
    - Info Page
      - looks like info and settings, basic description, ability to take a break, page to create/join group (also very easy), donations, settings, can enable rating editing for a window of time, they offer an API for GETs to make your own UI, community & contact links
    - Summary
      - summarizes your stats
      - sharable, since your username you created the account with is your link, you don't want to share this. This page generates a unique id to share so people can't mess up your account
    - Contribute link
      - navs to info donations area 


While making a coffee I had some thoughts, while vinyl boys is meant to be used as a group, you can play on your own. You don't get to know people are listening to your album, but using historic data, maybe you could follow users, or just see what others have picked for the theme you're on.

Our group has a list of rules called the "Vinyl Boylaws" maybe a group can have a page where they put their rules and expectations for participation


## Planned Tech Stack
To keep this simple I think I'll make the stack similar to my work stack
- dotnet backend
  - This is what I use at work, my gut reaction for this project is I know it so it will be easier, but I do get the feeling that dotnet is overkill & heavier. Maybe that's just because I work on a B2B enterprise high scale SAAS project. I know dotnet is robust enough to handle that well, but is it nimble enough to get up and running on a light weight project? That said, I've not built a dotnet backend from the ground up, so this could be a good learning experience to get better at the tool I use daily.
  - Alternatives to consider
    - python
    - node
    - Next has some backend capabilities, this project is not very complex.
    -
- React front end
  - probably will use Next.js, not necessarily for the server side rendering enhancements, but because create-react-app is deprecated(?) and setting up a next project is easy (I said I'm full stack, but most of my day is spent on the back end. Since I am familiar with react this will be easiest to get going quicker)
- SQL DB
  - I use SQL Server at work, I read [this article](https://dev.to/shayy/everyone-is-wrong-about-sqlite-4gjf) about SQLite and will evaluate that as an option (as a hobby project this sounds promising), otherwise I think I'll look into using SQLServer and PostgreSQL
- Deployment
  - If I use Next.JS I might just go with Vercel, they have a free forever hobby tier which should be more than plenty, but I'll spend a little time exploring options. Goals here are FREE and easy. I want CI/CD, a dev env for testing changes would be cool, but for how small I plan on this project being maybe just having DB backups is good enough
  - This seems like a good project to dig deeper into docker. I've used it a little at home but I've not deployed any projects using containers. We use docker for some things at work, but this is a good opportunity to jump in. I've seen the advice along the lines of "use the tech stack you know, but swap one piece for something you don't know" I've owned deployments at work, but actually setting up all of the infrastructure from scratch is not an opportunity that comes along often. Between that and Docker I think I'll have some good learnings from this project.

## Next Steps
- Flesh out the MVP
  - Turn the requirements gathered into better defined Functional & Technical Requirements
  - Start to plan
    - Data Schema
    - API Routes Needed
- Solidify Tech Stack
  - Don't want to get hung up on choosing things, will give preference to just getting moving on what I can. But I would like to explore easy lightweight options for smooth simple deploys
