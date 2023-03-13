# API's
API is short for Application Programming Interfaces and it helps devolopers to create more complex functions whitout completely writing them themselves. Most of the time it are json files with a lot of data in them. It works by requesting data from the API and if you have recieved the date you can make a function to do things with the information.

## Research
There are different types of API's:
### Browser/Web API's 
Browser of web API's are built into your web browser and are able to expose data from the browser and surrounding computer environment and do useful complex things with it. This are API's you dont have to fetch from third-party resources. For example, the YouTube API allows you to display videos on a web site and the Twitter API allows you to display Tweets on a web site.

### Third-party APIs 
Third-party API's are not built into the browser by default, and you generally have to retrieve their code and information from somewhere on the Web.

### How to recieve data from an API
<pre><code>
fetch("http://example.com/movies.json")
  .then((response) => response.json())
  .then((data) => console.log(data));
  </code></pre>

Sources: 
- https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Introduction
- https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
- https://www.w3schools.com/js/js_api_intro.asp


## Helpfull Web API's
MDN has a library with a lot of available web API's:
https://developer.mozilla.org/en-US/docs/Web/API

I looked into it to find some helpfull API's for my own matchin-app and this is what I found:

### Gamepad API
This API helps developers to access and respond to signals from gamepads and other game controllers. This is helpfull for my matching-app if gamers are using controllers while trying to find a perfect VR-map.
source: https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API

### Keyboard API
This does practically the same as the Gamepad API but is an experimental API. This could be usefull if the gamer does not have a VR set but still want to experience the worlds they could enter. Then it could be playable with keyboard. 
https://developer.mozilla.org/en-US/docs/Web/API/Keyboard_API

### MediaStream Recording API
This API makes it possible to make screenrecordings and could be usefully if users wanted to make recordings of their playtime in a specific world.
https://developer.mozilla.org/en-US/docs/Web/API/MediaStream_Recording_API

### Window Alert
Window alert is a web API were you can send notifications to the user.
https://developer.mozilla.org/en-US/docs/Web/API/Window/alert


## Third-party API's
I also looked into some third-party API's that could be helpfull for my matching-app.

### Emojihub
Emojihub has a lot of data about emoji's. With this API you can easily intergrade emojis in your web application. This could be usefull if maybe maybe the users wanted to comment on specific worlds of rate the web application.
https://github.com/cheatsnake/emojihub

### OpenAI The Images API
OpenAI has an Image API so you can use its code for AI Image generation in your application. The images I use for the results are now all manually made with DALL-E but it would be cool if users could generate their own virtual world with AI. 
https://platform.openai.com/docs/guides/images/introduction

### Weather API
This API could show me what the current weather is and maybe motivate gamers to go outside when the weather is good. 
https://www.weatherapi.com/docs/


## Implementation
For my matching-app I used the third party weather API to show the current weather.
To motivate the gamers to go outside I made an alert to show them the weather is good enough to go outside.
This was possible because of the window.alert web API.

I did this the following way:

In my server.js
<code>  
    const response = await fetch('http://api.weatherapi.com/v1/current.json?key=aaf14135468247f8ae8175055230803&q=Amsterdam') <br>
    const weatherData = await response.json() <br>
    const weather = weatherData.current <br>
    res.render('[page url]', { weather }) <br>
</code>

In my ejs file:
<code> 
    <%= weather.temp_c %> <br>
    <%= weather.condition.icon %>
</code> 