> _Generated from the data in the [thetowersdk repository](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main), game version v30.0.0. Edits made here are overwritten on the next push._

# Game Patch Notes 2024

## 2024-12-21 · 25.7.2 · Hotfix

**Hotfix v25.7.2**
- A small patch to fix the issue that some new players aren't receiving a Player ID.

Happy Holidays!

## 2024-12-18 · 25.7.1 · Bugfix

**Patch Notes v25.7.1**
Hello, little patch to fix some issues.
Please update as soon it is available.

**Bug Fixes**
- Fixed the login time out issue that still is happening after last patch adjustments.
- Fixed an internal server issue.

## 2024-12-14 · 25.7 · Update

**Patch Notes v25.7**
Hi everyone, just a small patch to fix some things.

**Changelog**
- A change was made related with ELS chance to help put it near the expected value.
- Multiple adjustments were made related with login and cloud save to help with the *"not logged in"*, *"time out"* and profile not updating issues.
- Changed Black Cat tower skin Super Tower visual effect.

Happy Holidays!

## 2024-12-06 · 25.6.4 · Hotfix

**Hotfix v25.6.4**
Hello everyone, a new patch is rolling out to adjust some event missions. Update before next event starts to get the reduced requirements.

**Changelog**
- Module merge mission requirements reduced to (10/20/40)
- If "Auto Shatter Rare Modules" from the Harmony Vault is enabled, the module merge mission will autocomplete.
- Decreased the spotlight mission requirements to (5,000/50,000/500,000)
- Buy cards is a fixed mission now, not sharing a slot with "Obtain x modules" mission.
- "Hit x enemies with an ultimate critical" mission is removed and will not show up anymore from the next event onwards

## 2024-12-03 · 25.6.3 · Hotfix

**Hotfix v25.6.3**
Hi everyone, new toasted bugs getting out of the oven, delicious 😋!

**Bug fixes**
- Unfavorited labs should not vanish at game restart anymore
- Wave skip after highest wave should work properly now
- Labs that finish while the game is offline will not auto unqueue anymore
- Lab speed ups should last the full 24 hours now (hopefully)
- Ranged hits on wall will properly charge Berserker now
- Rays now have glasses to see where they should stop

*Next tournament will be locked to this version, so please update*

## 2024-11-29 · 25.6.2 · Hotfix

**Hotfix v25.6.2**
- Fixed themes panel not opening properly in some situations

## 2024-11-28 · 25.6.1 · Hotfix

**Hotfix v25.6.1**
- Fixed module reroll not allowed if the module had all effects locked previously
- Fixed tower firing at enemies outside of range
- Fixed Wall with wrong color while invincible
- Target priority now have the updated enemy graphics

## 2024-11-25 · 25.6 · Update

**Patch Notes v25.6**

Hey everyone! Another patch is rolling out that is focused on the user experience of rolling module effects, but also having some nice extra changes and bugs fixes.

**Features**
* Modules Effects can be auto rerolled until certain selectable conditions are met
* 4 new labs have been added to allow banning of certain module effects
* Tower Range has been reworked to be more in line with other range calculations - it is now a more consistent value throughout the game
* Zoom thresholds have changed
* Several graphics throughout the game have been reworked to be more clear
  * Poison Swamp’s previous animation has returned but now merges into a single giant swamp
  * Enemy skins have increased brightness, elites and bosses stand out more, Ultimate enemy graphics have changed
  * Wall graphics have changed
* Collecting the floating gem in Cinematic Mode will no longer kick you from Cinematic Mode
* Death Wave’s Damage Wave can deal damage through armored enemies
* Only 20% of the cells are awarded during Intro Sprint
* Inner Orb positioning changed to exactly match tower range

**Bug fixes**
* Lab Speed Ups are consumed at the correct rate
* The Wall has been reworked to more fully stop enemies from quantum tunneling
* Death Wave hits missions will count enemies hit by both the Damage Wave and the Effect Waves
* Snowstorm Background Performance has been greatly improved
* Energy Shield Battle Condition is no longer removed on death
* Random loss of module shards when changing modules has been fixed
* Orb mastery coin bonus is given on hit
* Wave skip no longer underperforms after a personal record
* Potential fix for Ranged shooting from inside a Black Hole
* Rend hit text should show up normally now

## 2024-11-05 · 25.5.2 · Hotfix

**Hotfix v25.5.2**
- Ties in tournaments now will tie at the lowest rank, same prize for everyone in the tie
- Fixed BH, GT and DW with Multiverse Nexus not unified at the correct time on new round start

## 2024-11-01 · 25.5.1 · Hotfix

**Hotfix v25.5.1**
- Fixed not being able to exit cinematic mode in iOS
- Changed wave skip cells to be based on cell earned last wave + 10%, like cash and coins
- Researching lab speed wasn't correctly updating current active researches, working properly now
- Fixed Multiverse Nexus not correctly syncing the Ultimate Weapons

## 2024-11-01 · 25.5 · Bugfix

**Patch Notes v25.5**

Hey everyone! Today’s patch brings another round of bug fixes as well as a few other minor changes. We are still working on a larger patch for v25 that will include modifications to module effect re-roll mechanics; however, we do not anticipate this patch to go live for at least several weeks.

**Tournament Changes**
* Ties will now equally share all the awards the players are tied for. So if two people are tied for 1st, they will take the average of the 1st and 2nd place rewards. If 30 people are tied, they will take the average of all rewards from a bracket.

