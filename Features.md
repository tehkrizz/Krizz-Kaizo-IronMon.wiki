This ROM is intended to be a fully self-contained ROM for playing the [Kaizo IronMon challenge](http://ironmon.gg/). This means that there is no need to create new randomized ROMs for each attempt. Below is the full list of changes made by the patch.

* **Rule enforcement**
  * Instead of whiting out on loss, save data is deleted, and the game is reset.
  * Full randomization (per save game)
    * Random Starter
      * Cannot be an illegal mon
    * Random Stats
    * Random Abilities
      * Wonder Guard limited to Shedinja
      * No trapping abilities
    * Random Natures
    * Random Moves
      * HMs removed from move pool
      * Starters will have at least one damaging move
    * Random Items
    * Random TMs
      * TM compatibility is random
    * Random Evolutions
    * Random Trainer Pokemon
      * Fully evolved if 30+.
      * Rival maintains same starter (and evolution).
  * Illegal moves on starter are removed after rival fight
  * Illegal items and non-Gym TMs are stardust
    * This also prevents inventory from filling up with junk.
  * All Pokémon have Fluctuating Growth Rate, except legendaries
  * Wild Pokemon levels increased by 50%.
  * Trainer Pokemon levels increased by 50%.
  * Shops only sell balls and repels.
  * Boss trainers have +3 Pokemon
  * Cannot leave gyms/dojo after started until leader is defeated.
    * Step up to sign to warp to other side. 
    * Read sign to exit if a trainer has not been fought 
      * Or the leader is defeated, though the sign should disappear for all except Dojo.
    * Leader cannot be fought without fighting all trainers.
    * Can exit after leader fight.
    * See Known Issues
  * Healing items can only be used in battle.
  * No Pokecenter-like healing in Dungeons
  * Disabled VS Seeker.
  * Bill will no longer prompt to go to islands before Elite 4 is fought.

* **Quality of Life**
  * Settings default to fast text, set battle, and battle animations off.
  * Fast text is faster.
  * Quick Start
    * Intro skip
    * Spawn next to mom
    * Mom gives PC item, and warps to lab
    * Oak gives starter immediately
    * Massively reduced dialogue, including disabled tutorial
  * "Friendship Guide" in back right of Oak's lab. Can only be used if the starter can evolve via friendship, and if the rival hasn't been fought yet.
  * Start with running shoes and run indoors
  * Potion NPC has shorter dialogue
  * "Package Skip"
    * Head left at the end of route 1 to receive package.
  * Helper Nurses that will heal you around the world, but only if you aren't poisoned (until you have Fly).
    * Viridian Forest
    * Route 3
    * Cerulean City
    * Route 11
    * Route 25
    * Route 9
    * Route 8
    * Route 12 (North and South)
    * Route 13
    * Route 16
    * Route 17
    * Route 19
  * "Trainers defeated" signs that display "# out of # trainers defeated" on most routes and dungeons.
    * If a route has a Helper Nurse, the sign will be next to her. (specific locations will be added in another wiki entry)
  * Faster PokeCenter nurses
  * Running shoes NPC reduced dialogue
  * Mart NPC outside Mt.Moon to buy repels
  * Hidden items are pre-spawned and only spawn once.
    * Mt.Moon uses default mechanics
  * HM moves can be used without knowing the move
    * No Pokemon is compatible with HMs
  * Double battles can be fought with one Pokemon
    * Do not enter a double battle with two mons. You will probably die.
    * See known issues
  * Disabled 'Previously' quest log on load
  * Prompts re-use for repels
  * Cut trees stay cut
    * Islands are not included
  * Pressing B in a wild battle will move the cursor to run

* **Extensions**
  * [Default Choices Maker](https://github.com/tehkrizz/IronMon-Tracker-Extension-DefaultChoices/releases/latest)
    * Default player name, gender, and rival name without additional patches. 
  * [Krizz’s Kaizo Tracker Helper](https://github.com/tehkrizz/Krizz-Kaizo-IronMon/releases/latest)
    * Fixes ability tracking
    * Allows favorites system for starting mon

* **Known Issues**
  * Double battles show a clone of the player's mon. They function as if they are a fainted pokemon, though they will technically be hit by AoE moves. This does not hurt the player's mon twice, or have any other impact on the battle. Do not enter a double battle with two mons. You will probably die.
  * In Surge's gym, talk to a NPC again for the lasers to be disabled after defeating all 3.

**CREDITS**
* The [Universal Pokemon Randomizer](https://github.com/Ajarmar/universal-pokemon-randomizer-zx) was referenced for BST randomizing method.
* The [Pokemon Emerald Decomp Tutorials](https://github.com/pret/pokeemerald/wiki/Tutorials) were used as a reference for several QoL changes that I ported into FireRed.
* The PRET and IronMon Discords for both having developers willing to help when needed.