> _Generated from the data in the [thetowersdk repository](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main), game version v30.0.0. Edits made here are overwritten on the next push._

# Game Patch Notes 2025

## 2025-12-22 · 27.3.2 · Update

**v27.3.2 Patch Notes - December 22, 2025**

Here are the notes for the patch rolling out shortly.

- Fixed a bug with the Random Ultimate Weapon perk causing auto-pick to choose an already owned Ultimate Weapon
- Small fix for the web store free gift link to auto scroll to the free gift section

## 2025-12-18 · Note

**Changelog**

Gameplay
* Added one more Card slots that cost gems (10,000)
* To avoid future Wall tunneling issues, the tower is now immune to all damage except from Vampires while the Wall is active
* Enemy Level Skip Reduction has been renamed to Skip Reduction. In addition, it's impact on stats will now be visible in the utility workshop tab during a run.
* Added functionality for Second Wind to spawn the Wall, invulnerable while the Second Wind timer is active
* Added a 15 second period of invulnerability to Nuke activation
* Changed the behavior of the Damage Reduction node in the Vault to not be applied while Intro Sprint is active
* Improved behavior of Critical Coin Card so it always applies to Black Hole and Thorns
* Increase the number of Fleets for ending long runs (one additional Fleet every 1000 waves after first wave instance)
* When Fleets are introduced at later waves, only one Fleet will drop rewards in that wave even if multiple Fleets are present
* All 3 enhancement discount labs have had their formula changed from cost / (1 + %) to cost * (1 - %)
* Primordial Collapse no longer provides double benefit on the Wall and projectiles

**UI**
* Added the functionality for players to hide pop-up confirmations for the rest of the session
* Added a Pulsar Harvester stat to the Boss Breakdown that displays the amount of Level reduction applied instead of only the damage dealt
* Change "End Round" button in the in-run menu to "Exit Battle", adjusted pop-up messaging
* Added functionality for all menus to be viewable (but unchangeable) while mid run
* The boss stats menu will now always show the health (and subsequent stats) of the most recently spawned boss.
* Improved visual positioning of Card description in the Card selection screen

**Other Changes**
* Rewrote the Golden Tower VFX from scratch to improve performance
* Add behavior for unclaimed Guild rewards to be mailed to your inventory
* Added the Support button to the Login panel

**Bugfixes**
* Fixed an issue where notifications for tournament do not show up
* Fixed an issue where your Tournament ranking displays wrong rank in reward declaration
* Fixed an issue where the "Pick a Perk" prompt persists when perks are still exhausted
* Fixed an unintended interaction with Pulsar Harvester and Orbital Augment, where equipping both OA and PH would reduce the damage of OA unintentionally
* Fixed a visual issue where the Lab notification bubble appears before a player has unlocked Lab

**Holiday Featured Module Banners**
We are excited to share that for the next month, we will be doing featured module banners for each module type! Each week, we will be featuring one module type (like Cannon), and increase the drop rates for all Epic modules of that type. Here’s the timeline:

<t:1766361600:f> to <t:1766966340:f> will feature Epic Core Modules
<t:1766966400:f> to <t:1767571140:f> will feature Epic Cannon Modules
<t:1767571200:f> to <t:1768175940:f> will feature Epic Generator Modules
<t:1768176000:f> to <t:1768780740:f> will feature Epic Armor Modules

Happy Defending!

## 2025-12-18 · 27.3 · Update

**V27.3 Patch Notes - December 18, 2025**

(Two Parts)

Hello Tower Defenders! We are rolling out our last minor update of the year now on Android, with iOS rolling out within the next day. This build should be fully available to everyone tomorrow. Here’s a look at the changes:

**New Toggles Menu**
We have added a new "Toggles" menu to replace our current "Hit Texts" button in the Settings. Some existing buttons, such as 120FPS and Cinematic of Idle have moved into this menu, while Sound and Music will remain in the Settings menu. Here is a look at our current list of toggles:

* Added Auto Pause in Menus
* Added Stone Confirmation
* Turning off this toggle will remove the confirmation for stone purchases that costs 100 stones or more
* Added Gem Confirmations
* Same as Stones, but for Gem purchases equal to or greater than 200
* Added Ranged Enemy Shooting Line
* Added Show Cinematic Gems
* Added Brighter Spotlight
* Auto Restart has been removed from the end of round screen and added to this section for players who have unlocked this Vault upgrade

**Lab Improvements**
We have made some improvements to our Labs UI. To start, we made the lab sliders into actual sliders! Setting values has become easier, with an - and + symbol on either side to make incremental changes. Additionally, we've added a new Slider filter to the Research selection screen so you can see all labs that have sliders.

Additionally, we have fixed an issue where some longer researches were not ticking properly. This was a floating point number issue that was only apparently in some instances.

**Tournament Adjustments**
We are adding two new permanent battle conditions to tournaments, and adjusting our old Enemy Level Skip Reduction BC from all tournaments. Additionally, we are making tier scaling adjustments in Champions and Legends. Let’s dive into the changes:
**Skip Decay**
Description: Enemy health and attack level skip chances are reduced by [VAL]% every [N] waves.

VAL starts at 1% and is the value that the generic Battle Condition Reduction lab will impact. N is the number of waves it takes between activations of the BC, and this is what the level of the BC will impact.

Finally, the level of the BC will change based on the tournament league and not increase in strength during the run, similar to how More Bosses works.

- Legends: Level 80 => Every 20 waves, lose 1% from ELS
- Champion: Level 60 => Every 40 waves, lose 1% from ELS
- Platinum: Level 40 => Every 60 waves, lose 1% from ELS
- Gold: Level 20 => Every 80 waves, lose 1% from ELS
**Skip Reduction - Multiply**
Description: Enemy health and attack level skip chances are multiplied by x.[VAL]

This new Battle Condition will be impacted by the existing Enemy Level Skip Reduction Lab (which has been renamed to Skip Reduction Lab).

VAL is impacted by both BC labs (generic and specific) and is tied to the level of the Battle Condition:

- Legends: Level 55 => multiplied by x0.45
- Champion: Level 40 => multiplied by x0.6
- Platinum: Level 25 => multiplied by x0.75
- Gold: Level 10 => multiplied by x0.9

**Removing Enemy Level Skip Reduction**
The previous ELS Reduction BC has been rebranded to Skip Reduction - Subtract. It has been removed from all tournaments. It will remain untouched on the normal tiers it was already a Battle Condition for. The Skip Reduction lab will still impact this Battle Condition

**Tier Scaling**
Finally, we are changing the tier scaling in the Champions and Legends league. The tier scaling will change from [1/3/5/8/11/14] to [1/3/5/8/12/17]

## 2025-12-01 · 27.2.2 · Update

