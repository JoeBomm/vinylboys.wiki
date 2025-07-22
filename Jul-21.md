_July 21, 2025_

---

Okay forget what I said about an BaseApiClient. I learned a lot about cookies today. NextRequest has some cookie capabilities built in. I made a simple login endpoint that has a hard coded jwt payload with a known userId, signs the jwt and sets a httpOnly cookie with 'auth_token' set to the token.

I then have some helper functions to make getting the userId from the jwt easy and DRY. `getUserFromRequest` gets the authToken from the cookie, verifies it and returns the payload. `withUser()` is a wrapper that takes a handler, and passes the jwt payload and request to the handler.

User Context is now in my requests! Next up is planning some of the routes I need and to clean up some of the mess I made the other day!