**Feature Adjustments**
* 6x lab boost has been added as a lab speed up option
* The cost of lab speed ups is no longer increased by 20% for every other lab being boosted. To account for this, the cost of boosting a lab 3x and higher has been raised to the average cost of running all 5 labs (net neutral). The cost of boosting a lab 2x has been increased a lesser amount (slight buff). The cost of boosting a lab 1.5x has not been increased (buff).
* Intro Sprint can be ended early by clicking the icon while it is active
* Free Upgrades are allowed to go over 100% and they additional percentage works for both Upgrades as well as Black Hole Digestor
* Crit Chance Card Mastery is expanded to also "Boost Crit Chance, Super Crit Chance, and Super Crit Factor"
* The spawn cap for elites has been raised
* The floating gem limit has increased from 5 to 10
* Slightly changed the order that Damage / Meter buffs are applied
* Extra Orb positioning has changed slightly. By default, they will be at tower range. Extra Orb Adjuster has a new minimum of: min(tower range, 60m). The granularity of the steps has changed.

**Bug Fixes**
* 25th place should correctly demote
* Free Upgrade locks will correctly persist through app restarts
* Cinematic mode can be entered even with the top right menu open
* One of the Power Vault Upgrades for bot range was too cheap. Price was increased.
* Ending a tournament run no longer shows your place at -1
* Lab speed completing no longer occasionally removes lab speed ups
* You can no longer die with Energy Shield active
* Multiverse Nexus again correctly starts with the right cooldown
* Death Wave Ring again adjusts outwards as range increases
* Wave Accelerator Card Mastery should now also increases the spawn ratios (special enemies v basic). It doesn’t impact elite spawn rate
* Enemy Balance Card Mastery should now be reflected in wave skip cell counts
* Displayed prizes on the tournament panel correctly correspond to the league you are in.
* Perk bar will no longer occasionally appear on tournament end screens
* Text will no longer appear on top of the gameplay UI
* Copy fixes

## 2024-10-22 · 25.4 · Hotfix

**Hotfix v25.4**

- Fixed an issue introduced at v25.3 that makes thorn damage 0%

## 2024-10-22 · 25.3 · Update

**Patch Notes v25.3**

Hey everyone! A new patch is rolling out with some improvements for v25.

**Feature adjustments**
* Vault now accessible for players promoted to Legends League
* Super Tower Card Mastery was reduced to 35% of the bonus applying to UW damage
* Intro Sprint has had a few adjustments
  * Getting hit no longer ends the effect
  * Intro Sprint can not take you higher than the highest wave you have achieved on a given tier
  * Description updated
  * Base card now maxes at 100 waves
  * Card Mastery now maxes at 1800 waves
  * Intro Sprint has been changed to act as 10 waves skips, which will provide cash and Free Upgrades
  * Intro Sprint not allow coins to be earned while it is active

**Bug fixes**
* Multiverse Nexus once again starts all three affected UWs with the correct cooldown
* Lab sections minimized before a run are now no longer hidden during the run
* All tournament relics had their description changed form “top 6” to “top 4”
* Cinematic Mode will end when your tower dies
* Card Mastery will be blocked if you haven't unlocked and maxed all milestone based cards
* 24th place will no longer demote

## 2024-10-17 · 0.25.2 · Hotfix

**Hotfix v0.25.2**
- Fixed an issue where if some specific lab was fully researched it would put the game in a corrupted state

Because of the hotfix rollout is taking longer than planned and will probably only be 100% available tomorrow morning, we'll try to finish it tonight though.

Thanks for understanding.

## 2024-10-17 · 0.25.1 · Hotfix

**Hotfix v0.25.1**

- Fixed an issue that wasn't allowing to collect floating gems
- Fixed UW+ toggles not working

Also we want to let you know there will be further changes to the module effect rerolling mechanic released in a minor patch

## 2024-10-17 · Bugfix

**Bug Fixes**
* Chain Thunder has been fixed to work correctly with CL+
* Chain Thunder has been changed to “Enemy damage is reduced by 10% for every **6% of health** lost from Chain Lightning”
* The Cash and Defense Absolute perks are now correctly boosted by the Standard Perk Bonus
* The skip button on the "Module Shattering Animation" screen will always appear
* Ranged Enemy Tradeoff perk no longer buffs protectors
* Protector Health lab will now correctly be applied to protector health
* Black Hole animations are now tied to game speed
* Black Hole animations will be completely skipped if there is a queued activation ready
* Researching Auto Pick Perks will no longer (occasionally) incorrectly show the “First Perk” option in the Perks menu
* Copy fixes
* Translation fixes

Hope you enjoy, and as usual, please drop feedback and reports of bugs. We will be quickly addressing any issues with this very large number of changes!

## 2024-10-17 · Note

**Tournament Changes**
We have heard all the feedback about tournaments and made several small changes that will hopefully fix many of the existing problems - without changing how players think about tournaments.