**v27.2.2 Patch Notes - Monday December 1, 2025**

Hello Tower Defenders! We have a new build going out on Android shortly, with a full roll-out shortly after. Here is a look at the upcoming changes:

**Lab Refactor**

We have reworked our entire lab system! This change should address many outstanding lab issues, notably regarding offline lab speedup progress. This adjustment is fully internal, and does not have any functionality or UI changes.

**Orbital Augment Adjustments**
The Orbital Augment module has been adjusted to specifically try and remove infinite runs:

Adds [2/4/6/8] orbiting Electrons around the tower. Each Electron deals damage equal to 15% of the enemy's remaining health (quarter effective against Bosses and Fleets)

**What does this mean?**
This change will stop players from using Orbital Augment as the sole means to kill enemies. However, it will also make the module way stronger against more enemy types. Let's walk through some examples of what this might look like for different enemy types:

- **Basics** (1x wave health): The first hit will deal 15% damage, the second 12.8%, and so on. Previously, it was 10% per hit. This new formula is stronger until 7 Electron hits
- **Tanks** (4x wave health): The new module works the exact same way for Tanks as it does for Basics. Previously, it was 2.5% per hit. This new formula is stronger until 40 Electron hits
- **Bosses** (20x wave health): The first hit will deal 3.75% damage, the second 3.6%, and so on. Previously, it was 0.5% per hit. This new formula is stronger until 200 Electron hits
In addition to the changes, we have also worked on a fix to the Electrons desyncing as a result of a longer game session. We have also added Electron Damage in the stats panel.

**Fleets at Higher Waves**
We are now adding fleets to all tiers. Tier 1 will have Fleets starting at wave 15,000, and each subsequent tier will have Fleets appear 250 waves earlier (T2 = 14,750, T3 = 14,500, etc). Once they appear, they will spawn every 100 waves.

We are continuing to develop systems that make the higher waves at each tier more challenging. There was a section in today's Monday Morning Announcement about TTG's stance on Infinite Runs. Additionally, in the next few updates, we will aim to improve tournament run length. We want to ensure it remains competitive and fun, while reducing its duration overall.

**Changelog**
- Implemented a lab refactor to resolve issues including offline research syncing
- Adjusted Orbital Augment’s description and gameplay:
- Adds [2/4/6/8] orbiting Electrons around the tower. Each Electron deals damage equal to 15% of the enemy's remaining health (quarter effective against Bosses and Fleets)
- Fixed an issue where Electrons would desync over the course of a longer run
- Added Electron Damage to stats panel
- Added Fleets to all Tiers at higher waves
- Adjusted the Stone Pack offer to feature icons instead of text
- Fixed a UI issue where the “Game Paused” message overlaps in some menus
- Fixed a UI issue where the the Milestone Pass description did not indent into a new line, making the description too small
- Fixed an issue were enemy mass did not fit in the Info Panel screen
- Fixed an issue where the new Support panel unpauses a paused run
- Adjusted the date displays in Battle History and tournaments so it correctly localizes to the player’s region

## 2025-11-20 · 27.2.1 · Hotfix

**v27.2.1 Patch Notes**

Hello Tower Defenders! We have just released a hotfix to improve our in-game Support button.

We are working on another update that will go live within the next few weeks. That update will include the previously noted lab refactoring, as well as improvements to Orbital Augment's Electron syncing. Happy Defending!

## 2025-11-17 · 27.2 · Update

**Patch Notes - v27.2 - November 17, 2025**

Hello Tower Defenders! We are rolling out a minor patch now on Android, and this update should be fully available to everyone tomorrow, before the tournament starts.

*Here is a look at the upcoming changes:*

**In-Game Support Ticketing**
We have added a new Support button in the in-game Settings menu. When issuing a ticket, your player ID and linked email will automatically be populated. From there, you can select your issue type, add in a subject line, and include a description of your issue.

**Battle History**
This update expanded the functionality of the Battle History feature, allowing you to delete entries. The first time you navigate to the Battle History page after updating, you’ll see a new information panel. To delete entries, press and hold on any entry, check the box next to entries you wish to remove, and press Delete to confirm.

**Note**: This will not pull past Battle History logs to populate back up to the maximum of 20 entries.**Leaderboard Reset**
We fixed a bug where the newest tiers were not populating correctly in the in-game leaderboard. This change will be visible with a leaderboard reset. We plan to reset the leaderboard before the tournament when the build has fully rolled out.
**Changelog**
- Added a 20 gem incentive for linking your player account.
- If you’ve already linked your account, you’ll be rewarded the gems automatically!
- Added a new behavior to delete entries in the Battle History. (See above for details.)
- Added weekly free gem gift on the web store, in addition to the daily in game free gems.
- Updated the in-game info for Guilds to include information about Token expiry and the gem conversion.
**Bugfixes**
- Fixed an issue where opening a card while also tapping to change menus soft-locks your game, forcing an app restart.
- Fixed an issue where the Wall still occasionally allowed enemies to tunnel through.
- Fixed an issue where the Nuke card shows an incorrect number of waves before recharging in the lab selection view.
- Fixed an issue where Target Priority did not correctly target Protectors.
- Fixed a visual bug in the Shatter screen displaying overlapping text when the shard quantity surpassed 1,000.
- Fixed an issue where Ranged enemies can hit the Tower through the wall.
- Fixed an issue where the Respec button would not appear if a player navigates to the Workshop, and the Enhance tab was the landing page.
- Fixed an issue where the “Lab Open” notification bubble disappeared.
- Fixed an issue where module substat text was not auto-adjusting its size in some languages.
- Improved Leaderboard information to include Tiers 19, 20, and 21.
- Fixed a bugged interaction where Scatter children did not interact correctly with the Commander’s buff radius.

## 2025-11-11 · 0.8.3 · Note

v0.8.3

## 2025-11-11 · 0.5.0 · Note

v0.5.0

## 2025-11-06 · 27.1.4 · Hotfix

**V27.1.4 Patch Notes**
Hello everyone! Thank you for your patience. We're here with a hotfix update:
**Changelog**
- Implemented a fix for the Scatter children tunneling through the Wall
- Fixed a visual bug where Orbital Augment's icon stretched in some menus
- Fixed an issue where some players could set their workshop multipliers in a run without the lab unlock
**On the Horizon**
We have two minor updates (V27.2 and V27.3) planned for the rest of the year, one for stability and improvements, and one for community requests. One thing to look forward to in the next update is a lab refactoring, including a fix to lab speedups not automatically restarting while offline.

As the year comes to a close, we have expanded our support and hired a QA lead. Our hope is to ramp up our new teammates so we can start the new year off with bug-free and fun updates. Thank you for your feedback and patience, we hear you and appreciate you.

