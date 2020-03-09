## Why GPU
<img src="https://blogs.nvidia.com/wp-content/uploads/2009/12/6a00d834515fca69e201287663224d970c.jpg" width="400" />

[source](https://blogs.nvidia.com/blog/2009/12/16/whats-the-difference-between-a-cpu-and-a-gpu/)

## Overview
![](https://drive.google.com/uc?id=1kEq_5gtXPSgw8ykdVMszp31MfXbHrLHw)

## [Install GPU drivers - CUDA](https://cloud.google.com/compute/docs/gpus/add-gpus#install-gpu-driver)
* Manually installation
  * [releases of the CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit-archive)

## [Install python 3.6, ubuntu](https://askubuntu.com/questions/865554/how-do-i-install-python-3-6-using-apt-get)
```
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get update
sudo apt-get install python3.6
```

## [Miniconda](https://conda.io/miniconda.html)
* [Download](https://docs.conda.io/en/latest/miniconda.html#linux-installers)
* [Install](https://conda.io/projects/conda/en/latest/user-guide/install/linux.html#)
* [Getting started with conda](https://conda.io/docs/user-guide/getting-started.html#)

### install packages
```
conda install django==1.11.10
conda install -c conda-forge djangorestframework
conda install keras
conda install numpy
conda install opencv
conda install scikit-image
conda install elasticsearch==5.4
conda install elasticsearch-dsl==5.3
```

## [Install keras-gpu](https://anaconda.org/anaconda/keras-gpu)
* able to run keras on GPU
```
conda install keras-gpu
```
* verify
```
import keras
keras.backend.tensorflow_backend._get_available_gpus()
```

## [Jupyter notebook](http://jupyter-notebook.readthedocs.io/en/stable/notebook.html)
### [Host jupyter notebook on public IP](http://jupyter-notebook.readthedocs.io/en/stable/public_server.html#running-a-public-notebook-server)
* create a config file for the notebook
```
$ jupyter notebook --generate-config
```

* Add the following commands in `.jupyter/jupyter_notebook_config.py`
```
c.NotebookApp.ip = '*'
c.NotebookApp.open_browser = False
```

### start notebook  
  `jupyter notebook`

## Reference
* [GCP - Installing GPU drivers](https://cloud.google.com/compute/docs/gpus/add-gpus#install-gpu-driver)
* [Conda general commands](https://conda.io/docs/commands.html#conda-general-commands)
* [Python Numpy Tutorial](http://cs231n.github.io/python-numpy-tutorial/)
