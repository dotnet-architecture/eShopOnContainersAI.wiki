eShopOnContainersAI runs a recommendation model which is based on Azure Machine Learning. As a developer, you will have to set up the datasets needed for training the model, deploy a model based on a solution from the Cortana Gallery 
and finally set up the environment variables targeting your model in Azure.

## Model management

The catalog recommendation itself is an [Azure Machined Learning](https://azure.microsoft.com/en-us/services/machine-learning-studio/) service, based on the [Matchbox Recommender](https://msdn.microsoft.com/en-us/library/azure/dn905987.aspx?f=255&MSPPError=-2147217396) model. 

Pre-requisites:

 * Azure login : If you don't have an account already on Azure, you can opt in for [free account](https://azure.microsoft.com/en-us/free/) and get free dollars to spent on services.
 * Machine Learning workspace: Once you have a valid azure account, you will need to create a Machine Learning Studio workspace ([instructions here](https://docs.microsoft.com/en-us/azure/machine-learning/studio/create-workspace))

After setting up your account and workspace, you will download the pre-build catalog recommender into your workspace. The model is available at [Catalog Recommendation model](https://gallery.cortanaintelligence.com/Experiment/Catalog-Recommendation) available at the [Cortana Gallery](https://gallery.cortanaintelligence.com/). 

![Cortana Gallery - Catalog Recommendation](/img/AI/gallery-catalog-recommendation.png)

In the former page, you click on 'Open in Studio' button, and after, you will select in which workspace you want to use it.

![Machine Learning Studio - Catalog Recommendation workspace](/img/AI/studio-recom-workspace.png)

After few seconds, you will see the Catalog Recommendation experiment. 

![Machine Learning Studio - Catalog Recommendation experiment](/img/AI/studio-recom-model.png)

You will click on the 'Run' button, and the model will be executed in Studio. After some seconds, the model will finish executing, and then you will be able to produce the predictive experiment, clicking on 'SetUp Web Service' > 'Predictive Web Service'.

![Machine Learning Studio - Create Predictive Experiment](/img/AI/studio-recom-predic.png)

There you need to click on 'Run' to execute the predictive model and check everything is fine. After the execution finishes, you will be able to click on 'Deploy as Web Service' > 'Deploy Web Service [New] Preview'.

![Machine Learning Studio - Web Services deployment](/img/AI/studio-recom-webservice.png)

After this screen, you might get another screen where you select the deployment storage account and price plan. Clicking on 'Deploy' will deploy the webservice on Azure, and after some seconds, you will get the Azure Machine Learning Web Services page. In the menu in the top, select Consume.

![Machine Learning Studio - Web Services / Consume](/img/AI/studio-recom-consume.png)

From this screen, you need the following configuration data: the (Secondary) Key and the Request-Response Uri. 

In the top menu, you can select the Test menu, test the deployed catalog recommendation web service. 

## Update solution

You have two options to configure the solution. If you always execute the solution via Visual Studio, in the project properties of the project Catalog.API, down the Debug tab, you need to introduce following environment variables:

 * ESHOPAI_AML_RECOM_KEY : recommendation service key
 * ESHOPAI_AML_RECOM_URI : recommendation service request/response uri

![Visual Studio - Catalog Environment variables](/img/AI/vs-recom-env.png)

The second option, if you launch the application via console command or client tools, then you need to add the configuration variables by hand in your environment.


## Dataset update
When you are using the experiment from the Cortana Gallery, you are using as well the original dataset. This dataset is composed by 3 files:

 * eShopContainersAI - users : users data
 * eShopContainersAI - catalog : product catalog data
 * eShopContainersAI - rankings : user-product ranking based on order items records

![Machine Learning Studio - Catalog Recommendation datasets](/img/AI/studio-recom-datasets.png)

In case you need to train the model with your own dataset, you need to upload those three files to Azure Machine Learning. You can obtain those files using a microservices, which are accessible either via swagger UI or direct endpoint service:

 * [users dump](http://localhost:5101/api/v1/CatalogAI/Dump) or [users swagger](http://localhost:5105/swagger/#!/AccountAI/ApiV1AccountAIDumpGet): endpoint for producing users.csv file
 * [catalog dump](http://localhost:5105/api/v1/AccountAI/Dump) or [catalog swagger](http://localhost:5101/swagger/#!/CatalogAI/ApiV1CatalogAIDumpGet): endpoint for producing catalog.csv file
 * [rankings dump](http://localhost:5102/api/v1/RankingsAI/Dump) or [ordering swagger](http://localhost:5102/swagger/#!/RankingsAI/ApiV1RankingsAIDumpGet): endpoint for producing rankings.csv file

Once these files are downloaded into your local machine, then you can upload them into the Machine Learning Studio. In the workspace, select New > Dataset > From local file. 

![Machine Learning Studio - Catalog Recommendation upload dataset](/img/AI/studio-recom-upload-dataset.png)

In the dialog box, you click on 'Choose file' and select the file from your local machine; you have to check 'This is a new version of an existing dataset', and from the dropdown, select the dataset to deprecate. 

![Machine Learning Studio - Catalog Recommendation update dataset](/img/AI/studio-recom-update-dataset.png)

After uploading the file/s, you need to update the model. Open your experiment, and then from Saved Datasets > My Datasets, select tha dataset/s you want to update in the model, and drop it threre. 

![Machine Learning Studio - Catalog Recommendation update experiment](/img/AI/studio-recom-update-experiment.png)

After updating the dataset/s, you will need to proceed as stated in the Model Management section