Thanks, and Happy Defending! :Muse:

## 2025-10-30 · 27.1.3 · Update

**v27.1.3 Patch Notes - October 30, 2025 - New Module - Orbital Augment**
Starting 00:00 UTC on Monday, November 3, players will see a Featured Banner for our newest Module: Orbital Augment.
This banner will run for two weeks. A week later (November 24, 2025), this module will be added to the standard banner. It is the final module of the current release of 4 new modules.
Orbital Augment adds [2/4/6/8] orbiting Electrons around the tower. Each Electron deals damage equal to 10% of wave health to any enemies they hit.

**FAQs:****Are these the same as orbs?**
- No. There is zero overlap between orbs and electrons. None of orb speed, coin bonus, or orb module effects will apply to electrons. They are a brand new, and distinct, feature.
**Does this module affect *gestures to every enemy in the game*?**
- Yes. Electrons do damage to all *gestures to every enemy in the game* enemies.
**Is there hit text for electrons?**
- Yup! It only shows up when you’ve got the Orbital Augment equipped. No augment, no party.
**What if I keep an enemy around for several waves? Does the amount of damage dealt increase?**
- Nope! The damage is locked to whatever the wave health was when that enemy popped in. It’s set in stone.
**I have other questions!**
- Perfect! Once it is live, go ahead and give it a peek to see how it plays out for you specifically.

**Known Issues with this module:**
Pulsar Harvester is currently reducing the damage that Electrons do (proportional to the number of de-levels). We are aiming to fix this in the next update.
--------
**Bug Fixes:**
- Fixed hit text not displaying correctly in certain situations.
- Fixed Scatter behavior.
- Fixed outdated Summon description text.
- Fixed issue where Elite spawns reset on game resume.
- Fixed IAP price not correctly localized.
- General stability improvements and cloud save fixes.
**Coming Soon (tm)**
- Offline Lab progress with boosters is still a work in progress! We’re also cooking up some bigger overhauls to squash extra bugs and make the whole thing way easier to maintain down the line.

## 2025-10-14 · Update

Hey everyone,

**Update 27.1.2**

Update is now available to everyone on both android and iOS. It should start populating the stores shortly. This update is only to address the crashes on some devices

If you're still facing crashing or loading issues on the newest update, please try reinstalling the game. But make sure you have your account linked and know your account information to get logged back in. We think players that were affected by this earlier, may need to do this even on the fixed version, but then should be good going forward

Again, sorry for the stability issues. This update was meant to be small quality of life updates/fixes while prepping the new guild season and events. We will be slowing down for the next couple months to spend more time on the basics, ongoing small requests, and stability.

Please keep the feedback coming and let us know if you're still seeing crashing or stability issues. Hope you enjoy some of the fun additions that made it in though!

## 2025-10-10 · Bugfix

**Bugfixes**
•    Implemented a fix where game speed was set to 1x after spending at least 2 minutes in a menu while in battle (conditional on when a lab is boosted)
•    Implemented a fix for workshop mines using ILM radius and radius labs for the size of its explosions
•    Fixed an issue where the Fetch chip was not showing its graphical effect when the ability triggers
•    Fixed an issue where Tiers 19, 20, and 21 were not visible on the player profile
•    Fixed a visual issue where the Area of Effect mastery displayed incorrect rounding
•    Fixed an issue where Wall Thorns were not affecting Saboteur in the same way that normal thorns affect Saboteur
•    Fixed an issue where Amplifying Strike was not triggering its attack bonus immediately after its ability is triggered, leading to a syncing issue and the boost being calculated later than expected
•    Fixed a visual issue where Area of Effect Mastery Lab was incorrectly rounding
•    Fixed an issue where Lab Missions were not tracking properly for Event progress
•    Fixed an issue where Auto Lab renew was not initiating when the game is closed
•    Fixed an issue where the Orb quantity substat was not flooring properly
•    Fixed an issue where Elite Spawns stat would reset on game resume in the game stats
**UI Bugfixes**
•    Fixed a UI bug where "Auto shatter new common modules" text box was short in our French localization, which left out important information
•    Fixed a UI bug where “Total Coin Bonus” on the Battle screen was off center
•    Fixed an issue where Death Wave Quantity in the tooltips was displaying an inaccurate number when considering Assist Module bonuses
•    Fixed a UI issue where the game sometimes failed to return to the Battle page after navigating from the Store page
•    Fixed a UI issue where the Guardian chip preview was misaligned on large Android tablets and iPad devices within the Guild menu
**Upcoming Featured Banner**
As a reminder, Restorative Bonus will be featured on October 13th, 2025 at midnight UTC and will continue until October 26th, 2025 at 11:59pm UTC. After a week long break, we will be featuring our final module of this cycle.

The fourth module will be featured from November 3rd, 2025 at midnight UTC to November 16th, 2025 at 11:59pm UTC. Restorative Bonus will be added to the Standard Banner on November 3rd.

## 2025-10-10 · 27.1 · Update

**V27.1**
Buckle up pals, our first minor update after V27 is here! We’ve got a brand new Guilds season (with a spooky little twist), some shiny new features, and a quick recap of all the changes rolling out with this patch. Let’s get into it!
**Guilds Season 5**
A new Guild season rises from the shadows! Season 5 officially starts Monday at midnight UTC - just in time to match the Halloween vibes. This one’s rocking a slightly spooky theme and a brand new chip to earn.
**Summon**
The new Summon chip makes its debut in the seasonal Guild store when the new season kicks off.
Summon: Summons two enemies every second. During the summon duration, all enemies killed provide receive a cash bonus.
**Battle History**
Players will now have access to Battle History, which was added to the More Stats lab. This includes your normal runs as well as tournament runs. Once unlocked, it will appear on your Battle menu as well as in your in-run settings.
**We’ve also added some additional stats to the End of Round screen:**
•    Coins per Hour
•    Enemies killed in Spotlight
•    Enemies tagged by Death Wave
•    Enemies killed in Golden Bot
**Stone Pack Visibility**
We've added the in-game Stone Pack deals into the Store. After V27.1 is fully rolled out, Stone Pack Sales will be adjusted to run for 14 days and run back-to-back instead of only running for 3 days every 2 weeks. The purchase limit will be unchanged. In other words, the amount of Stone Packs you can buy in a 2 week period will still be the same as before, but the availability window to purchase them will be extended.
**Changelog**
•    Added a "Buy 10 More" option for Modules and Cards
•    Added the functionality to increase level of Modules by 1/5/10/50/100
•    Increased the held Daily Missions from 6 to 8
•    Changed Assist Module bonuses from being additive to being multiplicative (a sizable increase in power)
•    Added improvements to the visual legibility of the Ally chip when activated
•    Added a notification bubble when a Guild chest is ready to be claimed
•    Changed Orb Hits stat to Enemies Hit by Orbs for more accurate stat tracking
•    Added “Summoned Enemies” stat for new Summon chip
•    Adjusted scaling for some early and mid-game tiers to their values prior to V27
•    Decreased the Auto Retry timer from 300 seconds to 100 seconds