* We have added a Legends league (T14+)
* We have changed the rewards for almost every rank such that doing better will always net more (or the same amount) of stones. To do this some individual ranks were lowered, but it is an explicit increase in stones - especially with Legends expanding the ceiling.
* Copper and Silver are now “protected” tiers. Once a player is promoted out of them, they can never be demoted back into them.
* The Boss Bottle Condition is permanent (without heat up) in all leagues. 1 boss for every 10 waves in Copper, 1 boss for every 9 waves in Silver, … , 1 boss for every 5 waves in Legends
* The Death Defy OR Energy Shield Battle Condition is permanent for all leagues Platinum and up
* Battle Conditions have been adjusted such that there is 1 in Silver, 2 in Gold, 3 in Platinum, 4 in Champion, and 5 in Legends. This does not count the previous two special exceptions for tournament Battle Conditions.
* The limit on boss drops of Modules and Reroll dice have been removed
* Ties will give both players the better reward
* Only the top 4 players in a bracket will be promoted. Only the bottom 6 will be demoted.
* Tournament relics have been changed to reflect the new tournament league. Existing relics will be grandfathered in.
* Tournament tickets will now start to increase in price after the first one is purchased with gems
* Unclaimed tournament rewards will be mailed to players after the window to claim ends (this includes corresponding promotion and demotion)
* Tournaments will extend for an additional 4 hours past the time to join a bracket. This time will allow for players to finish any active runs, but they will not be able to join a new bracket or start a new run.
* Legends introduces a new currency: Keys. Keys can be used in a one of two new upgrade tree - Power (tower related buffs) and Harmony (non tower related buffs and QoL)
* The Vault (where the above trees are located) is hidden until a player obtains at least one key.

**Other changes**
* Daily Reward boxes have a level 30 and level 35 added
* New missions have been added to the pool
* The first day of the event will now always have 7 missions (5 set + 2 random)
* Module Effect reroll costs have been decreased slightly
* Module Effects now require being online to reroll
* Poison Swamp animation changed to be more subtle
* GT+ counter no longer grows so absurdly
* ILM explosion animation is more subtle
* Scatter children can no longer phase through the Wall
* Purchased songs now give a coin bonus. One song was added to main soundtrack; one more was added to the events store
* Reroll dice earned in run added to the Round Stats
* Vampire drain no longer resets the “Take no damage” event mission
* Rend Enhancement now affects not only the maximum multiplier, but also chance and multiplier increase per hit.
* Wave Skip applies the DW cell bonus if the DW ring is active while skipping
* Enemy Attack/Health Level Skip is now deterministic
* Crit Chance over 100% is now allowed and will impact UW damage
* Super Tower and Ultimate Tower will both show in the affected stats when they are active
* If a user has already unlocked every upgrade in a certain workshop tab (attack, defense, utility), the info popups about each upgrade no longer appear when they are unlocked after a respec.
* Two new card slots are available
* Intro sprint now gives you a wave at regular speed but skips 10 levels at a time. Bosses can’t drop modules or reroll dice while it is running. Wave Skip will not activate. Demon Mode, Nuke, and Missile Barrage can not be used.
* Cards have an option to be bought ten at a time

## 2024-10-17 · Bugfix

**Update 25 - Legends Update**
Hello tower defenders!

We’ve got a massive patch rolling out today starting around 11 AM CST and should be fully rolled out by the afternoon. There is a lot of new content, updates, and bug fixes, so let’s dive in.

**Card Mastery**

After years of research, our top scientists have finally made a breakthrough in the card system. Each card has a unique “Mastery” that can be unlocked using stones. This Mastery will add an immediate benefit to your card, and it will unlock a new lab that will let you level up the effect even more. These new upgrades are very expensive but will allow for a wider variety of strategies. Card Mastery can be accessed once the milestone for T16W100 is claimed and a player owns all copies of every card.

**Interface Improvements****Lab Screen**
* Search has been added to the labs
* History tab has been added to the labs (it will not contain labs researched before v25)
* Lab sections can be collapsed
* Individual labs can be favorited
* Favorited labs show up even if they are complete
* The number of levels in the lab can be seen on the Lab Info panel
* A new toggle exists to auto research labs. If you have enough coins to research the next level, it will automatically start once the previous level finishes.
* Labs with partial progress will have their time remaining highlighted in green
* Labs with an adjustable level have a slightly more intuitive UX
* Labs with at least 1 level researched will stay visible - even if the underlying mechanic is lost (through respec)

**Resume Round**
* A round can now be resumed 25 times
* The Resume Round option will now tell you the number of resumes remaining
* The 10 wave limit for resumes has been removed
* Tournaments can only be resumed while online
* You can now close out of the Resume Round pop up without losing your run (various screens will be locked)
* Closing the app twice in a row without resuming will no longer end your run

**Miscellaneous**
* Added a new “Cinematic Mode” that removes all the elements from the UI except the tower. It can be toggled on in the Settings Menu. Cinematic mode can also be manually activated by pinching the screen during a round. What a beautiful screensaver!
* The full info panels for Ultimate Weapons and Bots now show the value of the next level.
* In many out-of-round views, a dropdown arrow has been added to the header that will show a list of all current currencies

## 2024-08-31 · 24.5 · Update

**Patch Notes v24.5**
Hello everyone, we are rolling out a new patch to fix some some issues and little adjustments to Death wave.

**Changelog:**
- Fixed an issue where the "Change Account" feature weren't properly working
- Death wave now give coin bonus even without any lab research
- When enemies die to Death wave they will now show the damage taken and remaining value in the DW pool. The damage taken is the amount removed from the pool.

## 2024-08-26 · 24.4 · Hotfix

**Hotfix v24.4**
Hi, we are releasing another update to fix some issues that we found.

**Bug Fixes**
- Fixed an issue where the new DW labs weren't properly showing for some players
- Fixed an issue that could happen at the start of the game when trying to check cloud save

