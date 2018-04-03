## Overview
![](https://drive.google.com/uc?id=1kEq_5gtXPSgw8ykdVMszp31MfXbHrLHw)

## Install [Miniconda](https://conda.io/miniconda.html)

## Jupyter notebook
### Host [jupyter notebook](https://jupyter-notebook.readthedocs.io/en/stable/notebook.html) on public IP
Add the following commands in `.jupyter/jupyter_notebook_config.py`
```
c.NotebookApp.ip = '*'
c.NotebookApp.open_browser = False
```

### start notebook  
  `jupyter notebook`

## [Install GPU drivers - CUDA](https://cloud.google.com/compute/docs/gpus/add-gpus#install-gpu-driver)

## Reference
* [Conda general commands](https://conda.io/docs/commands.html#conda-general-commands)
* [Python Numpy Tutorial](http://cs231n.github.io/python-numpy-tutorial/)