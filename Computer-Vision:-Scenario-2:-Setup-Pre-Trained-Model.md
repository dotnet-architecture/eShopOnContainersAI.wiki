For testing this scenario, you only need to update to update the `.env` file which is located at the root folder of the repository (this file is not visible from Visual Studio, so you will need to access it using the File Explorer).

Inside the '.env' file you should update the value of the key `ESHOPAI_CV_MODEL`; for this scenario, you must enter the value `TensorFlowInception`.

After updating the `.env` file, you need to redeploy the whole solution again.

This configuration downloads the model from Internet, so you will need an Internet connection in the docker container. For this reason, the first time you use the service it will take a few seconds until finishes downloading the model file.