## 2024-08-26 · 24.3 · Bugfix

**Patch Notes v24.3**
Hello Tower Defenders! We have another exciting patch to the game. Some bug fixes, adjustments and Death Wave changes to make it better than ever!

**Death Wave Rework**
Death Wave has been completely reworked. It should still provide many of the benefits of today while adding many more. It works on the same Cooldown as the old Death Wave. Now, however, there is only one damage dealing wave (called the Death Wave).
The Death Wave has a "damage pool" and will persist at your tower range until it has dealt that amount of damage. New activations of DW will add to the damage pool (rather than replacing it). The "damage pool" will only be reduced by the amount of damage needed to destroy an enemy (factoring in any bonuses)
* The Death Wave is preceded by some number of Effect Waves.
* “Quantity” has been changed to “Effect Waves”
* Effect Waves have 5 utilities (all of which can be improved with labs):
  * Coin bonus: An enemy hit by an Effect Wave or the final Death Wave will have a coin bonus when it is destroyed
  * Health bonus: An enemy hit by an Effect Wave or the final Death Wave will give a 0.05% health bonus when it is destroyed
  * Cell bonus: An elite enemy hit by an Effect Wave or the final Death Wave will have a cell bonus applied when it is destroyed
  * Death Wave Damage Amplifier: Each Effect Wave hit on a given enemy will boost the damage that enemy takes from the Death Wave
  * Death Wave Armor Stripping: Each Effect Wave hit will strip some amount of armor from an enemy
* Effect Waves range are infinite
* Effect Waves have a 4 second interval
* Damage Scaling has been adjusted
* Damage module substat has been drastically improved
* Kill Wall drastically increases the damage of the Death Wave by counting every enemy hit by an effect wave and boosting the damage by that number times the power of your Kill Wall
* The Random Ultimate Weapon perk version of Death Wave will have the base health bonus and damage amplification bonus.

**Other Changes**
* New Enemy Battle Conditions added (Fast, Ranged, Basic, Boss)
* All Enemy Battle Conditions also get “boss status”: not impacted by orbs, Death Ray, Black Hole, or Black Hole damage. 50% damage from thorns
* Bonus from Death Wave in the Health tooltip is now shown as a multiplier rather than a magnitude
* Damage / Meter has been correctly adjusted to being based on 1 meter rather than 10 meters
* Damage / Meter module substats have been increased
* Rays and Vampires are now affected by CF+
* Garlic Thorns was added as a new lab. Effect: Vampires are hit with a small percent of thorns damage
* Bot range scales more smoothly and generously based on tower range
* Thunder, Chrono Field Reduction %, and Flame bot damage reduction all work on Rays
* Black Hole position is now slightly inside range at any tower range
* Plasma Cannon now fires before Boss get in range

**Bug Fixes**
* iOS occasionally being unable to connect to the internet for tournaments should be fixed
* Thorns Battle Condition was not affecting Rays
* Thorns hit text unlocks correctly
* Enemies were stopping a little short of the tower hitbox
* Updated Flame Bot Description
* Flame Bot armor stripping works now (lab copy has changed to match)
* Flame Bot damage reduction works now
* Ultimate Weapons from the Random UW Perk can have their hit text controlled
* Random UW Perk will remember the on/off state between runs
* Multiverse Nexus should correctly start a run or a resume with the average Cooldown

## 2024-07-25 · 24.2 · Update

**Patch Notes v24.2**

Hello Tower Defenders! We are continuing to address feedback and correct bugs introduced in the most recent patch. If you don’t see something addressed, have no fear! More changes are coming soon

**Changes**
* We have heard your feedback around Smart Missiles damage! SM damage has been improved to be more inline with previous version values while keeping the new scaling. To maintain balance, we have buffed Poison Swamp damage, Inner Land Mine damage, and Chain Lightning damage by a similar amount.
* A once per event bot respec is now available in the event store for 300 gems. All players will receive a **free** respec when loading from a previous game version.
* Hit Text now has a menu where you can toggle many different options to get a better understanding of your tower’s strengths
* Elite’s mass was reworked to be more similar to how it worked pre v24.0. It still isn’t identical, because knockback was completely redone as part of the performance changes.
* The Multiverse Nexus module now rounds to the nearest whole second
* BH+ and CL+ use percentage values once again
* CL+ Tooltip has been updated
* CL+, DW+, and BH+ now deal damage off of the *enemy's* wave health. So, with pulsar harvester, the level reduction also reduces the damage of these UWs

**Bug Fixes**
* All UWs that cause damage (including orbs and Death Ray) count towards the Critical Coin card again
* The “Buy 1 card” mission is no longer mislabeled as “Start 1 battle”
* Berserker now shows the right impact from the Damage card in the Damage Tooltip
* Flame Bot Damage Reduction no longer has a floating point error
* Ultimate Tank is no longer impacted by shockwave
* A small module icon glitch has been resolved
* If there are unselected perk bans, auto perk no longer blocks the movement of too many perks
* The perk menu is unlockable with “Auto Perk Ranking” researched
* Some UW+ and UW copy fixes
* Some other performance enhancements

**Coming Soon**
* Death Wave is still being looked into. There *may* be larger changes to this Ultimate Weapon, so we didn’t want to rush out any balance adjustments if we are going to touch it again soon.

## 2024-07-17 · 24.1 · Bugfix

**Patch Notes v24.1**

