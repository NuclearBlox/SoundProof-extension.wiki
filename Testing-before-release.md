Since SoundProof has actual users (still hard to believe) so we need to catch bugs before release rather than relying solely day to day personal use. 

> [!NOTE]
> This wiki page is a bit rushed and needs to be refined.

> [!WARNING]
> If you change any function outside of your platform script, you will need to test far more thoroughly (see details below).

## When adding platform support
SoundProof has most of its functions operating outside of platform scripts, so most of your testing can focus on the specific platform you have added. Make sure your platform can handle these test

* AI detection: When playing a song does SoundProof *always* return its current rating make sure to test for when playing albums
* Auto skip: Sound SoundProof skip an AI song when it should

> [!NOTE]
> If these work, Black/Whitelisting should work since it relies on the same values, but it's worthwhile to test it briefly too. If you find an issue, it's likely not with your platform script, so report it!

Stress testing
* Does SoundProof still work if you sporadically skip forward and backward at random?
* Does SoundProof still work if you select a song then refresh?
* Does SoundProof still work after skipping a song itself?
* Does SoundProof skip songs that are directly played?

> [!TIP]
> It is highly useful if you make a playlist with a few AI songs and a few human to make testing quicker.

## When changing core logic
SoundProof supports 4 platforms: YouTube Music, Spotify, SoundCloud, and Apple Music

While no update that breaks platform support will be published, it is imperative that YouTube Music remains functional since most of our users are on it. No matter what you've changed, thoroughly make sure YouTube Music still works. Most times, if YouTube Music works, other platforms will. Still make sure to check that all platforms' detection, skipping, and voting remain functional. Test everything previously mentioned as well as LeanAI skipping, Verified skipping, 101% threshold disabling, Blacklist, Whitelist, Skipping for local lists, and anything relating to your change. Not testing everything here can and has gotten bugs into production, so we are trying to avoid making the same mistake twice!

## Testing shortcuts
Quicker way to get to sites or playlists you need to test on

### Sites
[Youtube Music](https://music.youtube.com/)
[Spotify](https://open.spotify.com/album/5WulAOx9ilWy1h8UGZ1gkI)
[Apple Music](https://music.apple.com/us/new)
[SoundCloud](https://soundcloud.com/)
> [!TIP]
> `Ctrl/Cmd + Click` on these links to open them in a new tab. It's quicker!

### Playlist
[Youtube music](https://music.youtube.com/playlist?list=PLfHImvLlXi4Tx7vZGTFmCNfbkXgfqkjKO&si=RocfrBdAriM6c8MN)
... I don't use any other platforms! If you have a testing playlist, please share it!