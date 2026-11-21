> _Generated from the data in the [thetowersdk repository](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main), game version v29.2.0. Edits made here are overwritten on the next push._

# Game Patch Notes 2022

## 2022-12-22 · 0.17.6 · Update

Another minor update rolling out tonight and tomorrow

**V0.17.6**
• Fix new missions not showing at the time without a game restart
• Gem ad mission now is a fixed mission, to always have time to complete (sorry for this past daily gem one)
• Reworked floating texts animations, they don't use animators and coroutines anymore, they use tweens now, this probably will improve performance a bit.
• Changed free upgrades show position to above game speed buttons to be easier to see.
• Free upgrades and wave skip floating text have an increased duration to give time to read.
• Changed interest floating text position to not be hidden by iphone 14 pro notch
• Lowered home panel on iphones so iphone 14 pro notch doesn't cut the currencies.
• Fixed spotlight missiles not using the range lab for smart missiles (was just a visual bug)
• Spotlight coins this round now are correctly reset each round
• Current tower health now are saved when resume round, with this it will keep increased health from packages

## 2022-12-15 · 0.17.5 · Update

A minor update is rolling out tonight and tomorrow

**v0.17.5**
• Added random themes with the choices: No Random, Only Tower, Only Background, Both
• Added last time saved text on cloud logout panel, and a button to force cloud save
• New text for lab research floating text that attracts more attention, like event mission goal reached
• Cleared labs when maxed to not show next upgrade value and show last value for custom labs strings
• Fixed bee wings showing on other skins

## 2022-12-06 · 0.17.0 · Note

v0.17.0 is rolling out over the next few days. Wanted to get this rolling in time for next event so some stuff I wanted in this version will come in 0.17.x soon

V0.17.0
**Labs**
• Cost for rushing labs overhauled - longer lab research times begin discounting the amount of gems it costs by a lot
• New research - Advanced target priority (Allows sorting priority instead of just picking one)
• New research - Spotlight coin bonus (tier 7)
• New research - spotlight missiles (tier 9)

**Ultimate Weapons**
• New ultimate weapons now provide 3 choices instead of 2
• New ultimate weapon: Spotlight

**Events (most available once next event starts)**
• New event bot: Amplify
• Bot upgrades for frequency
• New themes added for the next few events

**Other Gamemplay**
• Tappable gem box now can show up multiple times in a single round
• Target priority now includes "in spotlight" if spotlight ultimate weapon is unlocked

**Bugs Squashed**
• Improved reliability of events, fixed bugs like duplicate missions
• Perk auto pick bugs
• More resume round feature bugs fixed
• Black hole and coin bot showing negative coins in stats
• Translation fixes
• A lot of backend fixed and engine upgrades

Here's a chart of the lab rush cost changes

Happy tower defending!

## 2022-11-13 · 0.16.11 · Note

More minor fixes rolling out today and tomorrow regarding resume round functionality

**V0.16.11**
• Leaderboards now have weekly and monthly rankings
• fixed the UW perk not being saved on resume
• fixed round playtime not being saved on resume
• fixed demon mode not resuming if unfinished on resume
• Tournament button during active rounds not enabling on resume
• Resume round panel shows tournament tier difficulty correctly
• A few important background fixes

## 2022-11-01 · Update

New update rolling out today and tomorrow. Additionally, there's a lot of chatter on being able to adjust range research lab. There will be changes to how ranged enemies function in regards to tower range, but not until v17 as it will change things quite a bit. Just know it's on my radar

**V0.16.8**
• Event not activating 1 of the 19 missions available
• Enemies in blackholes don't receive knockback now

## 2022-11-01 · 0.16.7 · Note

V0.16.7 is rolling out the next couple days. Just some fixes. Mainly the plasma BG fixes

**V0.16.7**
• Plasma background performance improved a lot
• Orb adjuster setting saves properly now when app is closed
• Second wind visually showing it's available after resuming a round when it is not fixed
• Google billing system updated

## 2022-10-31 · 0.16.6 · Note

