![](https://imgur.com/VQJkEXU.png)
<details> 
<summary>See Full config file</summary>


```
#################################################################
#		      NonSquareMines				#
#		      Configuration				#
#################################################################

#Use it if you want to bypass worldguard build protections in mines.
#Putting it to true will let the minable blocks to be able to break without
#an worldguard region with build allow
bypassWorldGuard: true

#Seconds to check if the mines have to reset
secondsToCheckResets: 1

#Seconds to update every signs or holographics
secondsToUpdateSigns: 1

#Material used to build the reset blocks of a mine in the creation
materialForMine: 'GOLD_BLOCK'

#Enable this if you want that the blocks that users put in a mine disappears in X seconds
autoDisappearPlacedBlocks: true

#Use it only if autoDisappearPlacedBlocks is enabled
secondsToDisappearBlocks: 6

#Use it only if autoDisappearPlacedBlocks is enabled
whitelistBlocksDisappear:
  - 'BEACON'

#Async Resetting mine to avoid lag when a huge mine resets. 
#Totally recommended to have it true
asyncResetMine: true

#If asyncResetMine is true this var sets the amount of blocks that will get in queue
blocksResetsPerTask: 1000

#Ticks to reset a queue of blocks if asyncResetMine is set to true
ticksDelayPerTask: 1

#Layouts for signs and holographics:
#%current_per% -> Current percentage mined
#%minename% -> Mine name
#%broken% -> Blocks broken
#%total% -> Total blocks of the mine
#%reset_per% -> Reset Percentage
#%reset_time% -> Reset time left
#%composition% -> Block composition of the mine (Just for holographics)
#%text_composition% -> Block composition of the mine just using text (Just for holographics)
layouts:
  default:
  - 'Mine: &a%minename%'
  - '&b%broken% &fmined'
  - '&b%current_per% &r% mined'
  - Reset @ &c%reset_per%&0%
```
</details>
