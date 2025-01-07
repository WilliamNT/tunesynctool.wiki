You can use tunesynctool from the CLI. This is especially useful if you don't want to work with Python or have other special needs.

> [!WARNING]  
> Consider the CLI part of the project experimental. I'm still figuring things out. Thank you for your patience.

# Commands

## Help
Use `tunesynctool --help` to list all commands. You can also use `tunesynctool commandname --help` to get help for individual commands.

## Transfer (mirror) playlist
`tunesynctool transfer --from servicename --to servicename PLAYLIST_ID`.  
Playlist ID refers to the ID of the playlist you want to transfer over to the target service.  

Example: `tunesynctool --spotify-client-id <CLIENT_ID> --spotify-client-secret <CLIENT_SECRET> --subsonic-base-url http://localhost --subsonic-port 4533 --subsonic-username <USERNAME> --subsonic-password <PASSWORD> transfer --from spotify --to subsonic <PLAYLIST_ID>`.

You can also append the `--preview` flag to the end to check the success rate of matching without actually creating a new playlist on the target service.

Authentication options:
- `--spotify-client-id`
- `--spotify-client-secret`
- `--spotify-redirect-uri`
- `--subsonic-base-url`
- `--subsonic-port`
- `--subsonic-username`
- `--subsonic-password`
- `--deezer-arl`
- `--youtube-request-headers`

Obviously you only have to use the options that are relevant to your command. You don't have to supply all of them all the time, just the ones you actually need.

Check the [Configuration](Configuration) page for more details about these values.