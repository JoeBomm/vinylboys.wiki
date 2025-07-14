_July 14, 2025_

---

In the [initial devlog](Jul-12) I had outlined an idea for what tech stack I might use. 

Since vercel is serverless, I would not be able to use Sqlite since the storage on serverless applications is ephemeral (no persistent storage). My current comparison is go full serveless, use a hosted DB, take a lot of the setup of CICD out of the equation, or self host something with a sqlite db. As the project is pretty simple and would be surprised if I had to scale it, I think I'll not go down the serverless route at this time.

I had mentioned given my familiarity with dotnet I was leaning toward that for the back end, but I think this will be a good opportunity to learn some of what next.js offers for full stack capabilities while keeping the project less complex.

## Techstack
- Next.JS front & back end
- Sqlite DB
- Deployment: TBD.


My next steps are to get a containerized hello world set up with the stack (Next serving a record called from the DB). I am a little concerned that I'm under thinking auth, but I have time before I need to figure that out.
