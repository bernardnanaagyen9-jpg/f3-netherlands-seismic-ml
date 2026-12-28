# F3 Netherlands: seismic interpretation to machine learning

Interpretation of the F3 Demo survey in OpendTect, exported to Python, with a baseline machine learning classifier.

## Data
- Source: F3 Demo survey distributed with OpendTect (public F3 block data, North Sea, Netherlands)
- Exported cube: 226 inlines (200-650), 251 crosslines (700-1200), 176 time samples (400-1100 ms, 4 ms)
- Bin size 25 m, CRS EPSG:23031 (ED50 / UTM zone 31N)
- Seismic exported as SEG-Y (51 MB, not included in this repository); demo horizons 1-Top and 2-Base exported as ASCII
- Note: the survey was re-created in OpendTect, so the survey box lists crosslines 702-1200, while the exported cube starts at crossline 700

## Workflow
1. Survey QC and slice display in OpendTect (inline, crossline, Z-slice); checked that reflectors match where slices intersect
2. Similarity attribute at 700 and 900 ms. The white streaks at 700 ms are mostly consistent with dipping layers rather than faults
3. Candidate fault picked from the similarity slice between inline/crossline 318/910 and 294/978, about 1.8 km long. On crossline 944 the same reflector is offset by about 35 ms (roughly 35 m, assuming 2000 m/s). Fault sticks (F3_sticks_1) and fault (F3_fault_1) are saved in the survey; the fault surface is not complete and the feature is treated as a candidate
4. Export of the seismic volume (SEG-Y) and horizons (ASCII) from OpendTect
5. Read in Python with segyio; the horizons were gridded to the cube (56,726 nodes each, matching 226 x 251) and checked against OpendTect (top 479-637 ms, base 684-1035 ms)
6. Random forest baseline to classify each sample as above the top horizon, between the horizons, or below the base horizon

## Machine learning baseline
- Task: from a window of 41 amplitude samples (every second sample plus standard deviation and mean absolute amplitude), predict the zone
- Training: 100,000 samples from inlines 200-398. Testing: 30,000 samples from inlines 460-650 (a gap of 60 inlines between them)
- Labels come from the 2012 demo horizons

## Results
- Accuracy 0.697, against a majority-class baseline of 0.629
- Confusion matrix (rows = true zone, columns = predicted zone):

| True zone | Predicted above top | Predicted between | Predicted below base |
|---|---|---|---|
| Above top | 2103 | 3638 | 35 |
| Between | 227 | 18464 | 193 |
| Below base | 77 | 4924 | 339 |

- The model finds the middle zone well (recall 98%) but rarely the top zone (36%) or the base zone (6%). Zones that are largely depth bands are hard to separate using only a short window of amplitudes without depth information
- This baseline verifies the pipeline from OpendTect interpretation to a Python model. It does not show that the model learns geology

## Limitations
- Labels are the demo horizons, so the zones are close to depth bands
- The model sees no depth or position information
- The fault is a candidate and was measured on one crossline
- The survey was re-created, so the crossline numbering differs slightly from the original demo
- Baseline only; the accuracy is only about 7 points above always guessing the middle zone

## Next steps
- Fault detection with a similarity or dip-steered attribute as an input feature
- The public F3 facies classification benchmark
- Add the F3 wells and time-depth conversion

## Tools
OpendTect 7.0, Python (segyio, scikit-learn, pandas, NumPy, Matplotlib), Jupyter in VS Code

## Reproduce
1. Install the packages listed above
2. Export the seismic volume from OpendTect as data/f3_seismic.sgy and the horizons as data/horizon_top.txt and data/horizon_base.txt
3. Run notebook/02_f3_ml.ipynb from the top