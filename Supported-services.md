# Configuring Navify

> [!TIP]
> Navify uses the `python-dotenv` package under the hood to automatically load environmental values into its configuration. You can refer to that package's [documentation](https://saurabh-kumar.com/python-dotenv/) to understand where and how it looks for environmental values. Don't forget to call `config = Configuration.from_env()` to get a ready to use config object. Alternatively, you may instantiate a new `Configuration` object and set your parameters via the constructor.

**How to read the table below:** if a value is marked as optional and the default value associated with it isn't `None`, the default value will be used as a fallback if the environmental variable isn't provided. Also, there's no need to set all the values. Only set the values for the services that you actually want to interact with.

|Variable name|Is it required?|Default value|Description|
|--|--|--|--|
|`SPOTIFY_CLIENT_ID`|Required|`None`|Client ID of the Spotify app you created|
|`SPOTIFY_CLIENT_SECRET`|Required|`None`|Client secret of the Spotify app you created|
|`SPOTIFY_REDIRECT_URI`|Optional|`http://localhost:8888/callback`|Callback URL of the Spotify app you created (don't forget to add this in your app's settings!)
|`SUBSONIC_BASE_URL`|Optional|`http://127.0.0.1`|Base URL of your Subsonic compatible API|
|`SUBSONIC_PORT`|Optional|`4533`|Port of your Subsonic compatible API|
|`SUBSONIC_USERNAME`|Required|`None`|Username to authenticate with your Subsonic compatible service|
|`SUBSONIC_PASSWORD`|Required|`None`|Password to authenticate with your Subsonic compatible service|
|`DEEZER_ARL`|Optional|`None`|ARL token to authenticate with your Deezer account|
|`YOUTUBE_REQUEST_HEADERS`|Optional|`None`|Raw request headers from an authenticated request sent by your browser to music.youtube.com|

---

## Spotify
How to obtain the necessary configuration values.
 
1. Create a Spotify developer application [here](https://developer.spotify.com/dashboard).
2. Go to its settings. Copy the Client ID and Client Secret.
3. Add `http://localhost:8888/callback` as a Redirect URI. Just copy and paste this URL without making any changes.

That's it! You created a Spotify application. This will let Navify connect to your Spotify account. Now set the environmental values according to the table on the top of this page.