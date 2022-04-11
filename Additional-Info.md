## Frequently Asked Questions
- The profile pic goes back to my default image even though the Twitch user has a profile pic. Why?
  - It is most likely the OAuth token expired or is wrong. I suggest generating a new token.
- I want the avatar pic to be smaller/bigger
  - Just edit the values in the HTML where is says `height` of `img#pic` in the `CSS`. The `width` will just automatically adjust when the `height` is changed.
- I want to see how it looks without spamming my chat. How?
  - Just add `?simulate=1` at the end of your widget URL (won't work with the built-in Chat box widget in Streamlabs Desktop). Sadly you won't be able to see how it looks with long chat messages.
- What's the point of `defaultAvatarUrl` if it isn't used?
  - I'm still trying to figure out how to make it use it if it uses Twitch default pic. Basically, W.I.P. But it will use the image that if for some reason the Twitch API just suddenly stops functioning (happened to me before).

## Appearance changes
You can change these to make it to your appeal and satisfaction in the [CSS](https://github.com/makakiyoAnju/streamlabs-custom-chat/tree/main/code/style.css):

- Font can be change in `body` where `font-family` is at.
- If you want the sub badges to appear change `display: none;` to `/* display: none; */` in `#log .message .author .badges .subscriber-icon`.
- The Twitch profile pic size can be changed `height` in `img#pic`.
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