# Set up the conda environment

## Create the conda environment

    conda create -n plp numpy scipy astropy matplotlib pandas jinja2 ipython jupyter simplejson pypeit

## Activate the conda environment

    conda activate plp

## Install pip packages

    pip install stsci.image

### error: Microsoft Visual C++ 14.0 or greater is required

If you get the Microsoft Visual C++ 14.0 error, install the build tools:

1. Follow the steps to install build tools in this [stackoverflow post](https://stackoverflow.com/questions/64261546/how-to-solve-error-microsoft-visual-c-14-0-or-greater-is-required-when-inst)
2. Retry the pip command

# Clone the repository

    git clone git@github.com:astroumd/plp.git

