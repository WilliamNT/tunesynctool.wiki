# What is track matching?
Navify's track matching algorithm uses online services and built-in methods to match tracks (songs) with each other. To use track matching, import the `TrackMatcher` class from the `navify` package.

## Use cases
- Track matching was originally implemented because I wanted to syncronize my playlists between my Spotify account and my locally hosted Navidrome instance.
- You could write a script to move your library from one service to another.
- You could also write a small script to listen to Spotify's recap or auto-generated personalized playlists on other platforms.

### How accurate is matching?
Based on my testing, it seems to be pretty accurate. If you face any accuracy issues please open an issue so I can improve it.

### What is required for matching to work?
The tool works only with properly tagged songs. The following are taken into account when the tool looks for matches:
- Title
- Album name
- Primary (album) artist name
- Duration in seconds
- Track number
- ISRC code
- MusicBrainz ID
- Additional artists' names
- Release year

### How can I automatically tag my songs?
You can use [MusicBrainz Picard](https://picard.musicbrainz.org/) for that.

### How does matching work?
The tool attempts to guess correct ways to search and pull songs from your target service, then performs various matching strategies to check if the song from the streaming service and the results from the searches match. It does this by fuzzy string comparison, metadata normalization and some basic weighting.