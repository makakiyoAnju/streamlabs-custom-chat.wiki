## Fequently Asked Questions
- The profile pic goes back to my default image even though the Twitch user has a profile pic. Why?
  - It is most likely the OAuth token expired or is wrong. I suggest generating a new token.
- I want the avatar pic to be smaller/bigger
  -  Just edit the values in the HTML where is says `height` of `img#pic` in the `CSS`. The `width` will just automatically adjust when the `height` is changed.
- I want to see how it looks without spamming my chat. How?
  -  Just add `?simulate=1` at the end of your widget URL (won't work with the built-in Chat box widget in Streamlabs Desktop). Sadly you won't be able to see how it looks with long chat messages.
- What's the point of `defaultAvatarUrl` if it isn't used?
  - I'm still trying to figure out how to make it use it if it uses Twitch default pic. Basically, W.I.P. But it will use the image that if for some reason the Twitch API just suddenly stops functioning (happened to me before).