Honestly I don't really have a proper description of what I'm trying to do here, and I could throw so many fancy words at you, but let's settle for _"A specialised file format for defining functional tree structures"_ even though that's still just a bit fancy.

###### What's it do?

The point of this file format is to be able to define a user's journey through a kind of medium, and the idea came from dialog within video games, specifically text adventures or, I don't know, _Skyrim_.

When talking to NPCs in games, there'll be a specific tree structure of dialog the user can navigate. Sometimes when you click on certain options, _things happen!_ **Magical things, wow!** I want to be able to extract that information and only **loosely** tie it to the codebase that reads it by letting the files define what the program should do, but not _how_ it should do those things. I have an idea of how to do this but that might change, so **we'll see**.

###### How do I use it?

A text editor. We're gonna use `.choice` and `.tree` files because why not. Oh and an interpreter that [isn't even written yet](https://github.com/dakodabutnot/java-choice).

###### Why can't you just use _BETTER THING_? Stop trying to reinvent the wheel. Are you aware _BETTER THING_ exists? This is useless; you clearly don't have a very good insight into the state of the industry, yada yada yada.

Because I wanted to make my own thing for reasons and because it's a learning experience and if everyone had _just used_ what's already out there we wouldn't have languages pouring out of the Internet's proverbial earholes.

_No but seriously, if there's a better thing let me know so I can ~~copy it~~ ascertain valuable information regarding their implementation._