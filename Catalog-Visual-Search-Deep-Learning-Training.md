
## Pre-requisites
Deep Learning Training for Search Similarity have the following pre-requirements to execute:

* Azure Machine Learning Workbench
* NVIDIA support for deep learning development
* Workbench project
* Experiment Jobs (optional)
* Visual Studio Code (optional)

### Step 1: Installing Azure Machine Learning Workbench
Deep Learning for Search similarity uses Azure Machine Learning Experiment account. It's a free service (limited to two seats), which provides experiment tracking and deployment. You also need to install AML Workbench, an application for Windows and macOS, which can hosts Azure Machine Learning experiments.

Detailed instructions for creating the account and installing AML Workbench can be found at [Installation Quickstart for Azure Machine Learning services](https://docs.microsoft.com/en-us/azure/machine-learning/preview/quickstart-installation). First time you execute the application, you will be requested the Azure Machine Learning Experimentation account, then you will have the opportunity either to create or sign in using an Experimentation account.

### Step 2: Installing NVIDIA support for deep learning development

Deep Learning for Search similarity uses Tensorflow as backend deep learning framework. Tensorflow might run on CPU, but you can dramatically reduce computation time if your system provides NVidia GPU (support for other graphic cards may vary). Most recent nVidia GPU's are supported by CUDA and cuDNN, but you should check the [CUDA - GPU's list](https://developer.nvidia.com/cuda-gpus)

Tensorflow with GPU support needs the CUDA Toolkit, but be aware Tensorflow v.1.4 only supports up to version 8.0. Then, you need to get to [CUDA Toolkit Archive | NVIDIA Developer](https://developer.nvidia.com/cuda-toolkit-archive), and install version 8 (first install GA1 package, and then GA2)

![CUDA Toolkit Archive](https://user-images.githubusercontent.com/1222398/33475733-c4f3e13a-d67f-11e7-8344-2c8e4f544482.png)

After installing CUDA Toolkit, you need also to install cuDNN drivers, which is available at [cuDNN Archive | NVIDIA Developer](https://developer.nvidia.com/rdp/cudnn-archive). The package version that goes along the CUDA Toolkit is the cuDNN v.5, and for downloading the package you will need to register in the developer forum.

![cuDNN](https://user-images.githubusercontent.com/1222398/33475902-4be89cf8-d680-11e7-8d95-02422663c858.png)

### Step 3: Setting up Workbench project

First, you need to open the project as a workbench experiment in Workbench. After installing AML Workbech, log in using your Azure Experiments account, and then, in the main page, click on the `+` button, and then `Add Existing Folder as Project` as shown in the figure below:

![image](https://user-images.githubusercontent.com/1222398/33492086-60be90ce-d6bc-11e7-8e16-1847042660d3.png)

Then, in the right panel, browse to the eShopOnContainersAI local repository, and select the [workbench](https://github.com/dotnet-architecture/eShopOnContainersAI/tree/dev/workbench) folder. You can populate rest of the fields as you please, and finish up the creation form clicking on the `Create` button.

![image](https://user-images.githubusercontent.com/1222398/33492289-e57743c4-d6bc-11e7-969a-8b4e085d5a51.png)

After creating the project, you need to install project packages. If this is your first time in Workbench, chances are your conda environment has not been initialised with needed packages. In order to install packages, we need to open the Powershell console, which will give us access to the conda management tool. Open the Workbench Powershell terminal using the menu `File` -> `Open PowerShell`.

In the console, just check conda environment which is active:
```powershell
conda info --envs
```
You should have at least one environment, named root, and it should be the one active (there is a * next to the path)

![root python environment active](https://user-images.githubusercontent.com/1222398/33549091-aa7ba060-d8e9-11e7-85ac-221fb8d162e1.png)

If you installed CUDA and cuDNN, and pretend to use GPU-bound tensorflow graphs, you should install `requirements.txt` using following command:

```powershell
pip install -r .\requirements.txt
```

Sometimes there are some errors when trying to install those packages; in this case, close AML Workbench, and launch the command again. Other times, you will need to update conda itself, executing the following command:

```powershell
conda update --all
```

Once the packages have been installed/updated, you should close the project in Workbench and open it up again, to make sure python environment has been loaded with recent changes. 

Once loaded, you can open the Jupyter notebook, named visualSearchTraining. You should first, select the notebook from the left ribbon, then double click on the visualSearchTraining notebook, and finally, click on Start Notebook server. 

![Opening Jupyter notebook](https://user-images.githubusercontent.com/1222398/33483390-e867244c-d69d-11e7-8a41-24435aa4ae0c.png)

After starting the notebook server, the jupyter notebook menu will be displayed, and the window mode will change from PREVIEW MODE to EDIT MODE.

![Jupyter Notebook](https://user-images.githubusercontent.com/1222398/33486040-e88cef00-d6a8-11e7-9e7a-a4d38b87e3a3.png)

If you want to run the workbook, you can execute cell by cell (pressing Ctrl + ENTER), or run the whole notebook (using jupyter menu, Cell -> Run All). For more information about running cells, you can check [Running Code — Jupyter Notebook](http://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Running%20Code.html).

Alternativelly, instead of opening the notebook from the Workbench, you can open it up directly in a browser. Jupyter notebook is a python application, which is installed alongside Anaconda, and as such, you can execute it like a regular python application. In the Workbench Powershell, you can execute following command:

```powershell
jupyter notebook
```

For more information about Jupyter Notebooks, please check online documentation at [The Jupyter notebook — Jupyter Notebook](http://jupyter-notebook.readthedocs.io/en/stable/index.html).

### Step 4: Setting up experiment jobs

AML Workbench is able to track different code runs, storing individual data from each execution and displaying information about the model executed. There are two ways to register an experiment job: using the Workbench UI and using AML Workbench Powershell.

#### AML Workbench


#### AML Workbench Powershell

Usually, you want to split the task in two phases: preparing the image, and running the job. 

The experiment job is executed inside a docker container, and as such, first it needs to be built. Open the Workbench Powershell terminal, and execute the following command:

```powershell
az ml experiment prepare -c docker
```

The parameter after the -c is the configuration we want to build. The project have 3 different configurations:

* local: configuration for executing the experiment job using a container based on the current conda environment (GPU enabled)
* docker: configuration for executing the experiment in a docker image based on conda_dependencies.yml, docker.compute and docker.runconfig (only CPU enabled)
* docker-gpu: configuration for executing the experiment in a docker image based on conda_dependencies_gpu.yml, docker-gpu.compute and docker-gpu.runconfig (GPU enabled). This configuration doesn't work when the docker container is Windows based, as it needs nvidia-docker as a launcher. In these cases, you should rely on Azure Virtual Machines (DSVM / Deep Learning / NC Series)

After successfully creating the docker container, the experiment job must be launched using the following command:

```powershell
az ml experiment submit -c docker visualSearchTraining.py
```

#### Setting up docker-gpu context

In case you want to execute in a GPU based docker, the best option is to execute it using an Azure Virtual Machine. There are several flavours of Virtual Machines available, but we recommend the [Data Science Virtual Machine for Linux (Ubuntu)](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/microsoft-ads.linux-data-science-vm-ubuntu) or the [Deep Learning Virtual Machine](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/microsoft-ads.dsvm-deep-learning). It's very important you select:
* Linux operative system (usually Ubuntu is recommended, as in [Ubuntu-based DSVM for Linux](https://docs.microsoft.com/en-us/azure/machine-learning/machine-learning-data-science-dsvm-ubuntu-intro) )
* HDD storage option (*not* SSD)
* NC series is the basic option (in general, any virtual machine series with GPU capability)
![image](https://user-images.githubusercontent.com/1222398/33500596-a9fdbe96-d6d9-11e7-8fc6-fcbb9032f67b.png)

Once the virtual machine is created, you need the public IP address, user and password. Then, you should run following command:

```powershell
az ml computetarget attach --name myvm --address <public_IP> --username <user> --password <password> --type remotedocker
```

This will create a couple of files in the folder `aml_config`, named `myvm.compute` and `myvm.runconfig`. Of those files, you need to open the `myvm.compute`, and copy the lines starting by `address:` , `username:` and `password:`. These lines should overwrite related lines in `docker-gpu.compute` file.

After this, you should prepare the image, and then, launch the experiment job, using the Workbench Powershell terminal.

```powershell
az ml experiment prepare -c docker-gpu
az ml experiment submit -c docker-gpu visualSearchTraining.py
```

### Step 5: Visual Studio Code (optional)

Optionally, you can also install Visual Studio Code as a side editor with AML Workbench. Visual Studio Code is a cross-platform (Windows/macOS/Linux) IDE, open source, built-in support for JavaScript, TypeScript and Node.js, and a large ecosystem of extensions for other languages (such as C#, Python, Go). 

Detailed instructions for installing Visual Studio Code can be found at [Documentation for Visual Studio Code](https://code.visualstudio.com/docs).
