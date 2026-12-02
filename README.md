<h1 align="center">Compute Empty-Room SSP Projectors</h1>

<p align="center">
  Computes SSP (signal-space projection) projectors from an empty-room MEG recording with MNE-Python, to identify and later remove environmental noise.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.645"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.645-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Computes SSP (signal-space projection) projectors from an empty-room MEG recording with MNE-Python, to identify and later remove environmental noise.**

Reads a continuous empty-room recording with `mne.io.read_raw` and computes SSP projectors on it with `mne.compute_proj_raw`: the data between `start` and `stop` are cut into `duration`-second chunks, and the leading components of their covariance are kept per channel type (`n_grad` gradiometer, `n_mag` magnetometer and `n_eeg` EEG vectors). Saves the projectors (`proj.fif`, written with `mne.write_proj`) and a topomap of them; `product.json` shows the topomap. Use it to build empty-room projectors to apply to subject recordings in later preprocessing. It needs a continuous empty-room recording.

| | |
|---|---|
| **Inputs** | `neuro/meg/fif` |
| **Outputs** | `neuro/meeg/mne/projection` · `raw` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.645](https://doi.org/10.25663/brainlife.app.645) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `fif` | `neuro/meg/fif` | yes | Continuous empty-room recording (`.fif`). A missing or blank `fif` stops the App with an error message in `product.json`. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/projection` (tags `proj`, `emptyroom`) | Empty-room SSP projectors (`proj.fif`). |
| `out_figs` | `raw` (tag `proj_image`) | Topomap of the projectors (`emptyroom_projectors.png`). |

<details>
<summary><b>Parameters</b> (10)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `start` | number | `required` | Time (s) at which to start computing the projectors. A blank value is rejected by MNE (`TypeError`). |
| `stop` | number | `required` | Time (s) at which to stop computing the projectors. Blank (or `0`) means the end of the recording. |
| `duration` | number | `required` | Length (s) of the chunks the data are cut into. Blank (`None`) disables chunking, and `reject` and `flat` are then ignored. |
| `n_grad` | number | `required` | Number of projection vectors for gradiometers. A value between 0 and 1 is read as the fraction of variance to explain. A blank value is rejected by MNE (`TypeError`). |
| `n_mag` | number | `required` | Number of projection vectors for magnetometers. A value between 0 and 1 is read as the fraction of variance to explain. A blank value is rejected by MNE (`TypeError`). |
| `n_eeg` | number | `required` | Number of projection vectors for EEG channels. A value between 0 and 1 is read as the fraction of variance to explain. A blank value is rejected by MNE (`TypeError`). |
| `reject` | string | `required` | Peak-to-peak rejection thresholds for the chunks, used only when `duration` is set. Blank (`None`) rejects nothing. MNE requires a dict, so on brainlife.io (a text field) leave it blank; in a local `config.json` it can be a JSON object such as `{"mag": 4e-12}`. |
| `flat` | string | `required` | Flatness thresholds for the chunks, used only when `duration` is set. Blank (`None`) rejects nothing. MNE requires a dict, so on brainlife.io (a text field) leave it blank; in a local `config.json` it can be a JSON object such as `{"mag": 1e-15}`. |
| `n_jobs` | number | `required` | Number of parallel jobs. Blank (`None`) runs sequentially. |
| `meg` | enum | `required` | `separate` computes the magnetometer and gradiometer projectors separately; `combined` computes them jointly, which requires `n_mag` equal to `n_grad`. A blank value is rejected by MNE (`ValueError`). |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.645](https://doi.org/10.25663/brainlife.app.645).
2. Select the input `fif`: a `neuro/meg/fif` dataset holding an empty-room recording from your project.
3. Set the number of projection vectors per channel type (`n_grad`, `n_mag`, `n_eeg`) and, if needed, the time window (`start`, `stop`) and chunk `duration`.
4. Press **Execute**.
5. The projectors (`proj.fif`) and the topomap figure are saved to your project.

### Locally

You need Singularity/Apptainer, which pulls the image `brainlifemeeg/mne:1.12.1` named in `main`.

1. Clone the App with its `brainlife_utils` submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/emptyroom-proj.git
   cd emptyroom-proj
   ```

2. Create a `config.json` with the input path and the parameters:

   ```bash
   cat > config.json <<'EOF'
   {
       "fif": "/path/to/empty-room_raw.fif",
       "start": 0,
       "stop": null,
       "duration": 1,
       "n_grad": 2,
       "n_mag": 2,
       "n_eeg": 0,
       "reject": null,
       "flat": null,
       "n_jobs": 1,
       "meg": "separate"
   }
   EOF
   ```

3. Run the App:

   ```bash
   ./main
   ```

   The projectors are written to `out_dir/` and the figure to `out_figs/`; `product.json` is written to the current directory.

## Configuration Parameters

The input path is the config key `fif`; a missing or blank `fif` stops the App with an error message in `product.json`. The other keys are the projector parameters below. The App reads every one of them directly, so each must be present in `config.json` (an absent key raises a `KeyError`), and `load_config()` converts blank strings to `None` before use; the `config.json` shipped with the App holds example values, not defaults. A blank value works for `stop`, `duration`, `reject`, `flat` and `n_jobs`. MNE rejects `None` for `start`, `n_grad`, `n_mag`, `n_eeg` and `meg`, so a value must be given for those.

| key | type | default | description |
|---|---|---|---|
| `start` | number | `required` | Time (s) at which to start computing the projectors. A blank value is rejected by MNE (`TypeError`). |
| `stop` | number | `required` | Time (s) at which to stop computing the projectors. Blank (or `0`) means the end of the recording. |
| `duration` | number | `required` | Length (s) of the chunks the data are cut into. Blank (`None`) disables chunking, and `reject` and `flat` are then ignored. |
| `n_grad` | number | `required` | Number of projection vectors for gradiometers. A value between 0 and 1 is read as the fraction of variance to explain. A blank value is rejected by MNE (`TypeError`). |
| `n_mag` | number | `required` | Number of projection vectors for magnetometers. A value between 0 and 1 is read as the fraction of variance to explain. A blank value is rejected by MNE (`TypeError`). |
| `n_eeg` | number | `required` | Number of projection vectors for EEG channels. A value between 0 and 1 is read as the fraction of variance to explain. A blank value is rejected by MNE (`TypeError`). |
| `reject` | string | `required` | Peak-to-peak rejection thresholds for the chunks, used only when `duration` is set. Blank (`None`) rejects nothing. MNE requires a dict, so on brainlife.io (a text field) leave it blank; in a local `config.json` it can be a JSON object such as `{"mag": 4e-12}`. |
| `flat` | string | `required` | Flatness thresholds for the chunks, used only when `duration` is set. Blank (`None`) rejects nothing. MNE requires a dict, so on brainlife.io (a text field) leave it blank; in a local `config.json` it can be a JSON object such as `{"mag": 1e-15}`. |
| `n_jobs` | number | `required` | Number of parallel jobs. Blank (`None`) runs sequentially. |
| `meg` | enum | `required` | `separate` computes the magnetometer and gradiometer projectors separately; `combined` computes them jointly, which requires `n_mag` equal to `n_grad`. A blank value is rejected by MNE (`ValueError`). |

## Technical Details

The projectors are computed with `mne.compute_proj_raw`. Channels marked as bad in the recording are excluded. The projectors are saved with `mne.write_proj` and are not applied to the data; apply them in a later step (for example when preprocessing the subject recordings). The topomap is drawn with `mne.viz.plot_projs_topomap`.

## Limitations

- After `main.py` finishes, `main` rewrites `product.json`, so the final `product.json` holds only the topomap image (titled "Epochs image") and not the success message written by `main.py`.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Compute Empty-Room SSP Projectors. brainlife.io App. [doi:10.25663/brainlife.app.645](https://doi.org/10.25663/brainlife.app.645)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)
- Saeed Zahran (https://github.com/zahransa)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
