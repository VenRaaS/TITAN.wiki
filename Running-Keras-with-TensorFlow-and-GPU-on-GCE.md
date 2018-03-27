## Install [Miniconda](https://conda.io/miniconda.html)

### Host Jupyter Hotebook on public IP
Add the following commands in `.jupyter/jupyter_notebook_config.py`
```
c.NotebookApp.ip = '*'
c.NotebookApp.open_browser = False
```

### Jupyter notebook
* start notebook  
  `jupyter notebook`

### [Install GPU drivers](https://cloud.google.com/compute/docs/gpus/add-gpus#install-gpu-driver)

## Reference
* [Conda general commands](https://conda.io/docs/commands.html#conda-general-commands)