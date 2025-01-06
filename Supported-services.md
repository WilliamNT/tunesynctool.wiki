> [!NOTE]  
> This page has instructions for obtaining the necessary configuration values for each streaming service supported by Navify. It does not include instructions about setting environmental variables or creating Python objects. To learn more about the configuration options supported by Navify, head over to the [Configuration](Configuration) page.

> [!CAUTION]
> None of the services listed endorse or support Navify in any way, shape, or form. Navify also doesn't implement any safe guards to avoid account bans or restrictions (not even rate limits). **It's your responsibility to use Navify in a responsible and safe manner!**

---

# Spotify
For our Spotify support, we use the [spotipy](https://github.com/spotipy-dev/spotipy) package.

|Name|Write operations|Read operations|
|--|--|--|
|Spotify|Fully supported|Fully supported|
 
1. Create a Spotify developer application [here](https://developer.spotify.com/dashboard).
2. Go to its settings. Copy the Client ID and Client Secret.
3. Add `http://localhost:8888/callback` as a Redirect URI. Just copy and paste this URL without making any changes.

That's it! You created a Spotify application. This will let Navify connect to your Spotify account.

**Don't forget to set these values as environmental variables either via your terminal (command prompt) or a `.env` file.**

---

# Deezer
For our Deezer support, we use the [streamrip](https://github.com/nathom/streamrip) package.

|Name|Write operations|Read operations|
|--|--|--|
|Deezer|Not supported|Fully supported|

1. Obtain an ARL for your account. [Here's a nice guide from Reddit.](https://www.reddit.com/r/deemix/comments/kb2242/dont_understand_how_to_obtain_arl/)

That's it! This will let Navify connect to your Deezer account.

**Don't forget to set this value as an environmental variable either via your terminal (command prompt) or a `.env` file.**

---

# Subsonic, Navidrome, Libresonic, Airsonic (Subsonic API implementations)
For our Subsonic API support, we use the [libsonic (py-sonic)](https://github.com/crustymonkey/py-sonic) package.

|Name|Write operations|Read operations|
|--|--|--|
|Subsonic (e.g. Navidrome)|Fully supported|Fully supported|

Navify should support basically any service that properly implements the Subsonic API specification.

What you will need:
- The **base** URL of your Subsonic compatible API (e.g. `http://192.168.1.2` or `https://example.com`)
- The **port** where the service is available.
- The username you use to sign in to your account
- The password you use to sign in to your account

**Don't forget to set these values as environmental variables either via your terminal (command prompt) or a `.env` file.**

---

# YouTube Music
For our YouTube Music support, we use the [ytmusicapi](https://github.com/sigma67/ytmusicapi) package.

|Name|Write operations|Read operations|
|--|--|--|
|YouTube Music|Fully supported|Fully supported|

The YouTube Music API allows for certain non-authenticated-user specific endpoints to be called without sending any authentication headers. These are semi-officially supported by Navify. For example, you may fetch public playlists but you can't create them because you aren't logged in. I'm not actively testing this behavior though, so this might break at any time.

Navify uses the browser authentication method. Learn more [here](https://ytmusicapi.readthedocs.io/en/stable/setup/browser.html).

What you will need:
- Your request headers from your browser of choice. Refer to [this guide](https://ytmusicapi.readthedocs.io/en/stable/setup/browser.html#copy-authentication-headers) to see how you can obtain them.

**Don't forget to set this value as an environmental variable either via your terminal (command prompt) or a `.env` file.**