> **Android status:** 100% released
> **iOS status:**100% released

Thank you so much for all the excitement and positive feedback around v24. This first patch is focused on addressing some important bug fixes impacting the player base. There will be other changes coming once we’ve had more time to read through feedback.

**Changes**
* Watching ads no longer leaves your run paused after claiming the reward
* A bug excessively limiting the range of Death Wave was fixed
* A rare bug where players lose their upgrades mid run has been fixed
* Orbs should work as normal now
* Chain Lightning - Scatter Amp is passed on to children
* Two levels were added to Swamp Rend - Additional Enemies (Bosses and Vampires)
* The “Start 1 run” daily mission was incorrectly labeled as “Buy 1 card”
* Chain Lightning damage had an incorrect value for one step
* Elite masses have been doubled
* Om Chip correctly follows bosses even with CF+
* Coins from Spotlight and coins from Black Hole stats were fixed
* Description of the Extra Orbs card was corrected
* New UW labs now have a prerequisite of owning the respective Ultimate Weapon
* Auto Pick Perk Priority lab is now locked behind Auto Perk lab now

**Coming Soon**
* We will be adding a once per event “Bot Respec” option. It will cost gems, but it will be available to all players should they need to correct a mistake or adjust their builds given the new bot powers.
* We are evaluating Smart Missiles damage values and will make a slight buff to it.

## 2024-07-15 · Note

**Other changes**

New Labs:
* Auto Perk Priority
* Perk Ban (4 more levels)
* Improved Module Shatter returns
* Wall Regen (20 more levels)

Tournaments:
* Increased damage and health scaling for tournaments
* New BCs are possible during tournaments
* Champion Tournaments start with the Boss per wave Battle Condition maxed.
* Champion Tournaments have been given an additional Battle Condition
* Module drop rate for Bosses in Champion Tournaments now have a cooldown of 20 waves
* Second tournament ticket will correctly be provided for free if you have the Disable Ads pack

Other:
* Two new perks (Cash and Defense Absolute)
* Changed Chrono Field perk from extra range to +5 seconds duration
* Added a Claim All Milestones button
* All bonus values will use "x[multiplier]" rather than %
* Mass was not being correctly boosted during runs. To not completely change game behavior since this wasn't working before, we made mass only start to be increased on high waves, but on new tiers this will work from the first wave.
* Extra long boss wave cooldown removed
* 'recovery package after boss wave' will work on all boss waves correctly now
* Wave Skip now works on all waves (including xxx9)
* Wave Skipping a boss will roll for a module/reroll dice drop
* Fixed coin calculation stat giving negative values
* Event Booster has 250 gems added (will only go into effect for the next event)
* Max Tier for the cardless mission has been capped to T14
* Changed how news (patch notes) are displayed to users. They can now be found in the "Mail"
* Mission to “Reach wave *X* on a tier” will now auto update if you have a run in progress when the mission is given.
* All overheal on both tower and wall are condensed to one bar
* Wall Fortification will use Wall Regen lab to impact the speed of regeneration
* Other bug fixes

**Notes**
* We are aware of the pain points around tournaments. We are planning on addressing tournaments in the next major update.
* Please use this channels to talk about the update:
https://discord.com/channels/850137217828388904/1261036026122469406
https://ptb.discord.com/channels/850137217828388904/1262084412607168645

## 2024-07-15 · 24 · Bugfix

Hello everyone!
Another major update is rolling out with huge improvements to many exciting game systems. We have also included some long awaited new labs, enhancements, and bug fixes.

**v24****Bot revamp**

Bots have been redesigned so that their timing is more intuitive. They now work the same way as Ultimate Weapons, and they can be toggled on/off during a run. Additionally, new stats and labs have been added so that your bots can get even stronger!

New Stats:
* For all 4 bots, the stat ‘Frequency’ has been changed to ‘Cooldown’. Medal purchases into frequency will be refunded. Lab levels that were researched will persist.
* Golden Bot - Duration
* Amplify Bot - Duration
* Thunder Bot - Linger%: A portion of the stun effect will remain for 3 seconds even after the thunder bot's duration
* Flame Bot - Damage Reduction%: Enemies burned by Flame Bot will have a portion of their damage reduced

Labs:
* Golden Bot - Increase duration
* Amplify Bot - Increase duration
* Thunder Bot - Increase linger time
* Flame Bot - Burn Stack: Allow for successive hits to stack the burn effect
* Additionally the renamed Cooldown lab (was Frequency) for all 4 Bots has been given 5 additional levels

Other:
* Flame Bot now “burns” the enemy. Every second, a burned enemy takes damage equal to Flame Bot initial hit, burn stacks (allowed with the lab), makes the burn ticks faster per stack, for example a stack of 4 will make the enemy take a burn hit every 0.25s (1s/4)
* Thunder Bot is now 50% effective against Bosses and Elites. Linger % is also 50% effective against Bosses and Elites.

**Ultimate Weapon Improvements**

We have adjusted every UW in some way. There are plenty of new upgrades to spend stones on, and several existing upgrades have been made stronger or changed to fit the game better.

