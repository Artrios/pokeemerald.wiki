Welcome to Artrios/paccy's pokeemerald fork wiki!

## DX2 (to be renamed)
This is the biggest branch I'm currently working on.

The aim of this hack is to update Pokemon Emerald with Gen 6 features so it acts as a sister version to ORAS.
It uses the RHH master branch as a base and a complete list of features added can be found on it's [README](https://github.com/Artrios/pokeemerald/blob/Emerald_DX2/README.md).

## frontier_expansion
This branch uses the RHH master branch and modifies the Battle Frontier to have up to Gen 6 Pokemon.

Doing everything manually is a lot of work so I automated some steps, so it is currently not perfect but I'm happy with it.
I basically copied the smogon Gen 6 movesets (sorry if you want later gens) and converted them to the format in [`src/data/battle_frontier/battle_frontier_mons.h`](https://github.com/Artrios/pokeemerald/blob/frontier_expansion/src/data/battle_frontier/battle_frontier_mons.h) with a script.
I will be tweaking and improving it when I can. Any suggestions or pull requests are welcome.
But because of how it was done here are a few things that should be noted:
* The moveset chosen from smogon is the first moveset in the highest tier that Pokemon is in (without holding a mega stone).
* Pokemon with no moveset had one chosen for them.
* Nearly every second new Pokemon added uses a Life Orb (I'll change some of them for diversity's sake).
* Similarly pretty much every Pokemon in the Little Cup tier held an Eviolite. That has been removed and they're currently not holding anything.
* The Battle Frontier has it's own tier system (kinda seperated out in [`include/constants/battle_frontier_mons.h`](https://github.com/Artrios/pokeemerald/blob/frontier_expansion/include/constants/battle_frontier_mons.h))
* Weaker Pokemon have 1 entry
* Pokemon a bit stronger have 2
* Most last stage Pokemon have 4
* Some of the strongest non-legendaries have 8
* Legendaries have 6
* Dragonite and Tyranitar have 10
* The old Pokemon have variations of their movesets, new Pokemon have just the 1 (for now)
* New Pokemon were added to trainer semi-automatically. I chose a similar old Pokemon for each new Pokemon, every trainer capable of using the old pokemon had the new Pokemon added to their roster. Eg. Every trainer with Caterpie now has Scatterbug too. Might make some changes to the rosters.
* Finally, I am not a competitive player so it is probably far from balanced :)

## DX
Don't use this, use DX2 instead. I stopped working on this for a while and when I came back merging with master would've been too much work so I restarted instead.

