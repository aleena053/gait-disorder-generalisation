# Gait Disorder Classification from Video: Generalisation

Final year project, School of Computing, University of Leeds.

This project evaluates how accurately machine learning models can classify
gait disorders from video-derived skeletal data, and whether performance holds
on unseen patients, different video capture conditions and different data
sources. Joint keypoints are extracted from video using pose estimation, and
joint angles and gait features are computed and used to train and compare
classifiers.

## Datasets
- **GAVD**: labelled clinical gait videos (main training and testing data)
- **GaitRec-VR**: motion capture data (used to validate joint angle extraction)
- **Own recordings**: healthy volunteers walking normally and with simulated
  limps (used to test robustness to new capture conditions)

Raw datasets and videos are not included in this repository.

## Structure
- `data/`: dataset instructions (no raw data committed)
- `src/`: feature extraction, training and evaluation code
- `notebooks/`: exploration and analysis
- `results/`: tables, plots and metrics
- `logbook/`: weekly progress notes
- `docs/`: scoping document and formative assessments
