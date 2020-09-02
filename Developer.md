## Some terms
- "the chart" is https://mushymato.github.io/dl-sim-vue/#/, which is a static page showing DPS of everyone
- "websim" is https://wildshinobu.pythonanywhere.com/ui/dl_simc.html, which is the GUI for running DPS sims

## Related repositories
[dlsim-vue](https://github.com/dl-stuff/dlsim-vue): This is the source code of the chart's UI, it is set up as a submodule to `dl` under `/wwwsrc`.

[mushymato.github.io](https://github.com/Mushymato/mushymato.github.io): This is the repo of the github userpage currently serving the chart, it is set up as a submodule to `dl`, under `/www`. Since it is a user page, the `mushymato` part should be changed to your username. Of course you can change the deployment structure to deploy it elsewhere as long as you make corresponding changes in `dl` and `dlsim-vue`.

[dl-datamine](https://github.com/dl-stuff/dl-datamine): This is the datamine repo that helps with sim. The only part that directly feeds into sim is [/exporter/SkillShare.py](https://github.com/dl-stuff/dl-datamine/blob/master/exporter/SkillShare.py) but it is vital for determining how new characters work. The pipeline of that repo does not work out of the box as some code related to manifest parsing is not public.

## Deployment Instructions
[Chart](https://github.com/dl-stuff/dl/wiki/ChartDeploy)

[Websim](https://github.com/dl-stuff/dl/wiki/WebsimDeploy)

## Development Instructions

### Adding a new adventurer
To implement a new adventurer (let's say Gala_Cube), the following files need to be edited:
- `/conf/advconf.json` needs a new entry containing the stats and framedata of Gala_Cube, the structure should be consistent with existing entries.
- `/conf/skillshare.json` can be generated from `dl-datamine` or manually updated with Gala_Cube's skill share.
- `/conf/chains.json` needs a new entry if Gala_Cube has a unique combination of coab and chain coab. The syntax is same as abilities. Note that the entries are sorted by element, unlike `advconf.json`.
- `/adv/Gala_Cube.py` should contain the actual implementation, details of how to implement the character varies greatly, look to other adv.py files for inspiration. Consult the [contributor's guide](https://github.com/dl-stuff/dl/wiki/Contributor) for what an typical adv.py looks like 
  - Most of the classes you need are in `/core/advbase.py`
  - Alt combo and alt FS classes are in `/module/x_alt.py`
  - Bleed is in `/module/bleed.py`
  - Skills may behave differently when shared or crash due to lack of adventurer specific attributes. To account for these things, implement the static method `prerun_skillshare(adv, dst)`. There is a dummy function and a dummy class in `/core/dummy.py` to use in place of real classes.

### Adding a new dragon
To implement a new dragon, the `/slot/d/<element>.py` file needs to be edited with a new class. 
- `ele` and `att` is the dragon's element and max attack stat
- `a` is a list of the dragon's ability parameters
- `dragonform` is a dictionary containing the framedata of the dragon's shapeshift.
- depending on their aura/skill, the `ds_skill` and `oninit` may need to be implemented.

### Adding a new wyrmprint
To implement a new wyrmprint, the /slot/a/all.py file needs to be edited with a new class.
- `att` is the max attack stat
- `a` is the abilities
- new abilities on wyrmprints should be implemented in `/ability/__init__.py` since they are more likely to be reused down the line

## Nitty Gritty Details

### Modifiers - `/core/advbase.py`
Modifiers refer to damage modifiers used in `dmg_formula`, in `/core/advbase.py`. Each modifier belongs to a type (att, crit, sd, fs, killer) that defines the general target of the modifier and a order where mods of the same order are additive, while mods of different orders are multiplicative. Generally, modifiers should be accessed through abilities and buffs instead of directly, and the value of a modifier should be queried through `self.mod(name)`.

### Abilities - `/ability/__init__.py`
At runtime, the various ability params attached to adventurers, prints, dragons, and weapons are processed and then initialized in `/slot/__init__.py`.

The parameters of an ability generally take this format:
```
('abilityclassname_extra_info', value, condition, ...)
```
The `abilityclassname` portion of the first param should be a key of `ability_dict` while the target class is the value, and the whole tuple will be splat into the class. The remaining parts of the first param is generally used for varients, for example `k_paralysis` for paralysis punisher. Refer to the constructors of each class to see how the params are used.

After constructing the class, the `oninit` function is called to do any initialization that requires a reference to the `adv` instance.

### Actions - `/core/advbase.py`
Each action in the game is abstracted as startup -> proc -> recovery. Actions can be interrupted by other actions during startup such that proc does not occur, and canceled by other actions during recovery after the proc has already executed.

DPS simulation is essentially a series of actions performed by the character, based on ACL logic. The sim's system of actions is not as fine grained as the actual game, where a single action can have multiple proc. 

In terms of implementing a single character, defining the behavior of various `_proc` functions is generally enough. Certain actions such as multilevel force strike may require special handling, due to the sim being designed before those systems were in game. For alt fs and alt combo, x_alt.py contains classes to handle the set up of alternate action and procs.

### Dragonforms - `/core/dragonform.py`
Dragons are implemented as a special Action that does not follow standard behavior of actions described above. The class is really a handler that manages multiple actions, while pretending to be an Action class to be compatible with normal ACL

### Affliction - `/core/afflict.py`
Affliction efficiency is done by computing expected value. The states are updated when the adventurer casts affliction and when the timer expires. This expected value is used to calculate the damage of DoT and the efficiency of various abilities, most notably killers.

### Log - `/core/log.py`
Various functions make calls to log to record damage inflicted, skill use, and so on. It is then read by `/core/simulation.py` to produce outputs.

### ACL - `/core/acl.py`
ACL is the domain specific language used for adventurer logic, and this is where it is transpiled to python.

### Config - `/core/config.py`
A dict that supports multilevel attribute access, for holding sim settings.

### CTX - `/core/ctx.py`
Some black magic stuff.