* Chain Lightning - Damage Scaling Changed
* Chain Lightning - CL+ reworked (the new effect is capped after 100 hits on a given enemy)
* Chain Lightning - Damage module substats have had their scaling changed
* Smart Missiles - Damage Scaling Changed
* Smart Missiles - New levels added to Cooldown and Quantity
* Death Wave - Coin Bonus is applied to all enemies hit rather than only enemies killed
* Death Wave - Animation was reworked to be more performant
* Chrono Field - New levels added to Slow %
* Chrono Field - CF+ reworked
* Golden Tower - New levels added to Duration and Bonus
* Golden Tower - GT+ only counts enemies that spawned during the current activation
* Poison Swamp - New levels added to Duration
* Black Hole - New levels added to Duration
* Black Hole - BH+ reworked
* Spotlight - New levels added to Angle and Quantity
* Spotlight - SL+ reworked

Labs:
* Chain Thunder: Every 1% of enemy health removed by chain lightning reduces enemy damage by 10% (max reduction: [lab level])
* Lightning Amplifier ~ Scatter: Each Chain Lightning hit on a Scatter will amplify the damage for the next Chain Lightning hit on the same target (Additive)
* Swamp Rend: When Basic Enemies are hurt by the Poison Swamp, that damage is boosted by a percent of the enemy’s current Rend Armor Mult
* Swamp Rend - Additional Enemies: Increase the type of enemies that are impacted by Swamp Rend

**Spawn rate & FPS improvements**

Here's the big one! A large part of the game code has been rewritten to be lighter on compute. The main tangible effect is: when lag starts to happen, the game can now recover gracefully. Previously, this would just snowball and cause all new computation to lag. Spawn rate differences across game speeds have been resolved.

**Tier 16, 17, 18**

Three new tiers with all new Battle Conditions have been added. Additionally, the scaling of Battle Condition levels from T14 and T15 has been lessened, so that they are more gradually increased to T18. The damage and health scaling of enemies T14+ has been decreased.

## 2024-06-07 · 0.23.7 · Update

Hello everyone!
A new update is releasing now **v0.23.7**

This patch purpose is only to update some internal plugins that could be creating issues to start the game on iOS.

We promise next patch will have a good chunk of improvements 😉

Thank you all!

## 2024-05-30 · 0.23.6 · Update

Hi folks!
A new update is releasing now, just some minor changes and we are reverting back tournament tickets not charging gems, this change didn't work as intended.
**v0.23.6 Patch Notes**
- New themes added
- Tournament tickets will require gems again after the first one that asks for an Ad watch.
- Added a fix to reduce lag caused by Chain Lightning
- Added a button on settings panel to show again the latest patch notes (currently only major patch notes, but we will improve on showing minor patch notes in-game too)
- Added extra options inside settings for players in countries under GDPR

## 2024-05-20 · Update

Hello Tower defenders! @here
A new update is rolling out now. We are fixing some bugs, adding some new themes and a change to how Ads increase coins each run. This change is only for players that doesn't have disabled Ads, everything is the same for players that already purchased disable Ads.

**Note**
> We are aware of bot sync issues and are planning some changes to address this in the next update.

**v0.23.5 Patch Notes**
- Now instead of an Ad be offered at the end of a run to increase coins gained, a new button will show up mid round where you can watch an Ad and get coin bonus for some time, coins gained while the Ad coin bonus is active will value x1.5.
- Now you can always watch another Ad to try another tournament attempt instead of charging gems after first Ad watched, players with Disabled Ads can retry indefinitely.
- Fixed an issue where sometimes an event was having all missions as the login mission.
- Fixed first entry on tournament leaderboard not correctly showing the tower skin and relic
- Fixed Prismatic Lines background issues when restarting a round with it active.
- Fixed Nuke not reseting the recharge count on activation.
- Fixed Demon Mode/Missile Barrage/Second Wind/Nuke recharges counting from round start, now they will only count after activation, also once fully recharged will stop counting until used again.
- Fixed Galaxy Compressor also reducing Demon Mode, Second Wind and Super Tower duration.
- Multiverse Nexus now will ignore disabled UW, getting the average cooldown only of active UWs.
- Fixed Common Module drop chance having a little lower real chance than stated.
- Elite Cells gained from elites now will correctly sums up when you have Elite Cells enhancements.
- Wave skip now should give you Elite Cells if it detects that an Elite would have spawned on the skipped wave.
- Wave skip now will try to give free ups on skipped waves.
- Fixed Wave Skip and Golden Combo float text info overlap, also Golden Combo info now will show with a yellow color to help distinguish it.
- Increased Wave skip, Golden Combo, Health/Attack skips and free ups floating text time by +1s, so you have more time to read.
- Fixed elites chance going back to 0% on high waves.
- More orbs should reduce orb speed less now.
- Scatter children should now correctly spawn even with a lot of enemies already on screen.
- Added a confirmation panel when unlocking new labs or new card slots.
- Increased max player username to 20 characters.
- You can no longer change username or avatar while participating in a tournament or offline.

Thank you all!

## 2024-04-27 · 0.23.4 · Bugfix

Hello everyone!
Minor patch is rolling out, mainly to add more themes and some bug fixes

**v0.23.4**
- Added buy multiplier for enhancements
- Dimension Core now should correctly use the value by its current rarity
- Fixed vampire damage showing wrong value on wave info panel
- Fixed some weekly box showing wrong gems given
- Fixed lightspeed shots sometimes not giving coins on killing hits
- Changed how the game calculates the timers for Demon Mode, Second Wind invincibility, Swamp and Super Tower, now will be more stable without differences between current game speed
- Added more event themes and relics

Thank you!

## 2024-04-15 · 0.23.3 · Update

