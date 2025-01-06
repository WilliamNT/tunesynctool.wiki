> [!TIP]
> Navify uses the `python-dotenv` package under the hood to automatically load environmental values into its configuration. You can refer to that package's [documentation](https://saurabh-kumar.com/python-dotenv/) to understand where and how it looks for environmental values. Don't forget to call `config = Configuration.from_env()` to get a ready to use config object. Alternatively, you may instantiate a new `Configuration` object and set your parameters via the constructor.

**How to read the table below:** if a value is marked as optional and the default value associated with it isn't `None`, the default value will be used as a fallback if the environmental variable isn't provided. Also, there's no need to set all the values. Only set the values for the services that you actually want to interact with.

|CLI option name|Env. var. name|Is it required?|Default value|Description|
|--|--|--|--|--|
|`--spotify-client-id`|`SPOTIFY_CLIENT_ID`|Required|`None`|Client ID of the Spotify app you created|
|`--spotify-client-secret`|`SPOTIFY_CLIENT_SECRET`|Required|`None`|Client secret of the Spotify app you created|
|`--spotify-redirect-uri`|`SPOTIFY_REDIRECT_URI`|Optional|`http://localhost:8888/callback`|Callback URL of the Spotify app you created (don't forget to add this in your app's settings!)
|`--subsonic-base-url`|`SUBSONIC_BASE_URL`|Optional|`http://127.0.0.1`|Base URL of your Subsonic compatible API|
|`--subsonic-port`|`SUBSONIC_PORT`|Optional|`4533`|Port of your Subsonic compatible API|
|`--subsonic-username`|`SUBSONIC_USERNAME`|Required|`None`|Username to authenticate with your Subsonic compatible service|
|`--subsonic-password`|`SUBSONIC_PASSWORD`|Required|`None`|Password to authenticate with your Subsonic compatible service|
|`--deezer-arl`|`DEEZER_ARL`|Optional|`None`|ARL token to authenticate with your Deezer account|
|`--youtube-request-headers`|`YOUTUBE_REQUEST_HEADERS`|Optional|`None`|Raw request headers from an authenticated request sent by your browser to music.youtube.com|

> [!TIP]
> The [Supported services page](Supported-services) has instructions to obtain the values listed here.