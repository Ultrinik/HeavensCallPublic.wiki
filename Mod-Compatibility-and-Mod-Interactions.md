# Special Mod Interacions

* [MiniMAPI](https://steamcommunity.com/sharedfiles/filedetails/?id=1978904635): Highly recommended. Without it, the room will still spawn and function properly, but it won’t show up correctly on the map.
* [Enhanced Boss Bars](https://steamcommunity.com/sharedfiles/filedetails/?id=2635267643): Bosses have custom icons and health bars.
* [Revelations](https://steamcommunity.com/sharedfiles/filedetails/?id=2880387531): Astral Challenge Room can spawn in both Glacier and Tomb.
* [MiniMAPI](https://steamcommunity.com/sharedfiles/filedetails/?id=1978904635): The following options are present  
Change spawn chances of the Inner Planet Astral Challenge Room.  
Change spawn chances of the Outer Planet Astral Challenge Room.  
Change spawn chances of the Lunar Pact Room.  
Disable/Enable Uranus weather.  
Disable/Enable Neptune weather.  
Change Uranus to an alternative version of questionable quality of himself (for those who don't like butts).  
Disable/Enable Ultra Secret Room reskin.  
Disable/Enable Treasure and Void portal after Inner Planet Battle.  
  
Luna has [new toys](https://github.com/Ultrinik/HeavensCallPublic/wiki/Inner-planets#luna-the-tainted) if any of the following mods is enabled: [Fiend Folio](https://steamcommunity.com/sharedfiles/filedetails/?id=2851063440), [Revelations](https://steamcommunity.com/sharedfiles/filedetails/?id=2880387531), [Tainted Treasure](https://steamcommunity.com/sharedfiles/filedetails/?id=2818356312) and [Alt Horsemen](https://steamcommunity.com/sharedfiles/filedetails/?id=2530772508)

# Add an item to the Astral Challenge Room Pool
The room has a 65% chance of grabbing an item from the Planetarium item pool, so any items that are added to it (let’s say the ones from [Andromeda](https://steamcommunity.com/sharedfiles/filedetails/?id=2722017893)) are going to spawn here as well!

If the game doesn’t take an item from the Planetarium pool, it will take it from a custom pool. To add items to it, write the following code somewhere in the .lua of your mod:

>if HeavensCall then  
> &emsp; HeavensCall:AddItemToPool( *** )  
>end  

Where *** is your item id