Hey all!
Update **v0.23.3** already available to everyone, it fixes some bugs and we removed modules from showing up on profile, since this feature wasn't well received.

Thank you!

## 2024-04-11 · 0.23.1 · Note

Hey all!
Minor patch **v0.23.1** rolling out!

- Fixed only spawning Ray from the 3 new elite enemies

Thank you!

## 2024-04-11 · Update

Hello everyone! @here
Another major update is rolling out with exciting new enemies, upgrades and a lot of quality of life improvements!

**# v23 - Invaders Update**
Elite enemies from another galaxy are invading the Tower territory!
These mysterious enemies of triangle shape show up in all tiers. Their chances of appearing will increase more and more as you progress to higher waves.

There are 3 types of Elite enemies:
- **Vampire**
> Vampires drain Tower health constantly while they are in range. Wall and Energy Shield do not prevent this effect.
> While a Vampire drains the Tower, both Health Regen and Lifesteal are disabled.
> Vampires have high knockback resistance and drain doesn't activate thorns.
- **Scatter**
> Scatter will split into smaller versions of itself when defeated. The smaller versions will then split again.
> Scatters have high knockback resistance.
- **Ray**
> Once Ray reaches Tower range, it will charge for a time before firing a powerful ray at the Tower.
> Rays are completely immune to knockback.

All Elite enemies are immune to orbs, Death Ray, Shockwave, and Black Hole.

When defeated, Elite enemies will drop *Elite Cells*.
You will be able to use these cells to SPEED UP LABS!

**Lab Speed Up**
Elite Cells are used to activate a boost for lab slots to make them work faster, increasing their rate by up to 5x speed for up to 24 hours. The Elite Cell cost per boost increases with higher speed, duration, and number of labs being boosted.

**Workshop Enhancements**
To help repel these invaders, a lab research has been added to unlock workshop enhancements. This new panel offers various upgrades with percentage increases! The more coins you invest in enhancements, the more upgrade options will become available.

But that isn't all this update has to offer!  Check out the following improvements:

**New Features**
- Two new slots added to active cards.
- New epic card Nuke, when activated will kill onscreen enemies. Can be used at any time (similar to Demon Mode).
- New labs to recharge limited-use abilities after a number of waves: Second Wind, Demon Mode, Missile Barrage and the new Nuke.
- Wall Fortification lab added that allows Health Regen to increase Wall Health beyond its maximum value.
- Added ability to reroll daily missions (lab research to unlock).

**Modules Additions and Changes**
- After you stop rerolling module sub effects, a new panel will show up asking if you want to keep the new effects or rollback to the effects that you had at the start (reroll shards used will be spent either way).
- Modules can be marked as favorites now. These modules will show up first in inventory, can't be selected as fodder on merge, can't be shattered, and are completely ignored by auto merge (do manual merge or unfavorite it to use auto merge).
- Modules can be unmerged (lab research to unlock). The fodder modules will be converted to shards.
- Equipped modules will be visible on the player's profile.
- Fixed Astral Deliverance not applying bounce extra damage.

**Other Changes and Fixes**
- Optimization on enemy physics that allows us to completely remove Black Hole freeze.
- Fixed Chain Lightning not being able to chain more than 3 times.
- Fixed Tier 2 and 3 spawning more protectors than they should.
- Fixed Demon Mode dealing way higher damage than displayed.
- Various other minor improvements and bug fixes.

Please talk about this update in here https://ptb.discord.com/channels/850137217828388904/1227850353483972699

Enjoy!

## 2024-02-09 · 0.22.16 · Note

Hey all!

Balance patch for last HP changes is rolling out!

**v0.22.16**
- The workshop coins cost of HP and Regen from levels between 5000 and 6000 was adjusted to match the Damage costs for the same level range.
- Enemy damage was reduced a bit too much, we increased it up from tiers 12 - 15 (still lower than before)

This update will be mandatory to participate on next week tournaments.

Thank you for understanding!

## 2024-02-09 · Note

Hi everyone!

Because of the need of the last emergency patch, some changes that was planned for a future patch went out together.

The purpose of this changes are to make HP still have some relevance on later tiers, there still more changes planned that will come at a future update and all current changed values can be adjusted on balance patches.

- Greatly reduced enemy attack power from tiers 10 - 15
- Increased health max level to 6000. health gains are increased from level 5000 to 6000.
- Increase regen max level to 6000. regen gains are also increased from level 5000 to 6000.
- Increased package Recovery Amount max level to 300.
- Increased package max recovery level to 500.

Thank you!

## 2024-02-09 · 0.22.15 · Note

Hello again!

Another patch is rolling out **v0.22.15** and will be available soon, sounds like last patch introduced an issue for android users that was freezing the game.

iOS just released the v0.22.14, but this issue are Android exclusive so you can play normally, we are updating iOS to v0.22.15 anyway for players that swap devices between Android and iOS not have issue with cloud save.

Thank you!

## 2024-02-03 · 0.22.12 · Bugfix

Hi Folks!

**v0.22.12** is coming!
The focus of this update is injecting more themes in the game, but also there is various bugfixes and some requested QoL.

The themes overlapping is being fixed on this update, we know that some cool combinations could be created, but this behavior was never intended and could create lag because of multiple themes active at the same time.

It is currently at 20% rollout, we will up to 100% at end of the day (when iOS will be released too) if no issues found.

