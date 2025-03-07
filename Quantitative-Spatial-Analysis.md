A powerful approach for biomedical research is **spatial analysis**, where gene and/or
protein expression can be measured for a large number of cells while capturing their
physical coordinates in space.

This free and open source software package provides an interactive interface for performing
quantitative analysis of spatial datasets.

### Key Elements

- Interactive selection of physical regions of interest
- Unsupervised clustering to identify cell types shared across regions
- Neighborhood analysis to identify contiguous groupings of similar mixtures of cell types
- Interactive annotation of cell types and neighborhoods
- Visualization of spatial patterns across regions
- Quantitative comparison of cell distributions across neighborhoods, clusters, and regions

### Input Data

Spatial datasets currently supported:

- Spatial Proteomics:
  - Phenocycler / Lunaphore - Segmented with StarDist ([nf-segment-stardist](https://github.com/CirroBio/nf-segment-stardist))
- Spatial Transcriptomics:
  - 10X Xenium

The backend used for data storage and analysis is [Cirro](https://cirro.bio).
Upload datasets to your Cirro account to analyze them with this toolkit.

### Run Comparative Analysis

#### 1. Log In

Open the app at [https://spatialanalysis.streamlit.app/](https://spatialanalysis.streamlit.app/)
and select the appropriate organization for logging into Cirro.

<img width="50%" alt="Screenshot 2025-03-06 at 10 12 25 PM" src="https://github.com/user-attachments/assets/7a0bf850-aee9-4bf3-9ccf-5dff6f48f765" />

A link will then be provided which will authenticate the session -- closing or refreshing the page will end the session.

#### 2. Annotate Regions

First select the Cirro Project containing the data of interest and then select the specific dataset
(e.g. "Xeniumranger V1 hSkin Melanoma Add on FFPE") by clicking on the checkbox to the left of the
dataset name.

<img width="50%" alt="Screenshot 2025-03-06 at 10 18 34 PM" src="https://github.com/user-attachments/assets/bbdda161-1570-43ca-843c-db2b492c463d" />

Note that analysis outputs from a particular dataset (e.g. StarDist or Proseq segmentation) will be grouped
in this list along with their primary source data.

Once the dataset is selected, details of that dataset will be presented along with links to view
the dataset in Cirro and the "Pick Region" button.

Use the lasso tool to outline the region of interest, provide a name, and click "Save Region".

![Screen Recording 2025-03-06 at 10 24 19 PM](https://github.com/user-attachments/assets/e63e3643-7af9-45d1-9787-da3568d67640)

Region annotations are saved in the Cirro Project alongside the source dataset.
Use the Cirro interface directly to rename or delete regions, or share them with collaborators.

#### 3. Analyze Regions

Use the "Dataset Type" dropdown to view the "Combined Analysis" display.

<img width="50%" alt="Screenshot 2025-03-06 at 10 31 50 PM" src="https://github.com/user-attachments/assets/9260b96d-bdd0-44df-a986-7a154f341dec" />

Quantitative analysis of spatial data may be performed on multiple regions
from one or more source datasets.
However, only a single measurement modality - Xenium or PhenoCycler may be analyzed independently,
but not in combination.

<img width="188" alt="Screenshot 2025-03-06 at 10 37 36 PM" src="https://github.com/user-attachments/assets/ed7df7b8-9d75-4101-a706-c6a9e0bdc12c" />

<br>

<img width="50%" alt="Screenshot 2025-03-06 at 10 38 38 PM" src="https://github.com/user-attachments/assets/738d76ee-f684-4b43-819b-c6b0c6b80357" />

- Select the regions of interest using the dropdown menu at the top of the page
- Provide a descriptive name of the analysis
- Modify any of the analysis parameters as needed
- Click "Run" to launch the analysis

### Explore Analysis Results

Select a completed analysis using the checkbox to the left of its name.

<img width="50%" alt="Screenshot 2025-03-06 at 10 40 36 PM" src="https://github.com/user-attachments/assets/36d1189e-72de-4c1d-af0b-27001dbacead" />

