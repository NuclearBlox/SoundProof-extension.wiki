# Privacy Policy — SoundProof AI Detection

## Last updated: August 2026

As I said in the description, I couldn't care less about your listening habits.
I can barely keep track of my own! Here's exactly what's going on under the hood.

---

> [!note]
> The short version is: keeping data safe is annoying, and I don't want to do it, so I don't collect your data. The only data collected is what you vote for (kinda the point!), and that data is fully anonymised, aka I know someone voted "dragonite" as AI, and no matter how upset I am about that, I can't tell who did it. This also means I can't sell your listening habits!



The long version:

## How it works

The extension phones home to check songs against my own database as you listen. 
These are read-only lookups; think of it as asking *"hey, is this song AI?"* 
and getting a yes/no back. Only the song info is sent. Nothing that identifies 
you is included in these requests.


## What gets stored (and what doesn't)

**Your listening history:** Never stored off device. There is no log of what you've listened to 
to. The song lookup happens, and then it's gone. I have no idea what you've been 
playing, and I genuinely don't care. Note: SoundProof now caches artists you tend to listen to on your device. This data remains on your device
and results in the server seeing less of your listening habits, not more. (It's also a lot cheaper to manage on our end) This cache also expires after a while to stay up to date (or whenever you interact with the voting menu)

**Your votes:** If you vote on a track, that vote is stored (that's kind of the 
point!) To prevent people from voting seventeen times (you know who you are), I 
need *some* way to know you've already voted. I could have gone the account route 
(Google, Microsoft, whatever) But that felt like a much bigger ask than this 
extension warrants, and frankly, I don't want that responsibility. Using your IP 
Instead, it means you can just install and go, no sign-up, no linked identity, 
nothing that follows you around the internet.

As an extra layer of security, your IP is scrambled (with a salted hash) the moment it arrives
. Think of it like blending fruits. The result always looks the same for the same 
fruits, but if you only have the smoothie, you can never work out what went into it 
it. So even in the worst-case scenario, nobody can link anything back to you. 
Your actual IP never touches the database.

**The vote ledger** is cleared periodically. Once it's gone, there is genuinely 
no record that you ever voted at all, not even for me. The vote scores 
themselves stay since that's the whole point, but the link between you and your 
vote disappears completely. I don't really care if someone votes twice four 
months apart anyway.


## Your settings

Auto-skip preferences and anything else you configure are saved locally in your 
browser. I have no idea if you have auto-skip on or off, and I don't care! 
(Unless it's broken... then I very much care, please tell me.)


## Data requests and deletion

**Want your data deleted?**
Your vote will stay, but any evidence that you ever voted will be gone. As far 
As the database is concerned, that vote came from nobody.

**Want to see what I have on you?**
Since I never store your IP directly, I have no way to look up your data myself. 
You'll need to provide your IP address in the request so I can find the 
(scrambled) record associated with it. I know that's a little awkward, but it's the 
tradeoff for not storing it in the first place.

Send requests to: [NuclearBlox@proton.me](mailto:NuclearBlox@proton.me)

## How could this change?
Well, I'll go out and make my life significantly harder and say that data collection on **you** will not change meaningfully without letting you know. Meaningfully, meaning giving me more data than you signed up for to give. For example, I may start tracking what song got an artist reported or similar, but anything that gives more data about you, I will inform you about. Also, if the service doesn't need it, I'm not going to collect it. Storing data is money I don't want to spend

Questions? [NuclearBlox@proton.me](mailto:NuclearBlox@proton.me)

*You must be the only one who's ever read this far... congrats!... but you must be _procrastinating something_*