The resume round feature is now stable. Is available for everyone on both android and ios now, on v0.16.6. Please report bugs regarding the resume round function in the bug reports channel so I can quickly fix them, I'm sure there's a few more

Next tournament will be version locked to v0.16.3 or higher

**V0.16.6**
• Death ray not activating after resuming a round
• Golden tower not showing up in ultimate panel during round after resuming round
• Few other rules regarding when a round can be resumed

## 2022-10-28 · Update

Got another update rolling out a little tonight and over the next couple days. Big new feature is the ability to resume rounds you had when your game closes. There are some rules around it so it won't let you keep resuming and it isn't perfect. It will remember most things besides ultimate weapon cooldown times, and it will start at the beginning of the round you ended on. Works with cloud saves as well

**V0.16.4**
• Active rounds can now be resumed if app closes
• Berserker card benefit reduced slightly
• Event song unlocks allowing you to go in medal debt fixed
• Berserker damage bonus showing in workshop after rounds fixed
• Duplicate leaderboard entries fix
• Volume for track Wren lowered

## 2022-10-25 · 0.16.3 · Note

Alright, after some hot fixes, the new most current version is v0.16.3 (fully available on android, in review for iOS). Make sure to grab that one, most majorly the dmg/meter was drastically lower than it should have been above level 70 before. See if that helps range builds

Some but not all fixes and such below

V0.16.3
• Berserker card equation fixed
• Health regen NaN error
• Translations
• Damage / meter equation fixed for level 70 and above
• Health bonus from death wave max decreased from x8 to x7
• Health bonus from death wave now indicates in the upgrade description panel if it's maxed

## 2022-10-24 · Note

Other
• Projectile speed factor increased based on tower attack speed
• Upgrade buttons that can't be afforded have their text darkened
• Enemy mass raised slightly
• Enemy speed increases for wave 100 and above slowly scales up more for shorter slightly shorter rounds
• Panel for events tells player to update if needed for current event (instead of just not loading)
• Current and max level shown in upgrade detail panels
• New panel under upgrade detail showing other details such as health gained from death wave and health from berserker card (in active rounds)
• Scroll sensitivity reduced on in game upgrade panels (easier to tap buttons)
• Health regen perk benefit increased from .60 to .75 per level
• Animations for some buttons

Bugs Fixed
• Encyclopedia attack panel upgrades out of order
• Couple odd animations playing on first start of the game
• Lab upgrades for interest showing for players without interest unlocked in workshop
• When unlocking an ultimate weapon perk, remember the state (on/off) you left it in if you own that weapon
• Coins not updating when opening event panel from in round
• Tower explosion on death no showing when themes are active
• Translation fixes

I'm sure I missed some stuff, but that should be most of it

Happy tower defending

- Fudds

## 2022-10-24 · 0.16 · Update

Dearest Tower Defenders. v0.16 is beginning its rollout tonight. Expect it to be a bit slower of a rollout as there were a ton of changes made and I want to make sure it's stable. This update is focused on the general expansion of the game and mid/late game balance. A lot has changed so expect swift hot fixes and alterations as I gather feedback, a lot of changed mechanics interacting with each other. Hope you enjoy, I had fun play testing the shit out of it, but I'm sure I missed stuff.

**V0.16.0 - Overall Expansion Update**
Leaderboards
• Leaderboards for highest wave and tier now available. Higher tier always takes precedence over a higher wave on lower tier. It's a start, will evaluate what changes need to be made as it collects data and such. Maybe make is seasonal or add new rankings later

Workshop Upgrades
• A large number of upgrades had their max level increased and pricing for these new levels adjusted
• A large number of upgrade values also received exponential scaling at particular levels hit (example is damage now receives extra exponential damage increases at level 1500, 2000, 2500, etc)
• Attack damage equation adjusted for level 1000 and above to increase faster exponentially
• Attack max level increased from 5000 to 6000
• Crit Factor max level increased from 99 to 150
• Dmg/Meter increase per level decay reduced, ends at level 70 and from there is +.20% per level now (buff)
• Dmg/Meter max level increased from 99 to 200
• Bounce Shot Range max level increased from 40 to 60
• Super Crit Mult max level increased from 80 to 120
• Defense absolute scaling increased from level 300 and above
• Health Regen scaling from level 400 and above increased

