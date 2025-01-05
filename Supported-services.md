> [!NOTE]  
> This page has instructions for obtaining the necessary configuration values for each streaming service supported by Navify. It does not include instructions about setting environmental variables or creating Python objects. To learn more about the configuration options supported by Navify, head over to the [Configuration](Configuration) page.

# Spotify
For our Spotify support, we use the [spotipy](https://github.com/spotipy-dev/spotipy) package.
 
1. Create a Spotify developer application [here](https://developer.spotify.com/dashboard).
2. Go to its settings. Copy the Client ID and Client Secret.
3. Add `http://localhost:8888/callback` as a Redirect URI. Just copy and paste this URL without making any changes.

That's it! You created a Spotify application. This will let Navify connect to your Spotify account.

**Don't forget to set these values as environmental variables either via your terminal (command prompt) or a `.env` file.**
