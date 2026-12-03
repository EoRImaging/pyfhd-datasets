# FHD Extracts: MWA

## std_1061316296

This is a 2013 golden day zenith pointed obsid. The FHD run was a fairly standard
calibration run. The extraction was done to create small input and output files
to test various function. Full extraction script in `extraction.pro`.

### Inputs

- `1061316296_obs.sav`: The unedited obs structure file. 
  - **Shapes**: *128 tiles, 56 times, 384 frequencies, 2 polarizations,
  8128 baselines, 455168 baseline-times.*
- `cut_down_obs.sav`: A file containing a cut down version of the obs structure
with just the first 2 times.
  - **Shapes**: *128 tiles, 2 times, 384 frequencies, 2 polarizations,
  8128 baselines, 16256 baseline-times.*
- `cut_down_params.sav`: A file containing a cut down version of the params
structure, with just the first 2 times.
  - **Shapes**: *128 tiles, 2 times, 8128 baselines, 16256 baseline-times.*
- `cut_down_psf.sav`: A file containing a cut down version of the psf structure
with just the middle 2 frequencies, first 2 beams (they're all the same) and
1 pixel offset (the zeroth one).
  - **Shapes**: *2 polarizations, 2 frequencies, 2 beams, 1 pixel offset, 196
  kernel elements (psf_dim=14).*
- `cut_down_vis_model.sav`: A file containing a cut down set of model visibilities
with all frequencies and pols but only 75 baselines and 1 time. Used for testing
delay filters.
  - **Shapes**: *2 polarizations, 384 frequencies, 1 time, 75 baselines, 75 
  baseline-times.*

### Outputs

- `beam_image.sav`: The output of `beam_image` called with the obs and cut down
psf structures and dimension=256 for one frequency and 2 pols.
  - **Shapes**: *2 polarizations, 1 frequencies, 256x256 pixels.*
- `psf_base_superres.sav`: The output of `beam_power` called with the obs and a
cut down version of the antenna structure with 2 frequencies and a psf resolution
of 10 (vs typical 100).
  - **Shapes**: *2 polarizations, 2 frequencies, 140x140 pixels.*
- `gleam_v2_rlb2019_cut_cal_src_list.sav`: The output of `generate_source_cal_list`
called with the obs and cut down psf structures and the
`fhd_extracts/fhd_catalogs/gleam_v2_rlb2019_cut.sav` catalog in this repo.
  - **Shapes**: *198 sources*
- `gleam_v2_rlb2019_cut_cal_src_dft_cut.sav`: A portion of the output of `source_dft`
called with the sources in `gleam_v2_rlb2019_cut_cal_src_list.sav` and info from
the obs structure.
  - **Shapes**: *1024x64 uv pixels*
- `gleam_v2_rlb2019_cut_model_vis`: Degridded visibilities from sources in
`gleam_v2_rlb2019_cut_cal_src_list.sav` and using `cut_down_obs.sav` and
`cut_down_params.sav` with 2 frequencies ([1.6512e08, 1.8048e08] Hz to match the
frequencies in the pyfhd test beams).
  - **Shapes**: *128 tiles, 2 times, 2 frequencies, 2 polarizations,
  8128 baselines, 16256 baseline-times.*
- `ones_cut_model_vis`: Degridded visibilities from a uv plane that is all ones
(i.e. from a 1 Jy point source at image center) and using `cut_down_obs.sav` and
`cut_down_params.sav` with 2 frequencies ([1.6512e08, 1.8048e08] Hz to match the
frequencies in the pyfhd test beams).
  - **Shapes**: *128 tiles, 2 times, 2 frequencies, 2 polarizations,
  8128 baselines, 16256 baseline-times.*
- `cut_down_filtered_vis_model.sav`: Output of `vis_delay_filter` called with
the cut down obs and params and `cut_down_vis_model.sav`.
  - **Shapes**: *2 polarizations, 192 frequencies, 1 time, 75 baselines, 75 
  baseline-times.*

## std_1088285600

This is a 2014 zenith pointed obsid. There are various calibration options on a
subset of data with full frequency bandwidth. Full extraction script in 
`extraction.pro`.

### Inputs

- `1088285600_cut_obs.sav`: The edited obs structure file. 
  - **Shapes**: *5 tiles, 4 times, 384 frequencies, 2 polarizations,
  15 baselines, 60 baseline-times.*
- `1088285600_cut_params.sav`: The edited params structure file.
  - **Shapes**: *5 tiles, 4 times, 15 baselines, 60 baseline-times.*
- `1088285600_cut_vis_ptr_uncal.sav`: Both polarisations of the uncalibrated 
visibilities.
  - **Shapes**: *2 polarisations, 384 frequencies, 60 baseline-times*
- `1088285600_cut_vis_model_ptr.sav`: Both polarisations of the model 
visibilities made with WODEN.
  - **Shapes**: *2 polarisations, 384 frequencies, 60 baseline-times*
- `1088285600_cut_vis_weights.sav`: Visibility weights, all 1's except the autos.
  - **Shapes**: *2 polarisations, 384 frequencies, 60 baseline-times*

### Outputs

- `1088285600_cal_200iter.sav`: The calibration structure for 200 iterations
on a standard run, initialisations at 1.
  - **Shapes**: *2 polarizations, 384 frequencies, 128 tiles with 123 flagged.*
- `1088285600_cal_200iter_adaptive.sav`: The calibration structure for 200 iterations
using adaptive gains, initialisations at 1.
  - **Shapes**: *2 polarizations, 384 frequencies, 128 tiles with 123 flagged.*
- `1088285600_cal_5iter_ave.sav`: The calibration structure for 5 iterations
using time averaging, initialisations at 1.
  - **Shapes**: *2 polarizations, 384 frequencies, 128 tiles with 123 flagged.*
- `1088285600_cal_5iter_calweights.sav`: The calibration structure for 5 iterations
using calibration weights, initialisations at 1.
  - **Shapes**: *2 polarizations, 384 frequencies, 128 tiles with 123 flagged.*
- `1088285600_cal_5iter_ave_calweights.sav`: The calibration structure for 5 
iterations using calibration weights and time averaging, initialisations at 1.
  - **Shapes**: *2 polarizations, 384 frequencies, 128 tiles with 123 flagged.*
