## Some terms
- "the chart" is https://mushymato.github.io/dl-sim-vue/#/, which is a static page showing DPS of everyone
- "websim" is https://wildshinobu.pythonanywhere.com/ui/dl_simc.html, which is the GUI for running DPS sims

## Related repositories
[dlsim-vue](https://github.com/dl-stuff/dlsim-vue): This is the source code of the chart's UI, it is set up as a submodule to `dl` under `/wwwsrc`.

[mushymato.github.io](https://github.com/Mushymato/mushymato.github.io): This is the repo of the github userpage currently serving the chart, it is set up as a submodule to `dl`, under `/www`. Since it is a user page, the `mushymato` part should be changed to your username. Of course you can change the deployment structure to deploy it elsewhere as long as you make corresponding changes in `dl` and `dlsim-vue`.

[dl-datamine](https://github.com/dl-stuff/dl-datamine): This is the datamine repo that helps with sim. The only part that directly feeds into sim is (/exporter/SkillShare.py)[https://github.com/dl-stuff/dl-datamine/blob/master/exporter/SkillShare.py] but it is vital for determining how new characters work. The pipeline of that repo does not work out of the box as some code related to manifest parsing is not public.

## Deployment Instructions
[Chart](https://github.com/dl-stuff/dl/wiki/ChartDeploy)

[Websim](https://github.com/dl-stuff/dl/wiki/WebsimDeploy)
