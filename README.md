> [!WARNING]
> **This project is archived and no longer maintained.** It is kept for reference only.
>
> The app still ran when last checked in December 2026, but some of what it shows is misleading. Do not use it for investment decisions.
>
> - If a ticker fails to load, the previous asset's chart stays on screen.
> - "ATH" is the highest adjusted close since the start date you pick, not the true all-time high.
> - Prices are always labelled "$", even for assets priced in other currencies.
> - Reused tickers show the current owner's prices. For example, FB is now an unrelated fund, not Facebook.
> - The `explore.ipynb` notebook does not run with current versions of its packages.
>
> Thank you to everyone who starred, forked, and contributed. The MIT license still applies, so you are welcome to fork it.

# Asset Time Machine App

## Overview

*All views expressed on this site are my own and do not represent the opinions of any entity with which I have been, am now, or will be affiliated.*

Here is a teaser of the kinds of charts the app allows you to explore:
![Basic Asset Viz.](https://raw.githubusercontent.com/pmaji/asset-time-machine-app/master/media/test_vti_chart_screenshot_july62019.jpg)

## Setup

All environment management for this project is accomplished via [Anaconda](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html). Once you have cloned the repository locally, there are a few simple steps to get up and running; just run the code snippets below in terminal.

- environment setup:
    - `conda env create -f environment.yml`
        - this code builds the conda virtual environment (named "atm_env") with all necessary dependencies 
    - `conda activate atm_env`
        - this code activates the environment so that you can start running code or the app itself
- running the code & app:
    - `jupyter lab`
        - this code will spin up a [Jupyter Lab](https://jupyterlab.readthedocs.io/en/stable/) instance for interactive editing, with all settings and packages loaded
    - `python app.py`
        - this code will launch the app locally
