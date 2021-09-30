# How I got the data from Steam's public API.

Steam's public API is the heart of my website as it stands. The premise of the website revolves around it, so I had to buckle down and figure out how everything works. Through trial and error, I was able to fetch over 11,000 games to my website with affiliated screenshots, tags, categories, etc. This was all done on another application I made to automate the process.

## Technologies used:

- Steam API (shocker!)
- Node.js
- File system
- Fetch

## Initial call:

The way the Steam API is structured, is that one of the API routes returns two things for every game on the store: a gameId and the name of the game itself. The only important one for me was the gameId, as once I have access to that, I had access to the game's name, screenshots, tags, age restrictions, categories, etc.

This was a simple GET request, ```GET https://api.steampowered.com/ISteamApps/GetAppList/v2/```.


I saved this data to a JSON file, so I can parse through it in JS and recursively call the next API route. 


## Primary API fetch:

This is how I got the game information as a whole. Since Steam limits users to roughly 50-60 calls a minute, I had to set a timer for each call:

![timer](https://i.imgur.com/7e1vxB4.png)

This made the data fetching a lot easier, as it wouldn't trigger the automated system to stop me getting information.(most of the time)

Next was the important fetch, where I was actually grabbing game information from the API

![important fetch](https://i.imgur.com/R9Ss2rT.png) 

Filesystem was extremely useful here for multiple reasons, it allowed me to:

- write to a file in real time, so if my VSC crashes, I wouldn't lose the information
- Track the index of the massive 400,000 object array that I was parsing through, since VSC kept crashing
- kept running the fetch since Node is still on, so even when the application crashed, node would still run the fetch calls in the background, and FS will write the formatted response in a new file.


### After I settled with the amount of data I wanted(I wish I could have done more, but you know, time restrictions), I then had to filter through the JSON. 

Since this website is a project I needed to present in class, I had to filter through any NSFW content that was lurking within this massive file. I expect to undo this filter after I graduate, as the purpose for the website is to find ANY game on Steam, but for the purpose of the presentation, and for the sake of my grader's humanity, I filtered through any and all content that was sexually explicit. 

![NSFW filtering](https://i.imgur.com/BMj8kpB.png)


I then had to filter through any duplicates. Since VSC codes was crashing, I assumed there would be hiccups in the file writing that made two of the same fetch calls.

![Duplicate Filter](https://i.imgur.com/G1rWMg8.png)

### Formatting the data in proper JSON format to transfer and use in Python

![Formatting](https://i.imgur.com/S1hJ0xV.png)

This concluded the primary data for all the games, but I still had a couple of things to do, the associations. 


