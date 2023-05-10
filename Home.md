## Access foraging dataset

There are multiple ways of accessing our existing foraging dataset hosted in this DataJoint pipeline. Note that during this transitional period, new data is still being added to the DataJoint database. Rest assured that all methods outlined below remain consistently updated, reflecting the most recent data as shown in https://foraging-behavior-browser.streamlit.app/.

### From nwb files in CodeOcean
All 3500+ foraging sessions have been exported to nwb files on an AWS bucket (see [this issue](https://github.com/AllenNeuralDynamics/map-ephys/issues/9)), which could be accessed from this CodeOcean data asset `datajoint_export_all_nwb`.

<img width="769" alt="image" src="https://github.com/AllenNeuralDynamics/map-ephys/assets/24734299/ed48aa39-4daa-4ece-83d5-77825bb3e33a">


Here is a demo capsule `Han_datajoint_export` showing how to retrieve data from nwb files and do simple visualization.


<img width="1397" alt="image" src="https://github.com/AllenNeuralDynamics/map-ephys/assets/24734299/935aedd6-b18c-49c5-917d-4e16c9f70349">
<img width="1216" alt="image" src="https://github.com/AllenNeuralDynamics/map-ephys/assets/24734299/96a58480-c247-428a-8aa3-c5049f16e636">
<img width="1203" alt="image" src="https://github.com/AllenNeuralDynamics/map-ephys/assets/24734299/1ab4214e-430d-46d8-bc33-c5cf269a4ee0">


### From nwb files outside CodeOcean
If you'd like to access the data outside CodeOcean, you could directly access the nwb files from this AWS bucket `s3://aind-behavior-data/Han/ephys/report/all_sessions/export_all_nwb/` . Please ask David Feng for credentials if needed.

### From DataJoint in CodeOcean
If you'd like to have the full access of the data in DataJoint, check out this demo capsule.
