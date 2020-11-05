## Some terms
- "the chart" is https://wildshinobu.pythonanywhere.com/dl-sim-vue/#/, which is a static page showing DPS of everyone
- "websim" is https://wildshinobu.pythonanywhere.com/ui/dl_simc.html, which is the GUI for running DPS sims

## Related repositories
[dlsim-vue](https://github.com/dl-stuff/dlsim-vue): This is the source code of the chart's UI, it is set up as a submodule to `dl` under `/wwwsrc`.

[mushymato.github.io](https://github.com/Mushymato/mushymato.github.io): This is the repo of the github userpage currently serving the chart, it is set up as a submodule to `dl`, under `/www`. Since it is a user page, the `mushymato` part should be changed to your username. Of course you can change the deployment structure to deploy it elsewhere as long as you make corresponding changes in `dl` and `dlsim-vue`.

[dl-datamine](https://github.com/dl-stuff/dl-datamine): This is the datamine repo that helps with sim. The two relevant files are [/exporter/SkillShare.py](https://github.com/dl-stuff/dl-datamine/blob/master/exporter/SkillShare.py) that generates skillshare.json and (/exporter/AdvConf.py)[https://github.com/dl-stuff/dl-datamine/blob/master/exporter/AdvConf.py] which generates adventurer, dragon, weapontype, and wyrmprint conf json files. The pipeline of that repo does not work out of the box as some code related to manifest parsing is not public, but manifests are archived there.

## Deployment Instructions
[Chart](https://github.com/dl-stuff/dl/wiki/ChartDeploy)

[Websim](https://github.com/dl-stuff/dl/wiki/WebsimDeploy)

## Development Instructions

### Adding a new adventurer
To implement a new adventurer (let's say Gala_Cube), the following files need to be edited:
- `/conf/adv/Gala_Cube.json` needs to be created, usually populated with from `AdvConf.py`. The majority of generic mechanics such as SP gain, buffs, and skill modifiers are described in the form of hitattr objects, consult advbase.py hitattr_make to see how they are consumed.
- If special implementation is needed, create `adv/gala_cube.py` like so:
```py
from core.advbase import *

class Gala_Cube(Adv):
    ...

variants = {None: Gala_Cube}
```
- `/conf/skillshare.json` can be generated from `dl-datamine` or manually updated with Gala_Cube's skill share.
- `/conf/chains.json` needs a new entry if Gala_Cube has a unique combination of coab and chain coab. The syntax is same as abilities. Note that the entries are sorted by element.
- `/adv/gala_cube.py` should contain any additional implementation that the hitattr system alone cannot handle. For some reoccuring mechanics like stances, you can subclass things in `module/template.py`.

### Adding a new dragon
To implement a new dragon, first generate new dragon confs with AdvConf.py, then if they require special implementation, add a new subclass of `DragonBase` in `core/slots.py`.

### Adding a new wyrmprint
Wyrmprints are 100% automated, but if there are new abilities, they should be implemented in `core/ability.py`.

## Nitty Gritty Details

### Modifiers - `/core/modifiers.py`
Modifiers refer to damage modifiers used in `dmg_formula`, in `/core/advbase.py`. Each modifier belongs to a type (att, crit, sd, fs, killer) that defines the general target of the modifier and a order where mods of the same order are additive, while mods of different orders are multiplicative. Generally, modifiers should be accessed through abilities and buffs instead of directly, and the value of a modifier should be queried through `self.mod(name)`.

### Abilities - `/core/ability.py`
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

### ACL - `/core/acl.py` and `/core/acl.lark`
ACL is the domain specific language used for adventurer logic. The parse tree derived from the acl input drives the simulation.

### Config - `/core/config.py`
A dict that supports multilevel attribute access, for holding sim settings.

### Extra Modules - `/module`
* `bleed.py`: covers bleed DOT mechanics
* `template.py`: some subclasses of Adv for things like stance and rng on crit.

### CTX - `/core/ctx.py`
Actual black magic stuff.