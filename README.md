# Repository Name
<!-- A brief introduction of the repository and what its purpose is. -->
This is a repo that contains the Borescope ADR labeled LM2500 data and tools for evaulating the model.

### Prerequisites
<!-- Operating system, Services, Packages, Other environement details -->
- JupyterLab
- Python 3

## Architecture
<!-- Inform any new users to this project of the critical components of the program. Include a high overview of how it works or how the components relate. -->
This template includes:
- **dataset_5/** - directory containing the images and annotations associated with the LM2500 model in the 3.51 MViQ OS release (turbine_adr 0.2).
- **models/** - directory containing models for evaulation.
- **automl_object_detection.ipynb** - Notebook used to create GCP AutoML Object Detection models.
- **borescope-adr-vgg-settings.json** - Basic settings file for VGG data labeling tool.
- **data_labeling_tools.ipynb** - Notebook used to manage annotations from VGG.
- **model_prediction_visualization_and_metrics.ipynb** - Notebook used to evaulate models and visualize predictions.
- **README.md** - Sections generally recommended to included to provide sufficient converage for understanding the scope, intentions, and procedures of a project.
- **.gitignore** - Prevent unwanted files entering the repository. Covers: Windows, MacOS, Microsoft Office, Visual Studio IDE, and Visual Studio Code.

## Developmental Notes
<!-- Inform any new developers what they would need to know to get this program running on their machine, so they can keep developing it. Stuff like package requirements, recommended IDE, known bugs, etc. -->
To ensure diff'ing is manageable on Git, please clear all cell outputs from all Jupyter Notebooks prior to commits. This can be done be selecting Cell -> All Output -> Clear in the Jupyter Notebook.

## Licenses
<!-- Inform of any legal usage limitations, such as open-source packages that may limit distribution. -->
There are no license associated with the content of this repository.