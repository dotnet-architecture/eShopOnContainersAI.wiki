## Training Setup

### STEP 1: NVIDIA support

#### NVIDIA CUDA Toolkit

Tensorflow v.1.4 supports CUDA Toolkit version 8, which is available for Windows, macOS and Linux operative system. This version can be downloaded at the [CUDA Toolkit archive](https://developer.nvidia.com/cuda-toolkit-archive). First, you should install CUDA Toolkit 8 GA1, and then, CUDA Toolkit 8.0 GA2, as seen in the below figure:

![image](https://user-images.githubusercontent.com/1222398/34621459-8764ac9c-f249-11e7-9059-fdf16eae9b8f.png)

#### NVIDIA cuDNN

In the same way as with CUDA Toolkit, you should avoid to install latest version until Tensorflow support is confirmed for latest version. Until then, you should install cuDNN version 5 for CUDA 8.0, which can be downloaded at the [cuDNN Archive](https://developer.nvidia.com/rdp/cudnn-archive). The cuDNN supports Windows, macOS and Linux operative systems, and to download this package you will need to register in the NVIDIA developer forum.

### Step 2: Workbench setup

Deep learning networks can be trained to classify objects which were not previously trained for. eShopOnContainersAI provides a custom project that handles the training of an existing neural network. First, we will check how to open the project from the Workbench and from Visual Studio Code.

#### Workbench

Run the AML Workbench, and after sign in our Azure Experiment account, the main Workbench dashboard will be displayed on screen. From there, you should click on menu *File -\> Add Existing Projects as a Folder*; also you can access same functionality clicking on the *+* button, and then select *Add Existing Folder as Project*, as shown in the figure:

![image](https://user-images.githubusercontent.com/1222398/34621480-9e4ec6d6-f249-11e7-87d5-5f41c7d47254.png)

Then, in the right slide panel, click on Browse to navigate to the eShopOnContainersAI local repository, and select the workbench folder at the root of the repository. The Project name will be pre-populated with the project directory; an experimentation project will be created on Azure using the project name. The project description is optional, same as the Visualstudio.com GIT Repository. This repository is the one that will be used to host experimentation tracking data. Finally, check the Workspace field if you have several Experimentation Workspaces, as this will be used on your Azure accounting; otherwise, this field will be prepopulated with the Experimentation Workspace. Finish up the creation form clicking on the Create button, as shown below:

![image](https://user-images.githubusercontent.com/1222398/34621510-b6b18240-f249-11e7-9b41-88ace8efc909.png)

Creating a new project, or adding existing folder as a project, provokes the creation of an Experimentation workspace project in Azure. We can check this new created resource in the Azure portal, as the following screenshot confirms:

![image](https://user-images.githubusercontent.com/1222398/34621523-d3f7e934-f249-11e7-8f35-a7f6799c6df5.png)

If not configured before, this is a good opportunity to set up the external editor. You should only use Workbench to edit files which Workbench provide rich editing experience, such as Python Notebooks, Data Sources and Data preparation packages. Rest of project files, should be opened using another tool, which can be configured via menu File - \> Configure Project IDE. On the right slide panel, you should fill the Name of the program and enter the path to the application to use for opening the project folder. In the example below, we choose Visual Studio Code (check Visual Studio Code [documentation](https://code.visualstudio.com/docs) for installing steps), a lightweight and resourceful IDE with Python support, but you can also use Visual Studio or any other third party editor (PyCharm, [Eclipse](https://www.eclipse.org/ide/), ...)

![image](https://user-images.githubusercontent.com/1222398/34621533-e15e554a-f249-11e7-99e9-6d7eb52375ed.png)

Once the Project IDE has been configured and there is a project open in the Workbench, you can open the project folder using the menu File -\> Open Project, which will open the project using the configured IDE application

### Step 3: Python packages

In order to execute the training project, you need to install python dependencies (packages first). Workbench uses conda as a package manager, so to install those dependencies you will need to use either the Command prompt or the PowerShell terminal which are available in the File menu.

![image](https://user-images.githubusercontent.com/1222398/34621544-eea691fe-f249-11e7-9fd8-939986765909.png)

Following commands will be based on the PowerShell terminal, but if you rather prefer using Command prompt you should follow same commands.

First, we will check the conda environment in use, running the following command:

```ps
conda info ---envs
```

This command will show which conda environment is active, marked with a \* mark next to the path field, as shown below:

![image](https://user-images.githubusercontent.com/1222398/34621574-08ab48e2-f24a-11e7-9571-cd4fa9397296.png)

You should have at least one environment, named root, and this should be the one active.

Next, in case your computer is provided with a NVIDIA GPU, you should install package dependencies using following command:

```ps
conda env update -f .\aml_config\conda_dependencies_gpu.yml -n root
```

In the other hand, if your computer only has CPU, you should use the `conda_dependencies.yml` file instead of `conda_dependencies_gpu.yml` in previous command. After execution, you can check packages installed in current environment running the command:

```ps
conda list
```

![image](https://user-images.githubusercontent.com/1222398/34621631-38eaf386-f24a-11e7-9d9d-4cf843b9b054.png)

NOTE: Sometimes, there could be some errors when trying to install required packages. In that case, close Workbench, and launch the command again (installation can't proceed while Workbench is running or an Experimentation Job is going on). Other times, you will need to update conda and environment packages, executing following command:

```ps
conda update --all
```

As a recommendation, once the packages have been installed correctly, you should close Workbench and open it up again. This will provoke Workbench load former installed dependencies.

### Step 4: Folder Setup

Inside the workbench project folder, you should create a `data` folder, which will have two folders named `train` and `validation`, for the training set and the validation set respectively.

![image](https://user-images.githubusercontent.com/1222398/34621750-a84f42d6-f24a-11e7-929d-5799dba0ca11.png)

In the previous figure example, you can observe that the deep learning model will try to fit the image in one of the 4 categories (labels): bracelet, earrings, parasol and thermometer. Each folder in the training folder has a sibling folder in the validation folder; inside each of these folders, you will provide images appropriate for each label. At least, you need around 15 images per category, which should be split between train and validation sets; as an approximation, you can apply the 80% for training and 20% for validation rule. You can provide as many labels as you want, following same naming schema described here, but take into consideration that the total training time will vary depending on the training size.

### Step 5: Training

The aim of this scenario is to build a classification model based on a custom set of images. After deploying the file images to classify as specified in the Step 4, you need to train a deep learning network and save the trained model in a file, which later will be consumed by the microservice.

The model can be generated directly using a Python console, or using an Azure Experiment Job, what allows to keep a historical record of the trainings made over time.

#### Python Console

You need to open the Workbench PowerShell / Command Prompt console. Once the console is open, you need to issue the following command to execute the training on the data folder

```ps
python ./training.py
```

Former command will launch the training script, using a Tensorflow deep learning model. After execution completes, the model is saved in the outputs folder, using the name `model_tf.pb`. In the other hand, if you want to build a model based on a CNTK deep learning model, you should add the `cntk` parameter:

```ps
python ./training.py cntk
```

The model will be saved in the outputs folder as `model_cntk.pb`.

The training script also produces a file named `labels.txt` in the outputs folder; this file contains the labels used for training the model.

#### Azure Experiment Job

For building the model using an Experimentation Job, you need to open Workbench and load the workbench project.

##### Workbench

You can select local configuration, `training.py` script and click `Run` button to launch the Experiment Job. Next, you will observe in the right slide the Jobs panel; the job just submitted will appear as processing. While the job is running, if the job finishes successfully or otherwise an error is thrown, the state of the job will be updated accordingly. The Jobs panel acts as a monitor of current running jobs, but you can also check recent finished jobs.

![image](https://user-images.githubusercontent.com/1222398/34621828-f5153314-f24a-11e7-9d02-9ec0a37198c2.png)

The training will takes minutes, depending on your computer's hardware resources (mainly, CPU and GPU). Once is finished, the status of the job will updated to Finished (if finished successfully), and then you should click on the job execution title.

![image](https://user-images.githubusercontent.com/1222398/34621868-1a7f2d62-f24b-11e7-8c14-08c89716bd9a.png)

In the Job Execution report, you need to check the `model_tf.pb` file (or `model_cntk.pb` file if you launched a CNTK model) and click on `Download`, and check the `labels.txt` file and again on click on `Download` to save both files in your computer.

##### Console

Using the console is much more verbose, but at the same time, allows more fine-tuning and automatization options.

First, you need to open a Workbench PowerShell / Command Prompt console. Once the console is open, you need to login in Azure using the AZ CLI, and choose a default subscription:

```ps
# to authenticate
az login

# to list subscriptions
az account list -o table

# to set current subscription to a particular subscription ID
az account set -s "subscription_id"
```

Then, you submit your experiment using the local environment, with the following command:

```ps
az ml experiment submit -c local myscript.py
```

After the execution finishes, you will need to look up for your execution in the Runs panel of the Workbench application, and download the model as explained in the former Workbench section.

![image](https://user-images.githubusercontent.com/1222398/34621942-5df0797a-f24b-11e7-9d9d-852573f5472e.png)

### Step 6: Configure Artificial Intelligence API project

You will need to update the `.env` file which is located at the root folder of the repository (this file is not visible from Visual Studio, so you will need to access it using the File Explorer).

You need to update the value of the key `ESHOPAI_CV_MODEL`; in the case of this scenario, the valid values are `TensorFlowModel` or `CNTKModel`, depending on the type of deep neural network file generated.

The trained model and the labels file must be upload to the folder `Resources/models` of the Artificial Intelligence API project.

After updating the `.env` file and the models folder, you need to redeploy the whole solution again.
