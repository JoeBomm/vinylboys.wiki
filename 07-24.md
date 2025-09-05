_July 24, 2022_

---

Pretty busy getting ready for Europe so wasn't able to work on this yesterday.

Today I finished refactoring picks to SSR, that was pretty enjoyable. Then I tried getting the project working on my laptop. That sucked. Took me about an hour of trying to find a silent failure, logs all over, etc. I think it ended up being something with my dependencies (go figure) My desktop was on an older version of node than my laptop, downgraded to the same version and clean installed the deps. Should have checked that first

Now that picks is refactored to SSR and we have a login button, I need to start thinking about the rest of the experience. since SSR has direct Db access, I don't really need to think of my routes, just the slices/experiences i want to define. I want to add a timestamp to picks and groupThemes for fun data in the long run. I think I'll work on adding a pick next. Integrating with the spotifyApi would be cool but I think I'll save that for a little later. I expect to be doing a lot of offline work coming up, so I don't want to start working with external dependencies/having to mock offline data/etc