- Added a stun toggle for Poison Swamp
- Both, workshop mines and Inner Land Mine explosion effect will display its AoE radius
- Now when you equip a module the game will ask if you want to transfer the level of your previous equipped module to the new one (only if the new module is at level 1 and can reach the same level)
- When joining a tournament now the game will force update the profile too, so checking profiles in tournaments should be more reliable
- Added Black Hole priority, if more than one BH wants to suck an enemy the nearest BH will have priority
- Fixed Chrono Field+ ring moving when getting perks
- When auto merging rare+, modules that have another at legendary will have priority
- Fixed themes sometimes not correctly clearing when a new one is selected
- Fixed some themes overlapping when golden tower activates
- Fixed some themes not showing until tower fully spawns at the start of a round

Enjoy!

## 2024-01-21 · 0.22.10 · Note

Hello!
**v0.22.10** is under review and soon will be out!

This one is only to fix Rare+ and Epic modules with wrong values.

Thank you!

## 2024-01-21 · 0.22.9 · Note

Hi everyone!

**v0.22.9** is rolling out now!
A lot has changed and way more already in the oven for future updates, but lets see what was changed on this one:

**Modules auto merge!**
- It will show a panel with all possible merges, you can uncheck the merges you don't like.
- It will not handle the case of Epic+ -> Legendary, because this one depends a lot of personal choice of what you want to upgrade. It can handle every other case.

**Bounce shot rework!**
- We changed how bounce shot calculate the distance between enemies to be more accurate, at the same time a huge optimization was made to increase its performance.
- Now every bounce shot is in light speed, even if the main projectile was a normal one.

- Various labs was added for modules
- Shockwave size now have a slider on lab
- When rerolling a module effects, if you have at least one mythic or ancestral effect that isn't locked, a confirmation message will show up

**Balance changes**
- Modules main stat scaling was rebalanced, value will increase slower on lower levels, but higher levels will keep similar values of what is now

- Module Attack Speed effect changed
> from: C=0.5/R=1/E=1.5/L=2.5/M=5/A=8
> to: C=0.3/R=0.5/E=0.7/L=1/M=3/A=5

- Module Render Armor Chance effect changed
> from: L=1%/M=2%/A=4%
> to: L=2%/M=5%/A=8%

- Module Render Armor Mult was showing a value way higher than intended, it changed
> from: L=100%/M=200%/A=300%
> to: L=2%/M=5%/A=8%

- Module Defense Absolute effect changed
> from: C=50%/R=100%/E=200%/L=500%/M=1000%/A=3000%
> to: C=15%/R=25%/E=40%/L=100%/M=500%/A=1000%

- Module Cash Bonus effect changed
> from: C=0.2x/R=0.4x/E=0.7x/L=1.2x/M=1.6x/A=2.5x
> to: C=0.1x/R=0.2x/E=0.3x/L=0.5x/M=1.2x/A=2.5x

- Module Smart Missiles - Cooldown changed
> from: L=-3s/M=-6s/A=-8s
> to: L=-2s/M=-4s/A=-6s

- Multiverse Nexus unique effect changed to: Death Wave, Golden Tower and Black Hole will always activate at the same time, but the cooldown will be the average of those +20s/+10s/+1s/-10s

- Dimension Core unique effect changed to: Chain Lightning have 60% chance of hitting the initial target. Shock chance and multiplier is doubled. If a shock is applied again to the same enemy the shock multiplier will add up to a max stack of 5/10/15/20

- Harmony Conductor now will work on bosses, but boss chance is halved.

- Astral Deliverance extra range from tower range reduced from 10% to 3% (still better than before because of bounce shot rework)

**Bugfixes**
- Fixed an issue with Attack Speed that it wasn't shooting all the projectiles it should, mainly around 30 attack speed.
- Module drop chance cooldown for tournaments were calculated wrong, having a way less chance than it should
- Fixed Chrono Field+ increase range perk pushing CF+ ring outside of its normal range
- Fixed Enemy health level skip not adjusting correctly with the new tournament scaling
- Fixed an issue with health regen where it was not healing all that it should
- Fixed an issue with Wall regen and rebuild timer a bit off from the intended behavior
- Fixed round time desync

Happy tower defending!
- The Tower team

## 2024-01-04 · Note

Hello everyone!

First patch of the year is rolling out now!
The main change is an attempt to shorten tournament times, so players that can't play too much on tournament days have a fair chance to compete.
But there is other quality of life additions too.

**v0.22.6**
- Modules max button now will show a confirmation panel with max level possible and how much shards and coins it will cost
- Modules screen now have an inventory counter
- Added Rarity filter for modules
- Changed Mythic modules frame color a bit to be easier to distinguish against Epic modules for Blue-blind people
- Changed modules Plus frames to better distinguish against the normal ones
- Changed module unique effect description and info panel to better adapt to some languages
- Increased tournament enemies scaling each wave for all leagues
- Platinum and Champion leagues now will have 5 heats, one always will be more frequent bosses
- Improved Heat Conditions panel to show all heat conditions without needing to scroll down

Leaderboards will be reset soon, we are waiting some days to be sure there is no entries from older versions.

Also, next tournament will be version locked to this version to be fair with everyone.
iOS that normally takes more time, already is under review and should be available in time.

Happy tower defending!

Back to [Game Patch Notes](Game-Patch-Notes).

---

_Read from `PATCH_NOTES` in `@beardedunicorn/thetowersdk/knowledge`. Game data as of v30.0.0._
