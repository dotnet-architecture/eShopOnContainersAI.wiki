The Cognitive Services scenario have the following requirements:

-   Azure account (this requirement is assumed, otherwise opt in for a [free Azure account](https://azure.microsoft.com/en-us/free/))

-   Register for using the [Computer Vision API](https://azure.microsoft.com/en-us/try/cognitive-services/?api=computer-vision)

-   Configure project

## Step 1: Computer Vision API registration

There are two ways to subscribe for using Cognitive Services: using the Cognitive Services trial page and using the Azure Portal.

### Cognitive Service Trial
The Cognitive Service Trial is recommended for developers that want to test new possibilities offered by Cognitive Services. The registration process is very intuitive, and it is described in [Obtaining subscription keys](https://docs.microsoft.com/en-us/azure/cognitive-services/computer-vision/vision-api-how-to-topics/howtosubscribe) documentation page.

![image](https://user-images.githubusercontent.com/1222398/34602591-9d8f0b32-f200-11e7-82dc-3afac69db761.png)

When you finish the registration, you should annotate Endpoint URI and API Service Key 1 / Key 2 values shown in the last screen. If you missed to annotate those values, you can access them anytime in the [Cognitive Service](https://azure.microsoft.com/try/cognitive-services/) trial page.

### Azure portal

The second option is register a full-fledged Cognitive Services subscription. This subscription is available in the Azure portal, and you must select in this case the **Computer Vision** API type, deployment region, pricing tier (there is a free price and a pay-per-use tier), and the resource group assigned for it.

![image](https://user-images.githubusercontent.com/1222398/34602608-b09dd384-f200-11e7-91ae-1cdb0dd385b8.png)

After the resource has been created, you should check the resource in order to annotate the Endpoint URI and API Service keys, as show in previous figure.

## Step 2: Configure project

You will need to update the `.env` file which is located at the root folder of the repository (this file is not visible from Visual Studio, so you will need to access it using the File Explorer). There, you need to comment out and update the value of the entries related to the Computer Vision API:

- `ESHOPAI_CS_VIS_KEY`: vision API service key
- `ESHOPAI_CS_VIS_URI`: vision API service request/response URI
