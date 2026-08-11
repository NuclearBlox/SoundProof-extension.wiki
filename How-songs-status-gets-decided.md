# How a song's status gets decided — SoundProof

## Last updated: April 2026

> [!note]
> Needs updating to include the new Blacklisting and Whitelisting features. Though to explain them quickly. Blacklisted songs will never play *for you*; they will always be personally blocked. Whitelist is the opposite. To remove a song from your blacklist, you must put your percent above 100% as this disables soundproof


> [!important]
> Hey! Looks like you clicked the button that lets me brag! If you're here to appeal, you can click the button in the bottom right of the UI, or since you're already here, go to [Appeals!](https://github.com/NuclearBlox/SoundProof-extension/wiki/Appealing-an-incorrect-rating) Reading this
> section can help you in understanding appealing though!

## FAQ:

### Q: Its 100% yet didn't auto skip. why? 
A: To prevent one person from blacklisting an artist for everyone, autoskip only actually skips once the song has enough votes. you can set this in the menu! It defaults to 3. Currently, I use 2, but it's up to you!

### Q: I voted, but it says I didn't
A: For privacy (but mostly storage) reasons, the votes ledger is cleared every once in a while. Your vote **wasnt deleted** but the link between the vote and you was. If you just voted and it didn't register, that's a bug! Please tell me in issues or [NuclearBlox@proton.me](mailto:NuclearBlox@proton.me)

### Q: Why is an artist, who's a bad person, rated "human"
A: SoundProof only cares about AI, even if it was someone so terrible they made Dragonite diss tracks, that's not our job. Report it to the platform.

## The basics

When a song plays, SoundProof checks the artist against the database. Everyone 
who's ever voted on that artist contributes to the result you see. Think of it 
like a tug of war: human votes pull one way, AI votes pull the other, so the percent represents how close they are to their side of the bar, NOT just their votes out of the total. For example, 50/50 is 0% 

Rarely, an artist's badge may not represent their current rating. This is because, to save on API use, SoundProof will cache some scores. This cache updates periodically or whenever you interact with the popup. You usually won't notice this but may sometimes see it

## The badges

### ![No Data](https://github.com/NuclearBlox/SoundProof-extension/blob/main/Badges/NoData.png) No Data
Nobody has voted on this artist yet. The database has no information. 

This means it looks like you work for me now! How about you... vote?


### ![Lean Human](https://github.com/NuclearBlox/SoundProof-extension/blob/main/Badges/leanHuman.png) and ![Lean AI](https://github.com/NuclearBlox/SoundProof-extension/blob/main/Badges/leanAI.png) Lean
The community has an opinion, but we're not confident enough to call it either 
way. This happens when:
- The winning side is under 75% of total votes, **or**
- There are 5 or fewer votes total
- If you see this, just vote for what you think! The point is having a percent, so even just a feeling is enough!

NOTE: In the case where a song has under 5 votes, autoskip **will not skip it**; this is to prevent 1 person getting a song fully blocked. If you see it didn't skip at your set percent, vote!


### ![Human](https://github.com/NuclearBlox/SoundProof-extension/blob/main/Badges/Human.png) and ![AI](https://github.com/NuclearBlox/SoundProof-extension/blob/main/Badges/AI.png) Human / AI
The community is confident. This means:
- The winning side has **75% or more** of total votes, **and**
- There are **more than 5 votes** total

At this point, the result is solid enough to be confident enough to just say it like it is. You can vote against it, or if it feels targeted/a mistake, go to [Appeals!](https://github.com/NuclearBlox/SoundProof-extension/wiki/Appealing-an-incorrect-rating)


### ![Human Verified](https://github.com/NuclearBlox/SoundProof-extension/blob/main/Badges/HumanVerified.png) and ![AI Verified](https://github.com/NuclearBlox/SoundProof-extension/blob/main/Badges/AIVerified.png) Verified
This result has been manually reviewed and locked by SoundProof. Voting 
is closed; the result won't change unless someone successfully appeals it. (We could say these ratings mean the artist has been soundproofed bu bu tsss)

The existing votes are still visible, but no new ones can be added. A verified 
The result is the most reliable rating on the platform.

NOTE: If the votes align with the verified badge, the percent will stay the same! So if you are fine with 90% AI music, they won't be skipped. If the artist got verified via appeal, it will be set to 100%

Verified results can still be appealed; in fact, an incorrectly verified result 
is more important to catch than an incorrectly community-voted result, since this is what 
most people's auto-skip is acting on. If you think we got it wrong, 
[appeal it](https://github.com/NuclearBlox/SoundProof-extension/wiki/Appealing-an-incorrect-rating).


## The popup in detail (bragging)

When you click the SoundProof icon on a track, here's what you're looking at:

**The percentage** is how much the winning side is winning by. If one side gets +5%, the other side loses 5%.

**The vote bar** shows the raw vote counts on each side. You can see exactly how many people voted for humans and how many voted AI.

**The vote buttons** cast your own vote. If voting is locked, you'll see 
"Voting locked · Moderated result" instead.

**Skip past X% AI** your personal auto-skip threshold. The song gets skipped 
automatically if the AI percentage exceeds whatever you set here. Set it to 101% 
If you never want to auto-skip

**Appeal** Think the result is wrong? This takes you to the appeal form. 
Available on any result, locked or not.

## Voting yourself

You don't need an account. Just hit Human or AI, and your vote is counted. If 
you've already voted, the button will show your previous choice. It doesn't matter how confident you are. or your philosophy. If you think using some AI is still human, vote human. If using any AI is AI, vote AI! Diverse opinions get better results!

Votes can go either way if an artist is sitting at Lean AI, and enough people 
vote Human, it'll shift. Nothing is permanent until it's verified.

If an artist isn't in the database yet, your vote adds them. First vote gets 
them on the map.


## Getting verified

Verified status is awarded through the appeal process after a manual review. 
If you're an artist and want to get verified before anyone rates you wrong, 
You can vote for yourself and then appeal with proof, we'll lock it based on 
whatever you argued for.

For everything about appeals, see: 
[Appealing an incorrect rating](https://github.com/NuclearBlox/SoundProof-extension/wiki/Appealing-an-incorrect-rating)