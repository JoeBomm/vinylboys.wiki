Collection of pages for logging development and decisions

### 2025
- [July 12](Jul-12) 
  - Define project, gather requirements, start defining tech stack
  - ~3hrs
- [July 13](Jul-13)
  - Worked on some user stories and thought more about the requirements
  - ~1hr
- [July 14](Jul-14)
  - Researched vercel, serverless, outstanding questions from July 12 post. Decided on a tech stack (Keeping it simple with Next.js and Sqlite, not going serverless)
  - ~1hr
- [July 15](Jul-15)
  - Set up the Next.js app, added a sql-lite db, served hello, world! from the db
  - 1.5hrs
- [July 16](Jul-16)
  - started basic UI for `PickCard`, learned a bit about appRouter
  - 0.75hrs
- [July 17](Jul-17)
  - Mostly worked on styling the card, set up a very basic zero state for the active user & non active user.
  - 1hr
- [July 18](Jul-18)
  - Built out a basic schema & seeded the data all in [DBeaver](https://dbeaver.io/)
  - 1.5hr
- [July 19](Jul-19)
  - Set up an endpoint to read actual data from the DB, hooked it up to the front end. Made a bit of a mess with my interfaces/props but I'll organize that after I get a proper API client class to inherit from. Need to define some routes and start using a JWT. Did some research about JWTs and understand them way better now. Very cool
  - 3.5hrs
- [July 20](Jul-20)
  - Made sign & verify Jwt functions using jose. Unit tested with vitetest
  - 3hrs