# Privacy Policy — SoundProof AI Detection

## Last updated: April 2026

> [!TIP]
> Since this new update is so big, this privacy policy most likely will change a lot up until release 

> [!IMPORTANT]
> If you installed this through the Chrome Web Store, you may not have this 
> version yet. You'll be notified when the update rolls out!

I value your privacy like i value my own. pretty much "Anything with the same or more worth as your name is too much!! _(thanks for banning me over that facebook)_

As I said in the description, I couldn't care less about your listening habits.
I can barely keep track of my own! That said, things have changed a little under 
the hood, so let me be upfront about what's new.

---

## How it works now

The extension phones home to check songs against my own database as you listen. 
These are read-only lookups. think of it as asking *"hey, is this song AI?"* 
and getting a yes/no back. Only the song info is sent. Nothing that identifies 
you is included in these requests.

---

## What gets stored (and what doesn't)

**Your listening history:** Never stored. There is no log of what you've listened 
to. The song lookup happens and then it's gone. I have no idea what you've been 
playing, and I genuinely don't want to know.

**Your votes:** If you vote on a track, that vote is stored (that's kind of the 
point!) But to prevent people from voting seventeen times (you know who you are), 
I need *some* way to know you've already voted. I really don't want to store 
your IP address raw, and frankly I don't trust myself with it, so instead I 
scramble it kind of like putting it in a blender.

The blended result always looks the same for the same input, so I can tell 
"this person already voted," but there's no way to unblend it and figure out 
what the original IP was. **Your actual IP address never touches my database.** 
This is the sophisticated security practice I call *"if you don't have it, 
you can't leak it!"*

**When does my IP get sent?** Only when you hover over the vote button so the 
extension can check if you've already voted before you even click. If you never 
hover, it never gets sent. Most people will never trigger this often.

---

## Data requests and deletion

**Want your data deleted?**
I'll remove the record that links your vote back to you but the vote itself 
stays. Honestly, two reasons: first, going through and removing every individual 
vote would be a nightmare. Second, and more importantly, once the link is gone, 
it's genuinely impossible for anyone (including me) to know that vote ever 
came from you. The vote becomes completely anonymous the moment I delete the 
association. So you're not really losing anything by the vote staying there!

**Want to see what I have on you?**
Since I never store your IP directly, I have no way to look up your data myself. 
You'll need to provide your IP address in the request so I can find the 
(hashed) record associated with it. I know that's a little awkward... it's the 
tradeoff for not storing it in the first place.

Send requests to: [NuclearBlox@proton.me](mailto:NuclearBlox@proton.me)

---

## Your settings

Auto-skip preferences and anything else you configure are saved locally in your 
browser. I have no idea if you have auto-skip on or off, and I don't need to! 
(Unless it's broken then I very much care, please tell me!!)

---

## The short version

- Listening history: **never stored, never.**
- Song lookups: song info only, **nothing identifying you.**
- IP address: only sent on **hover over the vote button, and never stored raw.**
- Votes: stored, but your IP is **salted, hashed, and unrecoverable.**
- Settings: **local only, never leaves your device.**
- Your data: **never sold, never used to profile you.**
- Anything not mentioned here? **I'm not collecting it.**

---

Questions? [NuclearBlox@proton.me](mailto:NuclearBlox@proton.me)

*You must be the only one who's ever read this far... congrats but... you _must_ be procrastinating something.*