# Multiscale reorganization of brain and behavior under large-scale electrical perturbation induced by electroconvulsive therapy

Code accompanying the above manuscript.

## `notebooks`

Analysis notebooks used for the main analyses described in the manuscript:

-   [01_generate_niftis_for_cnm.ipynb](notebooks/01_generate_niftis_for_cnm.ipynb) converts Sleuth coordinate files into NIfTI images required for coordinate-based network mapping (CNM) using the pipeline published by Peng et al. 2018.
-   [02_get_abagen_genes.ipynb](notebooks/02_get_abagen_genes.ipynb) downloads parcellated gene expression maps from the Allen Human Brain Atlas (AHBA) for subsequent analyses.
-   [03_myelin_neurotrophins.ipynb](notebooks/03_myelin_neurotrophins.ipynb) analyses intracortical myelin and neurotrophin-related gene expression, including spin-test correlations and ridge regression models.
-   [04_network_correspondence.ipynb](notebooks/04_network_correspondence.ipynb) quantifies overlap between ECT-derived brain networks and canonical functional brain networks using the configuration file [04_network_correspondence.config](notebooks/04_network_correspondence.config).
-   [05_meg_analysis.ipynb](notebooks/05_meg_analysis.ipynb) analyses relating ECT brain maps to MEG-derived electrophysiological measures using spatial correlations and spin tests.
-   [06_neurotransmitters.ipynb](notebooks/06_neurotransmitters.ipynb) contains neurotransmitter receptor/transporter analyses, including dominance analysis.
-   [07_neurosynth.ipynb](notebooks/07_neurosynth.ipynb) contains functional decoding analyses using Neurosynth spatial correlations.
-   [08_response_specificity.ipynb](notebooks/08_response_specificity.ipynb) individual-level analyses examining response association (ridge regression) and ECT specificity (multinomial logistic regression) using the separate HCP-PDC dataset.

## `figures`

Notebooks used to generate manuscript figures. These notebooks create the statistical panels and plots.

## `data`

Contains [source_data_file.xlsx](data/source_data/source_data_file.xlsx).

## `manuscript`

The [manuscript](manuscript) folder contains the manuscript preprint as a PDF.

# 
