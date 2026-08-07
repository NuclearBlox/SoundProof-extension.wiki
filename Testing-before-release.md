Since SoundProof has actual users (still hard to believe) so we need to catch bugs before release rather than relying solely day to day personal use. 

> [!NOTE]
> This wiki page is a bit rushed and needs to be refined.

> [!WARNING]
> If you change any function outside of your platform script, you will need to test far more thoroughly (see details below).

## When adding platform support
SoundProof has most of its functions operating outside of platform scripts, so most of your testing can focus on the specific platform you have added. Make sure your platform can handle these test

AI detection: When playing a song does SoundProof *always* return its current rating make sure to test for when playing albums
Auto skip: Sound SoundProof skip an AI song when it should

Stress testing
* Does SoundProof still work if you sporadically skip forward and backward at random?
* Does SoundProof still work if you select a song then refresh?
* Does SoundProof still work after skipping a song itself?
* Does SoundProof skip songs that are directly played?

> [!TIP]
> It is highly useful if you make a playlist with a few AI songs and a few human to make testing quicker.

## When changing core logic
SoundProof supports 4 platforms YouTube music, Spotify, SoundCloud and Apple music

While no update that breaks platform support will be published it is imperative that YouTube music remains functional since most of our users are on it. No matter what youve changed thoroughly making sure YouTube music still works. Most times if YouTube music works other platforms will. Still make sure to check that all platforms detection, skipping and voting remain functional