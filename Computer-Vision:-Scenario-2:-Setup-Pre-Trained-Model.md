You will need to update the `.env` file which is located at the root folder of the repository (this file is not visible from Visual Studio, so you will need to access it using the File Explorer).

You need to update the value of the key `ESHOPAI_CV_MODEL`; for this scenario, you must enter the value TensorFlowInception.

After updating the `.env` file, you need to redeploy the whole solution again.

This configuration downloads the model from Internet, so you will need an Internet connection from the docker container. For this reason, the first time you use the service, it will take some time to download it and unzip it.