## 2025-09-12 · 27.0.6 · Hotfix

**V27.0.6**
Hello Tower Defenders! Another hotfix is beginning to roll out now on Android, and should be fully available to everyone tomorrow. Here are the changes:
**Changelog**
- Fixed an issue where the Armored Enemies Battle Condition had different behavior for normal attacks and lightspeed attacks
- Fixed an issue where the Primordial Collapse module was not applying the correct damage reduction to Ray or Overcharge enemies
- Fixed an issue where lab boosts timers displayed a longer boost time than expected
**Upcoming Featured Banner**
Next, we will be featuring a new Cannon module next week:
**Amplifying Strike:** Killing a boss or elite enemy increases Tower damage by 5x for [5/11/18/26] seconds.

The Amplifying Strike Featured Banner will go live on September 15th at 0:00:00 UTC for a two week duration. The previously featured module banner, Primordial Collapse, will join the other modules in the Standard Banner at the same time.

Happy defending! :Muse: :tower:

## 2025-09-07 · 27.0.5 · Bugfix

**V27.0.5**
Hello Tower Defenders! Thank you for your patience. This patch is beginning to roll out now on Android, and should be fully available to everyone tomorrow.

Here is the list of bugfixes:
- Fixed an issue where Tanks were not affected by Black Hole once their Ultimate condition ends
- Improved the expected behavior of the Primordial Collapse module not applying damage reduction to the expected enemies

We are still investigating the fix for the Armored Enemies BC having different behavior for normal attacks and lightspeed attacks. Additionally, the improvement to the Primordial Collapse module sees a correct damage reduction to Bosses and Scatters, with some inconsistencies to other special enemy types. We are working hard to release a new hotfix next week with these changes.

With that in mind, the Primordial Collapse Featured Banner is still live for one more day. The next Featured Banner will go live on September 15th, 2025 at 0:00:00 UTC. When that happens, Primordial Collapse will enter into the Standard Banner.

Thanks again everyone! :tower:

## 2025-09-04 · Update

**Update 27.0.5 - Pre Notes**

Hey Tower Defenders,

Since there's a lot of questions around where the focus is right now on fixing some of the most impactful bugs. Here is what is currently planned for release by Friday's tournament. I want to preface this with the fact that we're still actively testing these fixes, so the worst case scenario is missing that date we intend for release, or maybe a fix not going through.

Some of these bugs took a bit to track down and test our fixes, so I apologize for not speaking up on them earlier. I did not want to spew any information that may have been incorrect

**27.0.5**

- Bugfix for Tanks not being affected by BH once their Ultimate condition ends

- Bugfix for Primordial Collapse module not applying damage reduction to expected enemies

- Bugfix for Armored Enemies BC having different behavior for normal attacks and lightspeed attacks

Specifically, fixed the behavior where the new attack speed refactoring was ignoring everything, including knockback, chain lightning, and rend armor

Now this behaves similarly to the pre-refactoring behavior, as well as the current non-lightspeed behavior

After these fixes, we are spending a large portion of this update cycle on simply improving the health of the game and addressing some of the long term issues, though we still have a lot of more interesting core content in the works

Final notes will go up when the update begins to rollout to players

PS: I did enjoy seeing tournaments get shaken up a lot though...

## 2025-08-24 · 27.0.3 · Update

**V27.0.3**
Hello Tower Defenders! We're back with another set of patch notes:
**Changelog:**
- Added Fleets to Legends tournaments
- Increased the spawn cap for each Elite type
- Adjusted behavior to prevent the swapping of cards during a Fleets wave, similar to Boss waves
- Adjusted Fleets spawn behavior so it can appear at any time during their spawned wave
**Bugfixes:**
- Fixed a bug where players were getting stuck at 10% after showing offline
- Fixed a bug where players could only see up to 130 relics when editing their profile
- Fixed a bug in the Auto Merge UI menu where the displayed rarity did not match the actual rarity of the displayed module
- Fixed an issue where enemy mass increases would include skipped waves, which negatively impacted its expected mass
**New Featured Banner**
Our upcoming Featured Banner will highlight our newest Core module:
> **Primordial Collapse**: Spawns one additional Black Hole. Damage from enemies within a Black Hole is decreased by**50%/55%/65%/80%**.

This banner will go live on **August 25th at 0:00:00 UTC**. Primordial Collapse will be featured for two weeks, and then Featured Banners will take a one week break. The second new module will be featured on**September 15th at 0:00:00 UTC**. When this happens, Primordial Collapse will join the other modules in the Standard Banner.

Happy defending! :tower: :Muse:

## 2025-08-17 · 27.0.2 · Note

V27.0.2 is rolling out now. Should be fully available by tomorrow. Jumped on the most consequential and quick things we could send out. Will be working on a more comprehensive set of fixes next week while we gather data

- knockback not activating intermittently
- lab speed duration timer fixed
- card mastery maximum requirement bug
- instances of broken battle scenes
- other crash or start up issues

Enjoy!

## 2025-08-14 · Note

**UI Improvements**
- Added a new New Death Wave - Death Ring Damage UI indicator
- Allow players to copy end of Round stats to clipboard
- Added enemies hit by orbs to End of Round screen
- Added total keys earned to main stats page
- Added notch adjustments for Android devices
- Fixed an issue where navigating to the stats panel for the first time in a round would set the view in the middle of the screen, instead of the top
- Improved cell display values in Currency screen
- Improved typos and missing info in End of Round stats, including an improvement on total coin earned
- Fixed an issue where Chrono Field Cooldown incorrectly labeled as “Duration” in auto reroll ban panel
- Improvements for iPad aspect ratios
- Fixed an issue where reroll dice drop text gets larger the longer the game is running
**Performance and Cloud Saves**
- Removed cache of video ads if a player owns Disable Ads pack
- Improved Firebase warning messages
- Improved user flow when trying to login using an incorrect password
- Improved issue where lab boost timers would drift
**Quality of Life**
- Implemented Lab Speed Up Auto Queue
   - Lab Speed Up can now be queued up, reading the multiplier and duration set in the Speed Up menu
   - Lab Speed Ups only tick down while a lab is in progress
