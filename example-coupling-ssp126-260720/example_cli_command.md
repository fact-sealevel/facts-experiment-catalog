
This page contains the FACTS Experiment Builder (FEB) CLI command used to generate the `experiment-config.yaml` for this experiment. Note, it does not include the definition of workflows, which is done interactively after running the initial `feb setup-experiment` command. See the instructions below to replicate the workflows used in this example.

This command includes paths for input data used in the FACTS experiment. This example assumes you are executing the command from your FACTS2 workspace directory and that you have already run `feb init` and `feb check-data`. For more detail on these steps, see our [Setup Guide](https://github.com/fact-sealevel/facts-experiment-builder/blob/main/docs/SETUP.md). You can find more information on getting started and examples of how to use the FEB CLI command in the FEB [README](https://github.com/fact-sealevel/facts-experiment-builder/blob/main/README.md).

```shell
uv run feb setup-experiment --experiment-name experiments/example-coupling-ssp126 --climate-step fair-temperature --nsamps 1000 --scenario ssp126 --pyear-start 2020 --pyear-end 2150 --pyear-step 10 --baseyear 2005 --module-specific-input-data ./data/module_specific_input_data --shared-input-data ./data/shared_input_data --sealevel-step fittedismip-gris,deconto21-ais,bamber19-icesheets,larmip-ais,ipccar5-glaciers,ipccar5-icesheets,tlm-sterodynamics,kopp14-verticallandmotion,ssp-landwaterstorage --extremesealevel-step extremesealevel-pointsoverthreshold
```

- Respond 'y' to the first prompt (Received 'total_all_modules = True'. Do you want to define additional workflows with different combinations of modules? [y/N]:)
- Enter `'wf1f'` to the second prompt (Enter a name for this workflow (e.g. wf1):)
- Paste the following list of modules to the third prompt:
```
fittedismip-gris,ipccar5-glaciers,ipccar5-icesheets,tlm-sterodynamics,kopp14-verticallandmotion,ssp-landwaterstorage
```
- Enter 'y' to define another workflow
- Enter 'wf2f' to name the second workflow
- Paste the following list to specify modules for the second workflow:
```
fittedismip-gris,larmip-ais,ipccar5-glaciers,tlm-sterodynamics,kopp14-verticallandmotion,ssp-landwaterstorage
```