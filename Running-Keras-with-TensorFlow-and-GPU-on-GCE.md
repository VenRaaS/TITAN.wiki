## Running Keras with TensorFlow and GPU on GCE
### Install [Miniconda](https://conda.io/miniconda.html)

### Host on public IP
Add the following commands in `.jupyter/jupyter_notebook_config.py`
```
c.NotebookApp.ip = '*'                                                                                             
c.NotebookApp.open_browser = False
```

## Reference
* [Installing GPU drivers](https://cloud.google.com/compute/docs/gpus/add-gpus#install-gpu-driver)
* [Miniconda](https://conda.io/miniconda.html)