Cards
• New Epic Card: Wave Accelerator
• New Epic Card: Berserker (balance of this card very likely to change after feedback)
• New Common Card: Fortress
• All cards now have a 7th level added to them
• 1 new unlockable card slot
• Health regen card buffed: 1.20 base to 1.40, increase per level from .10 to .20
• Inner Orbs distance from the tower is now absolute and not based on tower range
• Super Tower base bonus increased from 2.0 to 2.5, increase per level from .3 to .4
• Card panel re-sized to better show more cards

Ultimate Weapons
• Death wave quantity max level raised from 3 to 5
• Chain lightning damage per level exponential factor increased
• Smart missile damage per level exponential factor greatly increased
• Inner landmine damage per level exponential factor slightly increased
• Poison swamp damage per level exponential factor slightly increased

Tournaments
• Difficulty scaling for tournaments increased again to make rounds shorter (enemy health, attack, speed exponential growth factor)

Music
• One 3 new tracks by Krisu. One is unlocked instantly, 2 others available to unlock in the events shop with medals
• Music Manager Panel within themes panel available for players that unlock any theme or track once. Can toggle songs on/off, pick preference of loop or play next track in active rounds
• On game start, it shuffles track choice

Orbs
• Inner Orbs card renamed to Extra Orbs
• Color of extra orbs changed to purple
• Distance for extra orbs changed. Minimum is now a range of 6.0 from tower and max of tower range x 1.3 (performance no longer tied to tower range)
• Normal orbs distance from tower increased slightly

## 2022-10-07 · 0.15.13 · Note

v0.15.13 is rolling out today and tomorrow, just some more fixes

## 2022-09-27 · 0.15.11 · Note

v0.15.11 will be rolling out over the next couple days, focused on stabilizing and balancing events before v0.16

## 2022-09-08 · 0.15.8 · Note

More hot fixes coming tonight for android and likely tomorrow for iOS

v0.15.8
- Event mission for logins fixed, also adds days that were missed
- Mission for reach wave 60 with no cards changed to be max tier - 2 and 50 waves
- Added tile below missions showing the timer for the next missions
- Other event balance changes

## 2022-09-07 · Note

iOS 0.15.6 passed review finally. Check the store over the next 30 min, it should populate soon. This will fix event boosters for those that bought it before

## 2022-09-06 · 0.15.4 · Note

v0.15.4 will be rolling out for Android tonight and iOS likely tomorrow. I expect some other bugs for the events as we keep testing it out for its first run so thank you for the feedback. Will keep hotfixing as they come up

## 2022-09-03 · 0.15.3 · Note

v0.15.3 is out on android and rolling out for iOS today. Just some fixes and adjustments

## 2022-08-30 · 0.15.0 · Note

v0.15.0 is beginning to roll out to a super small number of people tonight, and more tomorrow. Should be fully rolled out before this weekend's tournament. Lots of stuff here, and most of the changes will be available when the first event begins, next week. Will be followed up by fixes and quick balance changes as needed per usual! Have fun!

## 2022-07-31 · 0.14.8 · Note

v0.14.8 will be live for everyone on both Android and iOS within an hour or so. Minor changes and fixes, still working on finishing v0.15. Tournaments will be locked to this version next tournament

## 2022-07-08 · 0.14.5 · Note

v0.14.5 is starting to roll out today, focused on tidying things up mostly

## 2022-07-03 · 0.14.4 · Note

v0.14.4 rolling out the next couple days. Next tournament will be version locked to this one and higher. In 14.2 and 14.3 were fixes for land mines and such.

## 2022-06-30 · 0.14.1 · Note

v0.14.1 rolling out to 30% of android users shortly. Should be fully released for everyone tomorrow

## 2022-06-29 · Bugfix

Forgot some bug fixes

## 2022-06-29 · 0.14.0 · Note

Dearest tower defenders, v0.14.0 is beginning to roll out tonight and will continue rolling out the next couple days. Lots of changes so expect some swift hot fixes and changes as I gather data on it.

