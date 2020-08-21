The `dl` repo should be set up like this:
```
/dl
    /www <- clone of <yourusername>.github.io
    /wwwsrc <- clone of dlsim-vue
    deploy.py
    ...
```
To update the chart with new results of an adventurer defined in /adv/adventurer.py:
```
python deploy.py adventurer.py -c
```

Multiple adventurers can be specified at once:
```
python deploy.py adv1.py adv2.py -c
```

There are also 3 predefined batch options:
```
python deploy.py [quick|slow|all] -c
```
- `quick` deploys all adventurers that only run once, defined in chara_quick.txt and chara_sp_quick.txt
- `slow` deploys all adventurers that run 1000 times due to RNG in their kits, defined in chara_slow.txt. This takes a long time.
- `all` deploys everyone, this also takes a long time.

Lastly there are 3 config params:
- `-c` stands for combine, which merges all the data. This is required if you want the data to show up in chart
- `-m` stands for mass sim, required for deploying a slow character
- `-sp` stands for special, required for deploying a character in the "special" page