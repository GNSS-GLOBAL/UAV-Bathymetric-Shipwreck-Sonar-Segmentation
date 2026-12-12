# UAV Bathymetric Shipwreck Sonar Segmentation

A geospatial QA and machine learning case study using multibeam sonar collected by an autonomous underwater vehicle (AUV) off Santo Stefano al Mare, Italy. The workflow combines manual annotation in CloudCompare with PointNet-style models in Python and Keras.

![Point-centered model errors on the eastern development block](figures/knn-errors.png)

## Data and workflow

1. Imported 128,154 XYZ soundings in CloudCompare. Verified WGS 84 / UTM zone 32N (EPSG:32632) for XY and preserved the source's negative underwater Z values in meters.
2. Exported 3,753 hand-labeled main-wreck points and 18,923 candidate seabed points from the site crop. Kept the 126-point candidate fragment separate.
3. Held out an eastern spatial block with 2,610 soundings and used a 1 m buffer between training and evaluation. Trained a fixed-grid baseline with 4 m tiles, 256-point chunks and a padding mask. Added class weights after the first run predicted seabed everywhere.
4. Mapped the errors and repeated inference across four grid placements. A 2 m north shift caused 849 predictions to flip from wreck to seabed. Across all four placements, 966 of 2,610 soundings (37.0%) received conflicting votes.
5. Replaced grid chunks with point-centered k-nearest-neighbor neighborhoods built separately for each split. The model classifies the query point using centered XYZ and height above the lowest local sounding.

## Results

| Model | Wreck precision | Wreck recall | Candidate fragment flagged |
| --- | ---: | ---: | ---: |
| Weighted fixed grid, original placement | 78.2% | 70.0% | — |
| Point-centered kNN, k=256 | 86.8% | 82.6% | 56/126 |
| Point-centered kNN, k=128 | 86.5% | 82.3% | 95/126 |
| Point-centered kNN, k=64 | 69.6% | 95.3% | 78/126 |

Scores compare predictions with manual labels on the same eastern block. That block was reused during model development and neighborhood selection. The candidate-fragment predictions are exploratory. At k=128 the model flagged 24 of 4,961 nearby hand-labeled seabed points, some of which were in the training area. Grid-free neighborhoods remove the tiling parameter, and the experiments did not measure translation invariance or performance at a second site.

- [Fixed-grid error map](figures/fixed-grid-errors.png)
- [Candidate-fragment review](figures/candidate-fragment.png)

## Run the notebook

Use an environment with Python, JupyterLab, NumPy, SciPy, Matplotlib, and TensorFlow. The recorded run used TensorFlow 2.22.0. Install dependencies with `python -m pip install -r requirements.txt`, then launch `jupyter lab` from this folder.

Place these three comma-delimited CloudCompare exports beside the notebook. Use no header, with X, Y, and Z as the first three columns. Additional RGB columns are fine.

| File | Role |
| --- | --- |
| `wreck_v2.txt` | Main wreck annotations, class 1 |
| `seabed_candidate_v2.txt` | Surrounding seabed annotations, class 0 |
| `wreck_fragment_v2.txt` | Separate candidate fragment for exploratory inference |

Open [auv_shipwreck_pointnet.ipynb](auv_shipwreck_pointnet.ipynb) and run the cells in order. Saved outputs show the recorded experiment. The three manual annotation exports are needed to reproduce the exact results and must be added separately.

## Source

Graal Tech, *Dataset of AUV measurement campaign*, Zenodo, 2025. The source data is published under CC BY 4.0. [Dataset and associated study](https://doi.org/10.5281/zenodo.17281322)