More to come

Happy tower defending

## 2022-06-04 · 0.13.14 · Bugfix

v0.13.14 rolling out today and tomorrow, mostly bug fixes but also a couple requested changes

## 2022-05-29 · 0.13.12 · Note

v0.13.12 rolling out over the next few days to make sure the new cloud save is stable. Gave missiles and inner mine ultimate weapons some more love

## 2022-05-22 · 0.13.9 · Update

v0.13.9 - Small update with fixes and quality of life upgrades. More translation fixes across the game as well. Partially rolled out to android, ios coming soon

## 2022-05-13 · 0.13.8 · Note

v0.13.8 - This one is going to roll out over the next few days on iOS to make sure it's stable. Proud to announce a new cloud save for iOS users, please let me know how it functions for you. Once this looks stable, this more robust cloud system will be used for android as well to allow better cross platform play (move from ios to android to bluestacks, whatever). Probably going to start rolling out to android tomorrow for those other fixes there

## 2022-05-07 · 0.13.6 · Note

v0.13.6 is now live for everyone on both Android and iOS. Focus was fixing bugs and crashes as well as rebalancing a lot of upgrades, perks and ultimate weapons. There's still more to be done to bring the other ultimate weapons fun bonuses similar to death wave's health per kill to both buff them further and fix the issue where players wouldn't want enemies dying from other weapons other than death wave.

Also snuck in an extra perk for game speed increases, right now it can only show up once per run but that may change

## 2022-04-23 · 0.13.4 · Note

v0.13.4 is live for android, in review for iOS. Some quick balance changes and fixes for perks

## 2022-04-22 · 0.13.3 · Bugfix

v0.13.3 is live on android, in review for iOS. Between 0.13.0 and 0.13.3 were bug fixes for perks, bug squashing for existing text translations, and new translations for a lot of content that was added after the initial translation was done (lab description, new cards, perks, new upgrades, etc). Still a bit more to translate like ultimate weapon descriptions though

## 2022-04-19 · 0.13.0 · Update

v0.13.0 will be rolling out today, tomorrow and the next day most likely. iOS towards the tail end of that. It's a big update, so I will be listening to feedback closely!

## 2022-03-30 · 0.12.2 · Update

v0.12.2, minor update will be rolling out mostly tomorrow and the next day

## 2022-03-19 · 0.12.0 · Note

v0.12.0 will be rolling out mostly tomorrow. Utility upgrade additions will be a focus, will wait to hear on balance of it and likely make changes as usual. Same with the new intro sprint card so expect changes to both

## 2022-03-06 · 0.11.0 · Note

v0.11.0 is rolling out today and tomorrow for android, is already live for iOS. Focus was on adding some new cards to the mix

## 2022-02-20 · 0.10.0 · Note

v0.10.0 Rolling out today and tomorrow, iOS likely tomorrow

## 2022-02-14 · 0.9.0 · Note

v0.9.0 is rolling out tomorrow to android and hopefully iOS

## 2022-02-02 · 0.8.0 · Note

v0.8.0 is rolling out over the next couple days. It will be version locked for this weekend's upcoming tournament so long as the rollout goes smooth.

## 2022-01-26 · 0.7.8 · Note

v0.7.8 Rolling out today and tomorrow. Focus was improving game performance and squishing some bugs. Late game players should see a large decrease in lag

## 2022-01-21 · 0.7.5 · Note

v0.7.5 Rolling out tonight and tomorrow. Added a lab research category for Ultimate Weapons. Must reach tier 7 or higher and own the ultimate weapon to unlock the lab research for them
Lab Expansion for Ultimate Weapons

## 2022-01-18 · 0.7.2 · Note

v0.7.2 will be rolling out to everyone today and tomorrow. Focus was on expanding the lab out. Some backend code was changed to allow for easier additions to the lab to be made in future updates now

Back to [Game Patch Notes](Game-Patch-Notes).

---

_Read from `PATCH_NOTES` in `@beardedunicorn/thetowersdk/knowledge`. Game data as of v29.2.0._
