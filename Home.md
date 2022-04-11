# Custom Streamlabs Chat
This uses Streamlabs' Chat Box widget with custom coding enabled. <br />

*You can also change the font size within the Streamlabs Chat box widget setting without messing with the codes. Streamlabs chat font color will not change as it is independent on its own.*

**Preview**
![chatpreview](https://cdn.discordapp.com/attachments/920180817962090516/961130530689155122/preview-chatbubbleSMS.gif)

**Features**
- Twitch profile pic
- Changes some aspect depending on subscription & sub tier
- Functions & looks like iMessage/Android SMSing

## Instructions & Setting up

##### Getting your Client ID
Before you do anything, you want to make your own client application by going to https://dev.twitch.tv/ and logging with your Twitch account. This is important as you need to get a client ID from it once it has been created. <br />

Once you are logged in, go to `Your Console` and click on the `Applications` tab. There will be a button "Register an Application". <br />

You can put whatever you want in the `Name` & the category can be anything as well. I would put "website integration". <br />

The most important input you need to do is the `OAuth Redirect URLs`. In the Redirect URLs, you want to put and then add: `https://twitchapps.com/tokengen/`. <br />

Once added, make sure you hit save. Now you want to copy your Client ID (or keep the site open until you get to the part needed for it). You'll need this for your OAuth token generator and JS.

---

##### Setting up the Custom Chat
Login to your [Streamlabs](https://streamlabs.com/) dashboard. <br />

Now go and click `All Widgets` in the left side navigation then **Chat Box** (or Streamlabs Desktop/SLOBS Chat Box widget). <br />
![leftnavipreview](https://user-images.githubusercontent.com/40627143/160467839-43a584fb-223f-4bc7-957d-8bba53456c28.png) <br />

Find `Enable Custom HTML/CSS` and have it as `Enabled` selected. <br />

Here you will paste the codes in the HTML, CSS, and JS. You can get the codes for them here: [HTML](https://github.com/makakiyoAnju/streamlabs-custom-chat/tree/main/code/index.html), [CSS](https://github.com/makakiyoAnju/streamlabs-custom-chat/tree/main/code/style.css), [JS](https://github.com/makakiyoAnju/streamlabs-custom-chat/tree/main/code/functions.js) <br />

---

##### Getting the OAuth token
Go to the [Twitch OAuth Token Generator](https://twitchapps.com/tokengen/) to generate your token <br />

Copy and paste your Client ID from your newly created application from Twitch Developer The `Scopes`, you'll need to input `channel:read:subscriptions` This will be used to get the subscriptions to check if the user is subscribed or not. <br />

Now click on `Connect` and it will give you a token. You will need this for your JS.

---

##### Editing & Inputting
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

## Credits 
Original source code from [drakantas](https://github.com/drakantas)