- Added purchase confirmation for upgrades that cost >= 500 stones to help reduce misclicks
- Added confirmation button to all x10 purchase options (Cards and Modules)
- Added in sampling music to the shop
**On The Horizon**
With the release of V27, we’ll be taking time to assess and expand existing systems. We look forward to expanding Guilds content for Season 5, taking another pass at refining events, and optimizing our game settings (battle history, anyone?) A bit further into the horizon, we’ll be taking a look at the main gameplay loop. One of our goals is to make gameplay cash more impactful for late-game players.
**Note of the Future of Guardians**
Guardians and Guardians Chips were designed as an accessible feature that all players can access through Guilds, and can be upgraded through consistent effort. As the Guilds feature expands, we want to explore the future of Guardians, including how to make Chips evolve with the player as they progress through the game.

## 2025-08-14 · Note

**Guardians**
We have two changes to existing Guardian chips:
**Ally**
The Ally chip has a reworked ability: Converts an enemy into an Ally Recovery Package that can heal the Tower beyond the basic Maximum Recovery amount. It’s three values have changed to Recovery Amount, Max Recovery, and Cooldown.
**Bounty (previously Steal)**
Steal has been renamed to Bounty and given an adjustment to its ability: Tower Guardian places a bounty on nearby non-common enemies, causing them to grant more coins on death.
**Attack Speed Refactor**
We have refactored how attack speed functions to improve its calculation across all game speeds, and to allow for infinitely high attack speeds. This change includes an improvement in attack speed performance at higher game speeds.
**Changelog****Gameplay**
- Added ability for Black Hole Coin Bonus to apply to all enemies that die inside of Black Hole, even if Black Hole has no effect on them
- Added new levels to Bots
   - 10 levels for Amplify Bot’s Bonus and Duration
   - 10 levels for Golden Bot’s Bonus and Duration
   - 10 levels for Flame Bot’s Damage
   - 5 levels for Flame Bot Damage Reduction
- Implemented diminishing returns for Pulsar Harvester’s level reduction at 100 levels
- Adjusted Inner Land Mine’s quantity calculations to accommodate for a greater number of ILMs
- Implemented an adjustment to enemy mass, where enemy mass increases by 4% each wave they are alive
- Adjusted Elite spawning logic so each Elite has its own spawn cap
- Increase Enhancement level caps
   - __Attack:__
    - Damage, Rend Armor, Critical Factor, Damage/Meter, and Super Crit Multiplier increased by 100
    - Attack Speed increased by 75
   - __Defense:__
    - Health, Health Regen, Defense Absolute, Land Mine Damage, Wall Health, and Orb Size increased by 100
   - __Utility:__
    - Cash, Coins, Cells / Kill, Recovery Package increased by 100
    - Free Upgrades increased by 50
    - ELS increased by 10
- Improved knockback performance
- Added 10 more levels to Damage Slider in Harmony Tree
- Improved enemy spawn to work regardless of lag
- Improved orb speed formula
**Battle Conditions**
- Added ELS Reduction to Tiers 14-21
- Adjusted existing Battle Condition levels in Tier 14-18
- Removed Elite’s Ultimate at Tier 18, and replaced it with three new Ultimate Battle Conditions for Elites:
- Scatter Ultimate: Scatter children have x% more health
- Ray Ultimate: Ray shoots x% faster
- Vampire Ultimate: Vampire drains x% faster
- New Battle Condition in Tier 21: Mass Enforcement: Surviving enemies mass increases by {x}% per wave they are alive
**Tournaments**
Tournaments have become too long from the many months of power creep. We are aiming to shorten them a considerable amount so you don’t feel obligated to dedicate a whole day to each tournament
- Added ELS BC to Gold, Platinum, and Champion leagues
- Adjusted ELS BC in Legends league
- Added Fleets to Legends league
**Bugfixes**
- Change lab invincibility to start from the beginning of the rebuild animation, so it's impossible for an enemy to kill the wall before the invincibility starts.
- Fixed a bug where bosses ignored occasional Inner Land Mine stun
- Fixed a problem where boss bar sometimes go negative
- Fixed an issue where Fast Ult Battle Condition makes bosses ignore Inner Land Mine at 1x speed
- Fixed an issue where Guardian’s Attack ability drifts
- Fixed an issue where Ray sometimes pauses outside firing range
- Fixed an issue where Chrono Jump did not affect the mines from Space Displacer
- Fixed an issue where auto merging modules would miss one Bounce Blitzer

## 2025-08-14 · 27 · Update

**V27 Update**
Hello Tower Defenders, it's update time! Let's dive into the new content:

Rollout begins today with the goal to have it to 100% of players by 11 AM CST tomorrow

**New Enemy: Fleets**
A new enemy type has invaded higher tiers! Fleets is a new enemy type that spawns in Tiers 14 and up. This new enemy type has a large amount of health bring a new challenge to battles. Fleets approach your Tower with a group of enemies, and are not impacted by direct targeting. Fleets spawn less often at lower tiers, and more frequently at higher ones.

We’re introducing three enemy types under Fleets:

**Commander**: A passive unit that stays outside of the Tower's range, empowering enemy health within its area of effect.**Overcharge**: An attacker that stops outside of the Tower's range, shooting a returning projectile that doubles its power with each subsequent hit.**Saboteur**: A specialized unit that latches onto the Tower, disabling a random UW on impact and restoring the UW when it is defeated.**New Tiers**
We have added Tiers 19, 20, and 21 into the game. These new tiers are paired with new milestones and a stronger presence of Fleets. Here’s a look at the new content available:
**New Card**
The newest card, Area of Effect, increases AOE damage to specific sources: Inner Land Mine, Poison Swamp, Smart Missile, Flame Bot, and Land Mine. Area of Effect Mastery increases the range of all damage area of effects, and unlocks additional research.

This card is unlocked as a mastery reward at Tier 20. Additionally, the prerequisites for unlocking Card Mastery stays at 30 maxed cards, so your access to Card Mastery is not impacted by new milestone content.
**Assist Modules**
The Assist Modules feature unlocks as a milestone reward in Tier 19, Wave 40. Players can spend stones to unlock an Assist Module slot for each module type. When an Assist Module slot is unlocked, you can equip a module that matches that slot type.

Assist Modules maintain their Main Effect, Unique Effect, and Substats at a reduced efficiency. You can increase the efficiencies of these values with stones and through lab research (unlocked Tier 19, Wave 50). You won’t be able to equip modules that share the same name.
**New Labs**
We have a number of new labs available as milestone unlocks, including:
- Enhancement Coin Discount labs for Attack, Defense, and Utility
- Attack and Health labs for Ray, Vampire, and Scatter
- Ranged Enemy Range lab (added at Tier 13, Wave 80)
- Assist Module labs for Substat and Bonus efficiencies across all four types
- Four groups of Battle Condition Reduction labs, reducing the effect of specific Battle Conditions by a percentage.
**Modules**
Assist Modules have introduced another layer of power to your Tower’s build. As such, most Modules have remained unchanged. One Module, however, was due for a revision:
**Om Chip**
Om Chip has a new Unique Effect: “Spotlight will rotate to focus a Boss. Bosses reflect the light around it to nearby enemies, increasing by **x2/x4/x7/x15**the damage they receive”
**New Modules**
We have several new Modules being added to the game. The first module will be available in the Feature Banner on <t:1756166400:f>

