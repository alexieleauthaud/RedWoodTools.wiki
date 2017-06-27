# Getting Started with Jypter Notebooks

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