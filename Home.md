# Custom Streamlabs Chat
This uses Streamlabs' Chat Box widget with custom coding enabled. <br />

*You can also change the font size within the Streamlabs Chat box widget setting without messing with the codes. Streamlabs chat font color will not change as it is independent on its own.*

**Preview** <br/>
![chatpreview](https://cdn.discordapp.com/attachments/920180817962090516/961130530689155122/preview-chatbubbleSMS.gif)

**Features**
- Twitch profile pic
- Changes some aspect depending on subscription & sub tier
- Functions & looks like iMessage/Android SMSing

## Instructions & Setting up

### Getting your Client ID
1. Before you do anything, you want to make your own client application by going to https://dev.twitch.tv/ and logging with your Twitch account. This is important as you need to get a client ID from it once it has been created. <br />

1. Once you are logged in, go to `Your Console` and click on the `Applications` tab. There will be a button "Register an Application". <br />

1. You can put whatever you want in the `Name` & the category can be anything as well. I would put "website integration". <br />

1. The most important input you need to do is the `OAuth Redirect URLs`. In the Redirect URLs, you want to put and then add: `https://twitchapps.com/tokengen/`. <br />

1. Once added, make sure you hit save. Now you want to copy your Client ID (or keep the site open until you get to the part needed for it). You'll need this for your OAuth token generator and JS.

### Setting up the Custom Chat
1. Login to your [Streamlabs](https://streamlabs.com/) dashboard. <br />

1. Now go and click `All Widgets` in the left side navigation then **Chat Box** (or Streamlabs Desktop/SLOBS Chat Box widget). <br />
![leftnavipreview](https://user-images.githubusercontent.com/40627143/160467839-43a584fb-223f-4bc7-957d-8bba53456c28.png) <br />

1. Find `Enable Custom HTML/CSS` and have it as `Enabled` selected. <br />

1. Here you will paste the codes in the HTML, CSS, and JS. You can get the codes for them here: [HTML](https://github.com/makakiyoAnju/streamlabs-custom-chat/tree/main/code/index.html), [CSS](https://github.com/makakiyoAnju/streamlabs-custom-chat/tree/main/code/style.css), [JS](https://github.com/makakiyoAnju/streamlabs-custom-chat/tree/main/code/functions.js) <br />

### Getting the OAuth token
1. Go to the [Twitch OAuth Token Generator](https://twitchapps.com/tokengen/) to generate your token <br />

1. Copy and paste your Client ID from your newly created application from Twitch Developer The `Scopes`, you'll need to input `channel:read:subscriptions` This will be used to get the subscriptions to check if the user is subscribed or not. <br />

1. Now click on `Connect` and it will give you a token. You will need this for your JS.

### Editing & Inputting
The most important part in editting are the following: <br/> 
```js 
const defaultAvatarUrl = '{Your default Avatar Url}';
const boardId = '{Your UserID\BoardcasterID}';
const clientId = '{Your Client ID here}';
var accessToken = '{Your OAuth token here}';
```

```html
<img id="pic" class="message-{from}-avatar" src="{Your default Avatar Url}" alt="">
```

Insert/paste all the necessary keys that you need as mentioned above. <br />
- `{Your default Avatar Url}` is your default URL image that you want. (Note: It only shows if Twitch API or Streamlabs is down)
- `{Your UserID\BoardcasterID}` is just your Twitch user ID. You can get your ID from [Twitch Channel ID Converter](https://www.streamweasels.com/tools/convert-twitch-username-to-user-id/) & and enter your Twitch name.
- `{Your Client ID here}` is the ID from the application you made at Twitch Developer.
- `{Your OAuth token here}` is the generated token from [Twitch OAuth Token Generator](https://twitchapps.com/tokengen/).

*These will be in the JS by the way.*

# Credits 
Original source code from [drakantas](https://github.com/drakantas)

# Frequently Asked Questions
- The profile pic goes back to my default image even though the Twitch user has a profile pic. Why?
  - It is most likely the OAuth token expired or is wrong. I suggest generating a new token.
- I want the avatar pic to be smaller/bigger
  - Just edit the values in the HTML where is says `height` of `img#pic` in the `CSS`. The `width` will just automatically adjust when the `height` is changed.
- I want to see how it looks without spamming my chat. How?
  - Just add `?simulate=1` at the end of your widget URL (won't work with the built-in Chat box widget in Streamlabs Desktop). Sadly you won't be able to see how it looks with long chat messages.
- What's the point of `defaultAvatarUrl` if it isn't used?
  - I'm still trying to figure out how to make it use it if it uses Twitch default pic. Basically, W.I.P. But it will use the image that if for some reason the Twitch API just suddenly stops functioning (happened to me before).

# Appearance changes
You can change these to make it to your appeal and satisfaction in the [CSS](https://github.com/makakiyoAnju/streamlabs-custom-chat/tree/main/code/style.css):
- Font can be change in `body` where `font-family` is at. If you want to add custom font, you will need to `@import`.
- If you want the sub badges to appear change `display: none;` to `/* display: none; */` in `#log .message .author .badges .subscriber-icon`.
- The Twitch profile pic size can be changed `height` in `img#pic`. Width will automatically adjust with the height.
- This is the default look of the chatter's messages. `!important` is needed so keep it in.
```css
.bubbleLeft {
    background: rgba(255, 255, 255, 1);
    color: rgba(91,91,91,1) !important;
}
```
- This is where you can change the tier sub look of each one. Just be sure to keep `!important` as it is needed.
```css
.tier1, .tier2, .tier3 {
  color: rgba(255,255,255,1) !important;
}
  .tier1 {
    background: rgba(200,172,255,1) !important;
  }
  .tier2 {
    background: rgba(255,195,243,1) !important;
  }
  .tier3 {
    background: rgba(179,202,253,1) !important;
  }
```
<br/>

**Acceptable color values**
> - Hexadecimal colors (ex. #RRGGBB)
> - Hexadecimal colors with transparency (ex. #RRGGBBAA where AA is between 00 and FF)
> - [rgb()](https://www.w3schools.com/cssref/func_rgb.asp) function
> - [rgba()](https://www.w3schools.com/cssref/func_rgba.asp) function
> - [hsl()](https://www.w3schools.com/cssref/func_hsl.asp) function
> - [hsla()](https://www.w3schools.com/cssref/func_hsla.asp) function
> - Predefined/Cross-browser color names (ex. red)
> - With the `currentcolor` keyword (ex. red)