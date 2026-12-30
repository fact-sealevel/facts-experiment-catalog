# v2_experiments/test_cvae2

- **experiment_name:** `v2_experiments/test_cvae2`
- **experiment_location:** `/Users/emmamarshall/Desktop/facts_work/facts_v2/facts2-workspace/v2_experiments/test_cvae2`
- **created:** 2026-12-30 15:29:27.476240 with `feb setup-experiment` (facts-experiment-builder 0.6.0)

This file records how this experiment was set up. The experiment itself is defined in
[`experiment-config.yaml`](experiment-config.yaml): edit that file, not this one.

## Recreate this experiment

Every option is listed with its value, defaults included, so the command recreates the
same experiment even if a later FEB version changes a default.

```bash
feb setup-experiment \
  --experiment-name v2_experiments/test_cvae2 \
  --climate-step fair2-climate \
  --sealevel-step cvae2-glaciers,cvae2-ais,cvae2-gis,ebm3-sterodynamics,caron18-gia,oelsmann24-verticallandmotion \
  --total-all-modules True \
  --pipeline-id abc123 \
  --scenario ssp245 \
  --baseyear 2015 \
  --pyear-start 2020 \
  --pyear-end 2100 \
  --pyear-step 10 \
  --nsamps 1000 \
  --location-file location.lst \
  --module-specific-input-data ./data/module_specific_input_data \
  --shared-input-data ./data/shared_input_data \
  --projection-scale local \
  --workspace-dir /Users/emmamarshall/Desktop/facts_work/facts_v2/facts2-workspace \
  --module-registry /Users/emmamarshall/Desktop/facts_work/facts_v2/facts2-workspace/facts-module-registry
```

Workflows in this experiment. If `setup-experiment` prompts for workflows, enter these
(`all-modules` is created automatically):

| Workflow | Modules |
| --- | --- |
| all-modules | cvae2-glaciers, cvae2-ais, cvae2-gis, ebm3-sterodynamics, caron18-gia, oelsmann24-verticallandmotion |
| wf1 | cvae2-ais,caron18-gia |

This recreates the experiment as `setup-experiment` created it. Values you filled in
`experiment-config.yaml` afterwards are not part of this command.
