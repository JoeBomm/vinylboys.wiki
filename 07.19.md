_July 19, 2025_

---

There are a lot of moving parts to do CRUD for the main UX. My mock is skipping User, Theme, Group and just going straight to pick. To call the picks for the DB I'll need to know the user, what group their in, and their current theme pick; only after all of that is available can I get the current status of the picks.

My weakness in the front end is going to start showing here. In the first devlog I said I'm a full stack engineer, I do work on the full stack. But I work on a full stack that has well established patterns to understand and follow. That being said, I still mostly work in the back end. Hopefully I don't make too many fumbles here.

I've also never used Next's API stuff outside of the hello world example I made, so this should be a good learning experience.

For now, I'll hardcode the activeUser to skip auth, and plan to load the data required for their experience. This will also allow me to easily switch between users to see the various experiences.


So I got it working, I don't love the organization so I think I'll do some thinking about the API routes next. I defaulted to calling `/api/pick?activeUserId=${userId}` which returns:

```
export interface PickReadModel {
  UserId: number,
  UserName: string,
  HexColor: string,
  PickId: number,
  AlbumName: string,
  Artist: string,
  Year: number,
  SpotifyUrl: string,
  Note: string,
  ThemeName: string
}
```

But I quickly realized I don't need the ThemeName in every pick (obviously) and I'd rather call something like

/user/{userId}/group/{groupId} to get data like the current theme, current pick, etc
then maybe
/group/{groupId}/theme/{themeId}/picks
to get picks

REST is what I'm used to, but I do see value in a smaller project like this by just calling something like
/group/{groupId}/currentTheme

And if I figure out how to tell what the activeUser is on the back end (no jwt or anything yet) I could just call
/currentThemePicks to get the data I want.

I don't think either way is wrong, I think following REST is more modular and scalable for avoiding pitfalls later, but if I keep the scope small it shouldn't _really_ matter.

---

After digging into auth and better understanding what a JWT is and how they work, I think my actual next steps will be to Make a JWT, make a abstract API Client so I can have some common context to get things like UserId from the JWT. Once I get that working I can build the routes I have to better define, but this will provide me the flexibility to not have to pass around the active user.