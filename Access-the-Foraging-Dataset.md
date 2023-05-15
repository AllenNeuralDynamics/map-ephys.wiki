There are multiple ways of accessing our existing foraging dataset hosted in this DataJoint pipeline. Note that new data are still being ingested daily during this transitional period, and all methods below remain consistently updated to the most recent data (essentially all data you see here https://foraging-behavior-browser.streamlit.app/).

### From nwb files in Code Ocean
All 3500+ foraging sessions have been exported to nwb files on an AWS bucket (see [this issue](https://github.com/AllenNeuralDynamics/map-ephys/issues/9)), which could be accessed from this Code Ocean data asset `datajoint_export_all_nwb`.

<img width="769" alt="image" src="https://github.com/AllenNeuralDynamics/map-ephys/assets/24734299/ed48aa39-4daa-4ece-83d5-77825bb3e33a">

Here is a demo capsule `Han_datajoint_export` showing how to retrieve data from nwb files and do simple visualization.

<img width="1397" alt="image" src="https://github.com/AllenNeuralDynamics/map-ephys/assets/24734299/935aedd6-b18c-49c5-917d-4e16c9f70349">
An example behavior only session (with photostimulation)
<img width="1216" alt="image" src="https://github.com/AllenNeuralDynamics/map-ephys/assets/24734299/96a58480-c247-428a-8aa3-c5049f16e636">
An example session with ephys
<img width="1203" alt="image" src="https://github.com/AllenNeuralDynamics/map-ephys/assets/24734299/1ab4214e-430d-46d8-bc33-c5cf269a4ee0">


### From nwb files outside Code Ocean
If you'd like to access the data outside Code Ocean, you could directly access the nwb files from this AWS bucket `s3://aind-behavior-data/Han/ephys/report/all_sessions/export_all_nwb/` . Please ask David Feng for credentials if needed.

### From DataJoint in Code Ocean
If you'd like to have the full access to the DataJoint database, check out this demo capsule `Datajoint_share`.

<img width="1041" alt="image" src="https://github.com/AllenNeuralDynamics/map-ephys/assets/24734299/ad38f7e8-96e8-4fd4-9e45-fcd42e9077fd">

### What's next
We just start to working on packaging the .nwb files and corresponding meta data into individual Code Ocean data assets per AIND data convention, so that all data in DataJoint will share the same downstream analyses as the new data coming in soon on AIND rigs.

(the code that generates those .nwb files are [here](https://github.com/AllenNeuralDynamics/map-ephys/blob/7a06a5178cc621638d849457abb003151f7234ea/pipeline/export/nwb_foraging.py#L70))
