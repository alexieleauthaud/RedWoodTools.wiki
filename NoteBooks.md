# Getting Started with Jupyter Notebooks

These days, you are likely to do most of your coding in Jupyter notebooks. The Jupyter app should already come installed with Anaconda.

To open a notebook, simply type _jupyter notebook_ at the command line. Then to open a new notebook, find _new_ and open _Python 3_.


## Motivation and Workflow

You can find a justification on why notebooks are useful and how to organize your workflow here:
[motivation and workflow](http://pgbovine.net/ipython-notebook-first-impressions.htm)

## Issue with Sierra

There is an issue with Sierra in which you can't open a notebook from the command line.  Please follow these steps to fix it:
1. Generate a jupyter config if you don't have it:
jupyter notebook --generate-config 
2. add this
c.NotebookApp.browser = ‘Safari’

## Configuration file

You can make a default ipython configuration file.

Put it here
/Users/name/.ipython/profile_default/startup/startup_file.ipy 
For example, to make better plots, you can add to this file:

    %matplotlib inline

    from IPython.display import display

    import numpy as np
    import matplotlib.pyplot as plt

    %config InlineBackend.figure_format='retina'
    plt.rcParams['figure.dpi'] = 100.0
    plt.rcParams['figure.facecolor'] = 'w'
    plt.rcParams['font.family'] = 'serif'
    plt.rcParams['font.size'] = 12.0

# Learn the Basics

Learn the [basics](http://nbviewer.jupyter.org/github/jupyter/notebook/blob/master/docs/source/examples/Notebook/Notebook%20Basics.ipynb).