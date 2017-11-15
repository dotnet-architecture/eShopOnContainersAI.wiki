eShopOnContainersAI runs a image search engine which is based on [Computer Vision API](https://azure.microsoft.com/en-us/services/cognitive-services/computer-vision/), which is part of [Cognitive Services](https://azure.microsoft.com/en-us/services/cognitive-services/). 

## Pre-requisites:

 * Azure account : If you don't have an account already on Azure, you can opt in for [free account](https://azure.microsoft.com/en-us/free/) and get free dollars to spent on services

## Environment variables

As a developer, you need to follow steps indicated at [Cognitive Service Try experience](https://azure.microsoft.com/en-us/try/cognitive-services/). After setting up the Vision API service, you will need to update the file `.env` which is located at the root folder solution (but is not visible in Visual Studio, you need to located using file explorer). There, you need to comment out and update the entries for the following environment variables:

 * ESHOPAI_CS_VIS_KEY : vision api service key
 * ESHOPAI_CS_VIS_URI : vision api service request/response URI

Intructions for getting vision api service key and the vision api URI are available are available at After  [Get subscription keys for the Computer Vision API](https://docs.microsoft.com/en-us/azure/cognitive-services/computer-vision/vision-api-how-to-topics/howtosubscribe). Alternatively, in the Azure portal, select the tab `All Resources`, then look for the Vision API resource formerly created and selected it. Then, in the `Overview` panel, you will get the vision api service URL below the label named `Endpoint`. The vision api service key is located on the `Keys` panel of the Vision API resource, and you can use either `Key 1` or `Key 2`.