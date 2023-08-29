# With conda

## Create the conda environment

    conda create -n plp numpy scipy astropy matplotlib pandas jinja2 ipython jupyter simplejson

## Activate the conda environment

    conda activate plp

## Install pip packages

    pip install stsci.image

### error: Microsoft Visual C++ 14.0 or greater is required

If you get the Microsoft Visual C++ 14.0 error, install the build tools:

1. Download the installer located here: [https://visualstudio.microsoft.com/visual-cpp-build-tools/](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
2. Run the installer and select ".NET desktop build tools"
3. Click the install button in the lower right-hand corner
