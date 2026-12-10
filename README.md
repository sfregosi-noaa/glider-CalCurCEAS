# glider-CalCurCEAS

Repository for the passive acoustic glider survey that overlapped with the 2024 
CalCurCEAS (California Current Cetacean and Ecosystem Assessment Survey). This 
project is part of NOAA's
[PAM Strategic Initiative](https://nmfs-ost.github.io/PAM_National_NMFS_Network/content/SI_Coordination.html) 
and UxS Strategic Initiative. 

This repository contains documentation and code for survey planning, survey 
execution, post-mission processing, and analysis of glider operations and 
initial basic cetacean analysis. 

Glider piloting files, raw acoustic files, and large analysis outputs 
*are not* stored here. Temporarily, glider piloting files and processed outputs 
are in the PAM-SI Google Cloud Platform (GCP) [pifsc-1 bucket](). Long-term, 
those files will be moved to the PIFSC Uncrewed Marine Systems Program GCP 
bucket ([nmfs-pifsc-ums](https://console.cloud.google.com/storage/browser/nmfs-pifsc-ums;tab=objects?forceOnObjectsSortingFiltering=false&forceOnBucketsSortingFiltering=true&project=ggn-nmfs-pi-infra-1))


#### Working with this repository

To avoid upstream/downstream conflicts, please **fork** this repository to your 
GitHub account. Then, make any changes directly in your fork of the repository. 
If you have made changes that should be incorporated into the main repository, 
then create a **pull request** to pull your changes to the primary repository. 

If you have questions, suggestions, or problems, please open an 
[ISSUE](https://github.com/sfregosi-noaa/glider-CalCurCEAS/issues)



#### Related repositories

Downstream analyses for a particular species or research question are housed in 
other repositories which will be linked here:

- [SPACIOUS-Glider-PAM-Sperm-Whale](https://github.com/PIFSC-Protected-Species-Division/SPACIOUS-Glider-PAM-Sperm-Whale)
Encounter and click-level sperm whale analysis for the [SPACIOUS project](https://nmfs-ost.github.io/PAM-Stocks/content/gliderStocks.html).

#### Google Drive Links
[CalCurCEAS Glider 2024 folder](https://drive.google.com/drive/u/0/folders/1h6PC8eH8BzDcbnq1kNLVLJI7YYhtB4r8):
This is primarily for survey planning and execution (piloting) so should not be 
used for analysis unless a file requires collaborative writing. It also holds 
data files that cannot be pushed to this repo (secret folder). 

[Glider Summit folder](https://drive.google.com/drive/u/0/folders/1_1w17zMtWYugvaZtuxSfmWLgKcBNYzDD)

[PAM-UxS-SIs recurring meeting notes](https://docs.google.com/document/d/1nYkHaxqJKG1i3mgdO6H7gXtYwynZ-1RUO_NX5IPk3mE/edit#heading=h.398ih9qo4jqm)


## Data and analysis file structure


### Processed acoustic data

GCP `swfsc-1` bucket

The folder structure is as as follows:

```
gs://swfsc-1/2024_CalCurCEAS/glider/audio_flac
├───sg639_CalCurCEAS_Sep2024
├───sg679_CalCurCEAS_Aug2024
└───sg680_CalCurCEAS_Sep2024

```


### Active analysis 

Analysis products and intermediate files are either here in this repo (scripts 
and functions, files that need to be under version control) or on the GCP in the
`pifsc-1-working` bucket. 

This repo:

```
├───DASBRs
├───MATLAB -> planning, piloting, processing, and analysis scripts
├───R -> acoustic studies and event reports
├───cetaceans -> cetacean-related analysis
├───hefring_sample_data -> example files for testing noise analysis
├───maps -> output maps of survey tracks
├───mission_planning -> kmls, targets files to plan survey tracklines
├───noise -> intitial calibration work, got moved to glider-lab
├───outputs -> outputs of scripts (summary tables, event reports)
└───slocum_sample_data -> wispr configuration examples

```

General Glider CalCurCEAS Cetacean analysis:

```
gs://pifsc-1-working/glider/CalCurCEAS_fall_2024/analysis

├───GPS data
├───PAMverse_test
├───data for ERMA -> subsample test dataset
├───event_reports -> outputs of event summary report process
├───pamguard -> working pamguard databases and binaries
├───pamguard_originals -> original PG runs. DO NOT MODIFY!
├───sf_screenshots -> random screenshots SF has made
└───triton_logs -> this should be original triton logs + exported images. Derived/modified logs should be tracked in this repo

```

SPACIOUS project-specific sperm whale analysis

```
gs://pifsc-1-working/glider/SPACIOUS_SpermWhales

```
See [SPACIOUS-Glider-PAM-Sperm-Whale](https://github.com/PIFSC-Protected-Species-Division/SPACIOUS-Glider-PAM-Sperm-Whale)
README for info about this folder's contents. 


### Glider piloting/environmental data and raw acoustic data

GCP `pifsc-1` bucket

The folder structure is as as follows:

```
gs://pifsc-1/glider

├───sg639_CalCurCEAS_Sep2024
│   ├───piloting
│   │   ├───basestationFiles
│   │   ├───flightStatus
│   │   └───profiles
│   └───recordings
│       └───raw_acoustic_data
├───sg679_CalCurCEAS_Aug2024
│   ├───piloting
│   │   ├───basestationFiles
│   │   ├───flightStatus
│   │   └───profiles
│   └───recordings
│       └───raw
└───sg680_CalCurCEAS_Sep2024
    ├───piloting
    │   ├───basestationFiles
    │   ├───flightStatus
    │   └───profiles
    └───recordings
        └───raw

```

*Note: the piloting folder will eventually be moved to the PIFSC Uncrewed Marine
Systems Program bucket (`gs://nmfs-pic-ums`) once the final folder structure of
that bucket is established.*


### Public data archive

Recordings will be archived long term at NCEI (in process). The link will be 
provided here when archiving is complete. 

Recording metadata is available in the NOAA Fisheries Passive Acoustic 
Cetacean Map (PACM):

[PACM Data Viewer](https://passiveacoustics.fisheries.noaa.gov/pacm/#/deployments)

- **Select a Species/Group**: All Deployments
- **Select Platform Type(s)**: Electric Glider
- Advanced > **Select Monitoring Organization**: OSU

Recording metadata is available to NOAA Fisheries passive acoustic staff in the
Makara Passive Acoustics Database (this populates PACM): 

- [OSU_SG639_CALCURCEAS_SEP2024](https://makara-462670382708.us-east4.run.app/data/tables/deployments/3116)
- [OSU_SG679_CALCURCEAS_AUG2024](https://makara-462670382708.us-east4.run.app/data/tables/deployments/3115)
- [OSU_SG680_CALCURCEAS_SEP2024](https://makara-462670382708.us-east4.run.app/data/tables/deployments/3117)


## Disclaimer

<sub>The scientific results and conclusions, as well as any views or opinions 
expressed herein, are those of the author(s) and do not necessarily reflect the 
views of NOAA or the Department of Commerce.</sub>

<sub>This repository is a scientific product and is not official communication 
of the National Oceanic and Atmospheric Administration, or the United States 
Department of Commerce. All NOAA GitHub project code is provided on an 'as is' 
basis and the user assumes responsibility for its use. Any claims against the 
Department of Commerce or Department of Commerce bureaus stemming from the use 
of this GitHub project will be governed by all applicable Federal law. Any 
reference to specific commercial products, processes, or services by service 
mark, trademark, manufacturer, or otherwise, does not constitute or imply their 
endorsement, recommendation or favoring by the Department of Commerce. The 
Department of Commerce seal and logo, or the seal and logo of a DOC bureau, 
shall not be used in any manner to imply endorsement of any commercial product 
or activity by DOC or the United States Government.</sub>

<sub>Software code created by U.S. Government employees is not subject to 
copyright in the United States (17 U.S.C. §105). The United States/Department 
of Commerce reserves all rights to seek and obtain copyright protection in 
countries other than the United States for Software authored in its entirety by 
the Department of Commerce. To this end, the Department of Commerce hereby 
grants to Recipient a royalty-free, nonexclusive license to use, copy, and 
create derivative works of the Software outside of the United States.</sub>
