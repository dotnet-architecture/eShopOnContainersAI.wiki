## Azure Machine Learning Workbench
Deep Learning for Search similarity uses Azure Machine Learning account. It's a free service (limited to two seats), which provides experiment tracking and deployment. You also need to install AML Workbench, an application for Windows and macOS, which can hosts Azure Machine Learning experiments.

Detailed instructions for creating the account and installing AML Workbench can be found at [Installation Quickstart for Azure Machine Learning services](https://docs.microsoft.com/en-us/azure/machine-learning/preview/quickstart-installation).

## Visual Studio Code

Optionally, you can also install Visual Studio Code as a side editor with AML Workbench. Visual Studio Code is a cross-platform (Windows/macOS/Linux) IDE, open source, built-in support for JavaScript, TypeScript and Node.js, and a large ecosystem of extensions for other languages (such as C#, Python, Go). 

Detailed instructions for installing Visual Studio Code can be found at [Documentation for Visual Studio Code](https://code.visualstudio.com/docs).

## NVidia GPU support for Tensorflow

Deep Learning for Search similarity uses Tensorflow as backend deep learning framework. Tensorflow might run on CPU, but you can dramatically reduce computation time if your system provides NVidia GPU (support for other graphic cards may vary). Most recent nVidia GPU's are supported by CUDA and cuDNN, but you should check the [CUDA - GPU's list](https://developer.nvidia.com/cuda-gpus)

Tensorflow with GPU support needs the CUDA Toolkit, but be aware Tensorflow v.1.4 only supports up to version 8.0. Then, you need to get to [CUDA Toolkit Archive | NVIDIA Developer](https://developer.nvidia.com/cuda-toolkit-archive), and install version 8 (first install GA1 package, and then GA2)

![CUDA Toolkit Archive](https://user-images.githubusercontent.com/1222398/33475733-c4f3e13a-d67f-11e7-8344-2c8e4f544482.png)

After installing CUDA Toolkit, you need also to install cuDNN drivers, which is available at [cuDNN Archive | NVIDIA Developer](https://developer.nvidia.com/rdp/cudnn-archive). The package version that goes along the CUDA Toolkit is the cuDNN v.5, and for downloading the package you will need to register in the developer forum.

![cuDNN](https://user-images.githubusercontent.com/1222398/33475902-4be89cf8-d680-11e7-8d95-02422663c858.png)

## Workbench

First, you need to open the project as a workbench experiment. Experiments need a folder with no previous git source management. So we will copy last version of the project into a separate folder.

After creating the project, you need to install needed packages. If this is your first time in Workbench, chances are your conda environment has not been initialised with needed packages. In order to install packages, we need to open the Powershell console, which will give us access to the conda management tool. Open the powershell terminal via Workbench menu File -> Open PowerShell.

In the console, just check conda environment you're using:
```powershell
conda info --envs
```
You should have at least one environment, named root, and it should be the one active (there is a * next to the path)

If you will use only CPU-bound tensorflow graphs, you should install these `conda_dependencies.yml` packages using following command:

```powershell
conda env update -f .\aml_config\conda_dependencies.yml
```

In the other case, if you installed CUDA and cuDNN, and pretend to use GPU-bound tensorflow graphs, you should install `conda_dependencies_gpu.yml` using following command:

```powershell
conda env update -f .\aml_config\conda_dependencies_gpu.yml
```

It's important this distinction, as both tensorflow (for CPU and GPU) can't be installed at the same time. If both of them are installed, instantiation of GPU works is uncertain.


## Tensorflow on Windows with GPU support