Featured Module Banners will have a** two week duration, followed by a one week break**. When the next Featured Module Banner goes live, the previous module will enter into the Standard Banner.

## 2025-07-12 · 26.5.3 · Hotfix

**v26.5.3 Hotfix**
- We made the game allow initialization even when IAP plugin can't start, so those that live in countries with this issue can still play.
- If you have that issue, remember the [Webstore](https://store.techtreegames.com/thetower/) should still works in this situations.

## 2025-07-10 · 26.5.2 · Hotfix

**v26.5.2 Hotfix**
- Fixed the root of most save rollback issues when changing devices.
Game will be version locked to this update soon.

## 2025-07-08 · 26.5.1 · Hotfix

**v26.5.1 Hotfix**
- Fixed an issue where Event Boost extra medals weren't being applied correctly to the Event progress bar. This will be retroactively fixed for those who experienced the issue.

## 2025-07-07 · 26.5 · Update

**V26.5 Patch Notes**
Hi Tower Defenders! Our newest update is rolling out. This update does not feature big gameplay changes, however we have made improvements to our internal systems. These changes will help us deliver an improved cloud save experience to players, while also upgrading our support capabilities:
- Improved the backend purchasing system
- Implemented fixes to reduce cloud save rollback issues
- Improved internal analytics

Happy defending! :tower:

## 2025-06-30 · 26.4.1 · Hotfix

**26.4.1 Hotfix**
- Fixed Party theme not working properly

## 2025-06-19 · 26.4.0 · Update

**26.4.0 Patch Notes****Guilds**
- Added behavior where Guild Leadership is auto transferred to an Officer if the leader is offline for a period of time
- New Guilds content added, will be accessible in Season 3 (June 23rd)
- Fixed issue where players Guild leaders were unable to remove members from their Guild
- Fixed an issue where Guild membership count was incorrectly displayed

**Standard Banner Update**
Sharp Fortitude and Shrink Ray will be added to the standard banner on July 1st, 2025 at 0:00:00 UTC

This patch will be slow rolling out today and tomorrow.

Enjoy!

## 2025-06-04 · 26.3.4 · Update

**V26.3.4 Patch Notes:**

Fixed performance issues when there is no active banner

## 2025-05-23 · 26.3 · Update

**V26.3 Patch Notes**
Hello Tower Defenders. Here is the latest patch notes:
**Guardians**
- Added a respec option for Guardians
   - Guardian respec costs 150 gems and are limited to once per week, timed with the Guild Contribution reset
- Adjusted Fetch rewards to display if Guardian hit is enabled
- Players can now view Guardian chips during a run instead of hard locking
- Added Fetch stats to end of match screen
- Added Fetch coins to "Guardian Coins" in the game stats
- Added drop rates to the Fetch chip
   - Added a display for the current daily caps for Medals, Gems, Common and Rare modules
   - Fixed bug where Fetch was being influenced by Shatter Shard labs
- Fixed a bug where Fetch changed CPM to a small value during Intro Sprint
- Fixed a bug where the Guardian did not bring home the modules it fetched
- Adjusted Fetch so it is disabled during Intro Sprint
**Changelog**
- Fixed bug where the floating gem's hitbox interfered with UI navigation
- Implemented improvements to Russian localization
**On the Horizon**
The Guardian is a feature added for Guilds that is meant to add additional benefits through your run that grows based on your active contribution to the Guild. In it's current state, the chips do not live up to their gameplay niche, and its addition is underwhelming. We are taking this time assessing all of the Guardian chips, ensuring that they are worth investing in and have a presence in a player's build.

Happy Defending!

## 2025-05-15 · 26.2.28 · Hotfix

**v26.2.28 Hotfix**
- Fixed an issue that was making new accounts start with 30 FPS instead of 60 FPS
- Fixed the 120 FPS toggle in settings not applying until a game restart

## 2025-05-09 · 26.2.27 · Hotfix

**v26.2.27 Hotfix**
- Made it easier to tap Bob (gem box)
- Added extra Guardian stats

## 2025-05-06 · 26.2.26 · Hotfix

**v26.2.26 Hotfix**
- Coin income for fetch was calculated incorrectly and has been resolved. Coins from fetch are reduced to bring it in line with its role of being a special currency retriever

**Extra notes:**
- We will be adding the ability to respec Guardians to return all the bits spent on chips. This will be released in the v26 update cycle.

## 2025-05-03 · 26.2.24 · Hotfix

**V26.2.24 Hotfix**
- Fixed an issue to create new accounts
- Fixed Death Wave + ring not appearing

## 2025-05-03 · 26.2.23 · Update

**V26.2.23 Patch Notes**
Hello everyone, this patch is bringing some change you was waiting some time for:

- Game now adapts to specific devices safe area, so if your device doesn't have a notch, there will be no offset.
- Tower now is always centered in the available space in the UI (between Perks bar and bottom upgrades), doesn't matter device aspect ratio.
- Tower is now positioned slightly up in cinematic mode.
- Fixed an issue that touching the screen in cinematic mode would activate the UI behind sometimes.
- Bob, the gem block, will now scale up with zoom applied for high range towers, so it is easier to see and tap.
- fixed an issue in iOS purchases that could not allow to do new purchases.

Have a nice weekend!

## 2025-05-01 · 26.2.22 · Update

**V26.2.22 Patch Notes**
Hello Tower Defenders! A new patch is here with some fixes:

- Improved purchase validation for iOS users
- Fixed a bug where Intro Sprint stopped after taking damage
- Improved coin calculations for Fetch chip
- Fixed the requirements and key costs for T2 node in the Vault's Power Tree
- Fixed a bug where Fast enemies were not taking thorn damage

## 2025-04-24 · 26.2 · Update

**Patch Notes - V26.2**
Hello everyone! Here are the patch notes for the V26.2 update:
**Guilds Season 2**
We are approaching the second season of Guilds! This includes new in-store cosmetic content for your Tower and Guardian, as well as a new Chip “Fetch”. Season 1 ends on Monday, April 28 at 00:00 UTC, so make sure to spend your Guild Tokens before the rollover. Otherwise, Guild Tokens will convert into Gems at a 5:1 ratio.
**Module Banners**
Featured Banners will return in May for the remaining two modules. Keep an eye out for in-game mail for a heads up on exact dates.

Project Funding and Magnetic Hook will enter the Standard Banner on Thursday, May 1st at 00:00 UTC.
**Improvements and Bugfixes**
- Improved error messaging for players attempting to join a tournament with an invalid name
- Improved issue where players on iOS devices were unable to initialize the iOS store for in-game purchases
- Improved the load save prompt to include tournament tier in the active battle
- Improved the localization of the load save prompt on game launch
- Updated the module shatter panel to reflect in-game behavior
- Fixed an issue where players received an incorrect amount of fodder through unmerging at the Epic, Legendary, and Mythic+ rarities
- Fixed an issue where Smart Demon Mode was not stopping Intro Sprint
- Fixed an issue where auto reroll did not recognize some substats when rolling
- Fixed an issue where Boss Ultimate BC applies health bonus twice
- Fixed bug where Ultimate Rays spins incorrectly
- Fixed an issue where shorter duration stuns are overriding longer duration stuns
- Fixed a localization issue where Chinese simplified had incorrect ordering for missions (daily/event)

## 2025-04-10 · 26.1.2 · Update

**V26.1.2 Patch Notes**
Hello world! A new patch is rolling out to fix some issues:
**Changelog:**
- Fixed an issue where players are unable to make purchases on iOS devices
- Improved error messaging at game launch to help resolve connection issues
- Shattering is now limited to Common, Rare, Rare+, and Epic modules
- Copies of organic modules that are already at Ancestral 5★ must now be unmerged to Epic in order to shatter
- Corrected the amount of shards received when shattering or unmerging modules
- Fixed Relic localizations in the Event Store, Event Track, and Profile
- Fixed an issue where Damage Cap Slider unlock button overlapped with its description
- Damage Cap Slider division increased from 2 -> 10
- Added a slider to Bot Cooldown to offer single second precision
- Fixed an issue where wall size changes when selecting a different upgrade tab
- Improved module rarity filter display
- Fixed an issue where players could earn more Guild contributions than intended
- Realigned Guild Banner Icons
- Added 10 new Guild flag icons
- Improved sync of the Steal Guardian ability
- Fixed visual bug where players observed different coin amounts across different menus
- Guardian toggle no longer re-enables on application restart
- Fixed issue where event mission notifications were missing in the menu and sub-menus
- Fixed a minor UI bug for the Menu button in Themes
- Player profiles now displays the correct highest wave and highest rank

## 2025-03-28 · 26.1 · Update

**V26.1 Patch Notes****Gameplay**

* Fixed enemy behavior to avoid being permanently stuck in knockback state
* Auto Ban both Chrono Field Duration and Chrono Field Cooldown substats when the corresponding stats are maxed in the labs and workshops
* The expected mathematical odds for functions with a less than 1% proc rate are now reflected in the game’s actual behavior
* Fixed instances where BC reduction applies unintended effects
* Fixed module pull bug where previously inactive accounts only receive the same modules
* Unmerge function now correctly accounts for Shatter Shards labs
* Fixed issue where players could not purchase any modules
* Fixed an issue where fasts move through walls
* Fixed an issue where players could not purchase final card slot
* Fixed an issue where some vault nodes could not be purchased with keys

**Guilds**

* Add an official policy on Guild chats
* Added a way to delete all Guild join requests
* Fixed visual bug where players contributing “0” appear at the top of the members list
* Improved visual effects of Guardian’s Ally ability

**Cloud Save and Purchasing**

* Time-based actions like the log-in event mission no longer require a hard app restart (days lost will be added for current event duration)
* Fixed an issue where players are unable to complete purchases
* Event passes now give players the correct amount of gems and extra medals
* Improved cloud save sync between different devices
* Fixed an issue where players are blocked from updating account when the account already exists
* Fixed an issue where no ad gems appears when disconnected from the internet, even with no ad packs
* Fixed an issue where ad gems don’t appear until restart when switching devices
* Fixed an issue where players were unable to receive a password reset email

**UI**

* Fixed an issue where Guardians coins show when Hit Text is disabled
* Fixes broken menus in Themes tab in Profile
* Actual lab timers are now the same as displayed lab timers
* Restoring levels to Modules no longer blocks restored resources UI
* Improved dimensions for Guilds UI for Mac devices
* Module sorting menu no longer cuts off at different aspect ratios
* Fixed an issue where player is stuck on navigation bar after a tournament ends

**Localization/Copy**

* Added fixes to in-game copy to poison swamp and negative mass projector
* Fixed some instances where russian localization had the incorrect language translated
* Cathode Ray Tube relic has correct requirement text

## 2025-03-12 · 26.0.11 · Hotfix

**Hotfix v26.0.11**
Hi, new patch is rolling out to fix some issues!

- Improved even more the login process to avoid some issues that were happening mainly on iOS
- Added some auto recovery for players that were stuck on some specific login situations
- Fixed music track toggles not working as intended
- Fixed an issue with Event Boost not  always giving gems and medals
- Fixed Guardian skin not giving coin bonus
- Fixed Guild week timer reseting one day before
- Fixed Guild season timer showing wrong values
- Now guild store and event store purchases requires internet connection (bots upgrades still work offline)
- Fixed auto bans when rolling core modules
- Fixed themes random options not showing up
- Lab mission timer should work properly now when coming from offline
- Fixed some event missions requiring restart to work
- For this event only, game will recover the missing days of login mission

Thank you

## 2025-03-08 · 26.0.7 · Hotfix

**Hotfix v26.0.7**
- Added multiple improvements to game loading and login process to avoid players getting stuck

## 2025-03-07 · 26.0.6 · Hotfix

**Hotfix v26.0.6**
- Improved game loading in an attempt to reduce getting stuck
- Improved guild search
- Changed Stats button position under Settings to be the same as before

## 2025-03-06 · 26.0.5 · Hotfix

**Hotfix v26.0.5**
A new patch is rolling out to fix some issues!
- Fixed Project Funding not applying the damage bonus correctly
- Fixed time issues for event missions, daily missions, lab time and more
- Anyone stuck in a guild that is non existent anymore should be auto unstuck after opening the guild menu
- Fixed module max level panel appearing behind the module details panel
- Fixed issues when purchasing event boost
- Fixed Tournament button opening the info panel if not touched directly in the icon
- Menus shouldn't draw over the notch anymore in some Android devices

**Extra Notes:**
- Some players may lose a day in the event login mission because of the time adjustments, we'll adjust that in a future patch before the event ends
- For now all android devices got the notch adjustment, we'll later improve this to use each specific device safe area

## 2025-03-05 · 26.0.4 · Note

v26.0.4 is now live for both Android and iOS

- Auto backup recovery added for those that lost save while updating, reopen the game for it to work
- Game now should correctly login on second device instead of showing a message that an account with that player ID already exists
- Changed Daily Gems to reset midnight UTC, so it is consistent with other time resets

Thanks for all the quick feedback and bug reports thus far. We're reviewing it all and are working to get more patches and changes out very soon

## 2025-03-03 · Note

**Modules**
New modules have been added to the game.

Design Goal: Don’t fear about them muddying the current pool of modules you are searching for already. We’ve added a way to focus on finding these new modules (as well as older modules as they rotate into the new banner system)


We currently have 4 new modules coming, but they will be introduced over time and will rotate into the banner system, with one new one available at update time

We’ve also used this chance to improve a lot of the module system

* Now there are two module banners to choose - the featured and the standard. Standard is the same as before, while the Featured Banner will have a specific Module highlighted.
* Gems spent on the featured banner will have a much higher chance of resulting in the highlighted module.
* Any time a module is featured, it will have two weeks as a focus.
* Currently, new modules can only be obtained through the featured banner, but they will be added to the standard banner later.
* Any module that you already have at Ancestral (5 Stars) will have a substantially lower chance to appear.
* Once you have a module at Ancestral (5 Stars), you can shatter other modules with that exact effect to get shards

Additionally:
* It is now guaranteed to get at least 1 rare module every 10 pulls
* Module history allows players to see up to 150 of their previous pulls
* The module cap has been extended to level 300 (this requires a module to be at Ancestral - 5 stars)
* New module substats can be unlocked at level 201 and 241
* The shard cost of module levels between 161 and 200 has been slightly reduced

**Ultimate Weapons**
Poison Swamp has been reworked to be much stronger, but on a Cooldown system rather than a Chance %.
* Damage stat has been increased
* Base radius has increased
* Poisoned enemies move 25% slower
* Poison Swamp Stun duration, Stun chance, and Swamp Radius labs have been made stronger and have had 5 levels added

Inner Land Mine’s damage stats have been massively increased.
* Inner Land Mine - Chrono Jump (ILM+ required) is a new lab that will add to the charge of an ILM for each ILM the enemy has been hit by

Spotlight has had 15 levels added to Angle. If this stat is maxed, the Spotlight Angle module effect for Core Modules will be banned for free.

If a player has maxed the Chrono Field Duration workshop stat as well as the Duration lab, the Chrono Field Duration module effect for Core Modules will be banned for free.

Death Wave has been given 5 additional levels to CD.

Every Ultimate Weapon+ had levels added to them

**Other changes**
* Wall Rebuild will now push all enemies out from the tower to ensure no enemies are trapped inside.
* Count of Active Enemies has been added to the Wave Info tab
* Battle Condition Reduction lab (T18W1000) - Decreases the level of the active battle conditions by a percentage (does not apply to the More Bosses or UW duration BCs)
* A new permanent Battle Condition has been added to the Legends League tournament - Enemy Level Skip Reduction.

**Bug fixes**
* Rerolling daily missions can no longer give the exact same mission
* Numerous translations and localization bugs have been addressed
* Ending a run offline should no longer occasionally put the tower into a locked state
* Space Displacer will now work even if you don’t have the Inner Land Mine rotation lab researched
* Poison Swamp Rend now applies every time damage is taken, not just the very tick.

## 2025-03-03 · 26.0 · Update

**Major Update - Guilds - v26.0**
Hello everyone!

We’ve got a new major version rolling tomorrow 3/3 at 10 AM CST, and will hopefully finish its rollout by the end of the day (following morning if we have to fix some things). There is a lot of new content, updates, and bug fixes, so let’s dive in.

**Guilds**

Guilds are coming to The Tower! Players can create their own Guild or join up to 29 other players in an existing Guild formed by someone else.

Design Goal: Guilds were built with the game’s existing complexity in mind. We don’t want to add a super complex, chore based layer to the game with how much is already in the game. We also were very cognizant to design the reward structure to avoid super guilds of players that only pay, play a lot or are super powerful

Rewards are fairly light and are earned by playing mostly how you would have played The Tower anyway. There’s no need to chat with your guild to get a lot out of the mechanic. I don’t want players to feel obligated to glue themselves to a new mechanic of the game endlessly, and only want something that’s going to bring more fun to the game.

Lastly, with it being fairly light, it serves as a foundation for us to add more fun modes within it in time, but that’s to come later. We will be reviewing how the system is interacted with and reading a lot of feedback to help guide us towards growing the system.

* Chat within your guild to help develop your own custom tower strategies.
* Claim Weekly Challenge boxes to earn Guild Tokens that you can spend but also count towards your guild’s earnings for the week.
* Throughout the week, claim up to 4 Guild Chests your Guild has worked together to earn
* The new reward from Guild Chests are Guardian Bits! Guardian Bits can be spent on upgrading your new Guardian
* Guardians are the newest support system for your tower. Different chips can be equipped to empower your guardian in unique ways, and new skins will allow you to personalize the guardian to suit your tower.
* Guild Tokens can be spent on new cosmetics and personalization for your game, profile, and tower
* Unspent Guild Tokens will be auto cashed out at the end of each Guild Season (8 weeks)

**Game Updates****Cloud Save**
The backend for cloud saves has been completely migrated to a new system. This should drastically reduce several cloud save bugs that have been experienced on and off in the past. Upon updating, players will need to log in to their account, but there should be no other noticeable changes for players. Finally, player devices will need to be connected to the internet to start the app, but they can continue runs offline once they have started playing.

**Player Profile**
The player profile has been expanded to include guild icon and guild name. Additionally, there are personalized main menu and profile banners skins that will be available in the guild store.

**Event Updates**
The Event Boost has been changed to include two new Premium relics. Every event players will continue to be able earn the two Relics for getting 350 and 700 medals from a single event. For those that buy the Event Boost, they can also earn an additional Epic and Rare relic.

These relics will be rotated into events and/or guilds for purchase with currency if missed, eventually

**Enemy Level Skips**
Both Enemy Attack Level Skip and Enemy Health Level Skip have been changed to be completely _non random_. For example: A 50% chance will skip every other wave with no variance.

**Vault Expansion**
Both vault trees have been expanded with multiple new enhancements. The Power Tree’s expansion allows various nodes to be upgraded a second (or even third!) time.
* Tier 2 is unlockable once you have unlocked 15 Tier 1 Power Tree Nodes.
* Tier 3 is unlockable once you have unlocked 25 Tier 1 Power Tree Nodes and 15 Tier 2 Power Tree Nodes
* Both of these upgrades have a one time purchases associated with them

Back to [Game Patch Notes](Game-Patch-Notes).

---

_Read from `PATCH_NOTES` in `@beardedunicorn/thetowersdk/knowledge`. Game data as of v30.0.0._
