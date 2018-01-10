eShopOnContainersAI runs a products recommendation model which is based on **Azure Machine Learning Studio**. 
As a developer, you will have to set up the datasets needed for training the model, deploy a model based on a solution/template we created for you and is available at the **Azure AI Gallery** and finally set up the environment variables targeting your model in Azure.

## Model management

The products recommendation itself is an [Azure Machined Learning Studio](https://azure.microsoft.com/en-us/services/machine-learning-studio/) service, based on the [Matchbox Recommender](https://msdn.microsoft.com/en-us/library/azure/dn905987.aspx?f=255&MSPPError=-2147217396) module available in Azure ML Studio.
The Matchbox Recommender Module in Azure ML is based on the Matchbox model originally developed by Microsoft Research. 

Pre-requisites:

 * Azure subscription account: If you don't have an account already on Azure, you can opt in for [free account](https://azure.microsoft.com/en-us/free/) and get free dollars to spent on services
 * Azure Machine Learning Studio workspace: Once you have a valid Azure account, you will need to [create a Machine Learning Studio workspace](https://docs.microsoft.com/en-us/azure/machine-learning/studio/create-workspace) 

After setting up your account and workspace, you will download the pre-built products recommender into your workspace. The model is available at [Catalog Recommendation model](https://gallery.cortanaintelligence.com/Experiment/Catalog-Recommendation-3) at the [Azure AI Gallery](https://gallery.cortanaintelligence.com/). 

![Azure AI Gallery - Catalog Recommendation](https://github.com/dotnet-architecture/eShopOnContainersAI/blob/dev/img/AI/gallery-catalog-recommendation.png)

In the former page, you click on 'Open in Studio' button. When you are back in the Machine Learning Studio, you will be prompted to select the region / workspace you want to use.

![Machine Learning Studio - Catalog Recommendation workspace](https://github.com/dotnet-architecture/eShopOnContainersAI/blob/dev/img/AI/studio-recom-workspace.png)

After few seconds, you will see the Catalog Recommendation experiment. At the bottom of the screen, there is a menu containing action related to the experiment. You will click on the 'Run' button, and the model will be executed in Studio. When the execution finishes, if there is no error, you will be able to produce the predictive experiment, clicking on 'SetUp Web Service' > 'Predictive Web Service'.

![Machine Learning Studio - Create Predictive Experiment](https://github.com/dotnet-architecture/eShopOnContainersAI/blob/dev/img/AI/studio-recom-predic.png)

A new tab is created, next to the Training Experiment, it appears a new Predictive experiment. In the new tab, you need to click on 'Run' to execute the predictive experiment, and check everything is fine. After the execution finishes, you will be able to click on 'Deploy as Web Service' > 'Deploy Web Service [New] Preview'.

![Machine Learning Studio - Web Services deployment](https://github.com/dotnet-architecture/eShopOnContainersAI/blob/dev/img/AI/studio-recom-webservice.png)

After this screen, you might get another screen where you select the deployment storage account and price plan. Clicking on 'Deploy' will deploy the webservice on Azure. 
In the next screen, select 'Consume' at the menu in the top of the page.

![Machine Learning Studio - Web Services / Consume](https://github.com/dotnet-architecture/eShopOnContainersAI/blob/dev/img/AI/studio-recom-consume.png)

From this page, you need the following configuration data: the (Secondary) Key and the Request-Response Uri. 

In the top menu, you can select the Test menu, and test the deployed catalog recommendation web service. 

## Environment variables

You need to update the file `.env` which is located at the root folder solution (but is not visible in Visual Studio, you need to located using file explorer). There, you need to comment out and update the entries for the following environment variables:

 * ESHOPAI_AML_RECOM_KEY : recommendation service key
 * ESHOPAI_AML_RECOM_URI : recommendation service request/response URI

The recommendation service key and the recommendation service URI are available from the Azure Machine Learning Studio, select the deployed web service from last step in previous section, and you will get a configuration page for the web service. Depending in the type of web service you deployed (either classic or new), you will get the API key and the request / response URI.

## Dataset update
When you are using the experiment from the Cortana Gallery, you are using as well the original dataset. This dataset is composed by 3 files:

 * eShopContainersAI - users : users data
 * eShopContainersAI - catalog : product catalog data
 * eShopContainersAI - order items : order items data

![Machine Learning Studio - Catalog Recommendation datasets](https://github.com/dotnet-architecture/eShopOnContainersAI/blob/dev/img/AI/studio-recom-datasets.png)

In case you need to train the model with your own dataset, you need to upload those three files to Azure Machine Learning. You can obtain those files using a microservices, which are accessible either via swagger UI or direct endpoint service:

 * [users dump](http://localhost:5105/api/v1/AccountAI/DumpToCSV) or [users swagger](http://localhost:5105/swagger/#!/AccountAI/ApiV1AccountAIDumpToCSVGet): endpoint for producing users.csv file
 * [catalog dump](http://localhost:5101/api/v1/CatalogAI/DumpToCSV) or [catalog swagger](http://localhost:5101/swagger/#!/CatalogAI/ApiV1CatalogAIDumpToCSVGet): endpoint for producing catalog.csv file
 * [rankings dump](http://localhost:5102/api/v1/OrderingAI/DumpToCSV) or [ordering swagger](http://localhost:5102/swagger/#!/OrderingAI/ApiV1OrderingAIDumpToCSVGet): endpoint for producing orderItems.csv file

Once these files are downloaded into your local machine, then you can upload them into the Machine Learning Studio. In the workspace. Back at Studio, select New > Dataset > From local file from the bottom menu. 

![Machine Learning Studio - Catalog Recommendation upload dataset](https://github.com/dotnet-architecture/eShopOnContainersAI/blob/dev/img/AI/studio-recom-upload-dataset.png)

In the dialog box, you click on 'Choose file' and select the file from your local machine; you have to **check** 'This is a new version of an existing dataset', and from the dropdown, select the dataset to deprecate. 

![Machine Learning Studio - Catalog Recommendation update dataset](https://github.com/dotnet-architecture/eShopOnContainersAI/blob/dev/img/AI/studio-recom-update-dataset.png)

Next you need to update the model. Open the Catalog Recommendatio experiment, and then from Saved Datasets > My Datasets, select tha dataset/s you want to update in the model, and drop it in the canvas experiment. 

![Machine Learning Studio - Catalog Recommendation update experiment](https://github.com/dotnet-architecture/eShopOnContainersAI/blob/dev/img/AI/studio-recom-update-experiment.png)

After updating the dataset/s in the canvas, you will need to proceed as stated in the Model Management section. Along the process, if you override current web service, the API key and request/response URI will remain the same.
