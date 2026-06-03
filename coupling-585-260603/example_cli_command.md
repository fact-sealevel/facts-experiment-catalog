This page contains the CLI command used to generate the `experiment-config.yaml` for this experiment. Note, it does not include the definition of workflows, which is done interactively after running the initial `feb setup-experiment` command.

```shell
uvx --from git+https://github.com/fact-sealevel/facts-experiment-builder@main feb setup-experiment --experiment-name coupling-585-260603 --climate-ste
p fair-temperature --sealevel-step fittedismip-gris,deconto21-ais,bamber19-icesheets,emulandice-ais,emulandice-gris,
emulandice-glaciers,larmip-ais,ipccar5-glaciers,ipccar5-icesheets,tlm-sterodynamics,kopp14-verticallandmotion,ssp-la
ndwaterstorage --extremesealevel-step extremesealevel-pointsoverthreshold --nsamps 2000 --scenario ssp585 --pyear-st
art 2020 --pyear-end 2150 --pyear-step 10 --baseyear 2005
```