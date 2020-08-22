To update an adventurer's rotation and equipment, you need to edit the adv/*.py file of the adventurer then run the sim.

## Running
Python 3.7+

```
python adv/[someone].py [loglevel(-4,-3,-2,-1,0,1,2)] [teamdps] [mass sim]
```
or
```
./sim [someone] [loglevel(-4,-3,-2,-1,0,1,2)] [teamdps] [mass sim]
```
or
```
./sim.bat [someone] [loglevel(-4,-3,-2,-1,0,1,2)] [teamdps] [mass sim]
```


## Annotated `xania.py` example:
```py
from core.advbase import *
from slot.a import * # import wyrmprint (amulet) classes
from slot.d import * # import dragon classes
# note: from slot.w import * imports weapons, but it is rarely used
# note: some adv.py files lack these imports, because they are using defaults
#       you can find the defaults in:
#           /conf/slot_common.py (prints)
#           /slot/d/<element>.py (dragons)
#           /slot/w/<weap type>.py (weapons)

# boilerplate
def module():
    return Xania

class Xania(Adv):
    # the passives of the adventurer, should be left alone
    a1 = ('s',0.35)

    # conf defines the parameters of the sim
    conf = {}
    conf['slots.a'] = Candy_Couriers()+Me_and_My_Bestie() # must be valid classes as defined in /slot/a/all.py
    # Xania is using the default, but this is how you would set dragon and weapon
    # conf['slots.d'] = Gala_Mars()
    # conf['slots.w'] = Agito2_Brisinga()

    # ACL is a python like DSL for character actions
    # lines starting with hash (#) are comments
    # each line is evaluated in order
    # the transpiler is in /core/acl.py
    conf['acl'] = """
        # all actions are used only when they are possible (i.e. when SP is full)
        # conditions apply further restrictions on when they are used
        # shift into dragon, after using a skill
        `dragon.act('c3 s s end'),s
        # use s3, when agito s3 buff inactive and after the 5th combo
        `s3, not self.s3_buff and x=5
        # use s1
        `s1
        # use s4, but do not interrupt combo start ups
        `s4,cancel
        # use s2, after the 5th combo
        `s2,x=5
        """
    # coab/chain coabs, see /conf/chains.json for full list
    coab = ['Blade', 'Marth', 'Joe']
    # skill shares, name must be spelled exactly like the class name, including any _
    share = ['Kleimann']
    # affliction res settings
    conf['afflict_res.burn'] = 0

    # functions in the adv class implement their kits and can vary greatly
    def s1_proc(self, e):
        self.afflics.burn(e.name,100,0.803)

    def s2_proc(self, e):
        self.afflics.burn(e.name,100,0.803)

# boilerplate
if __name__ == '__main__':
    from core.simulate import test_with_argv
    test_with_argv(None, *sys.argv)
```