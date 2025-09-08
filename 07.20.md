_July 20, 2025_

___


Having done some reading yesterday about JWT, and thinking I want some sort of User Context in my API, my next goals are to make some sort of Api Client class so the site/session has the context of the active user "for free". I want to represent some sort of pseudo-auth*

So I need a [mechanism to make a JWT](https://www.npmjs.com/package/jose), define my header/etc, and get an api base class started. 

_*planning on hardcoding the JWT header until I get auth completely set up. I'll obviously get auth set up before I deploy the first version, but for testing agility I'll hold off on auth_

We'll see how far I get today! I'm expecting this to chew into the week but we'll see! I'm heading to Europe on Friday; due to that trip and a wedding after, my consistency on this project will drop for a few weeks.

So I got signing and verifying a jwt working, definitely leaned on ChatGPT more than I wanted for this. The jose docs were not very clear to me.  I also set up a unit test to test the JWT utilities, tried setting up jest but kept running into road blocks, got unblocked by just using vitetest instead. 


Next up is creating a BaseApiClient