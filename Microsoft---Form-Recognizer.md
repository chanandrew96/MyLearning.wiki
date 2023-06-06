# Form Recognizer
Microsoft Form Recognizer provide function that can help user to read though the document.
Function:
- OCR (For both Printed and Handwritten)  
- Layout Analyst  
- Data extracting  
  - Table data  
  - Key-Value data  
There are pre-built model for process command documents (in US)  
Form Recognizer is part of Azure Cognitive Service, and provided [list of features](https://learn.microsoft.com/en-us/azure/cognitive-services/language-service/overview)  

| Features & Limitation | 
| --- |
| [Characteristics and limitations of Form Recognizer - Accuracy](https://learn.microsoft.com/en-us/legal/cognitive-services/form-recognizer/fr-characteristics-and-limitations) |

## Pre-Request for using Form Recognizer  
To use Form Recognizer, you must create a Azure Pay-as-you-go account and create Form Recognizer Resource on Azure Portal  
You can create a Free Tier Resource for trial, and it provided up to 500 page / transaction per month  
You may check the detail pricing on [Microsoft Website](https://azure.microsoft.com/zh-tw/pricing/details/form-recognizer/)  

## Form Recognizer Studio  
To build your model, you can use Form Recognizer Studio to:
- Data labeling  
- Train model  
- Test trained model  

## Build application using Form Recognizer features
To build application using the features on Form Recognizer, you could use SDK provided by Microsoft, or call by RESTful API  
[SDK language support](https://learn.microsoft.com/zh-tw/azure/applied-ai-services/form-recognizer/sdk-preview?view=form-recog-3.0.0&tabs=csharp#supported-languages):
- .NET/C#
- JAVA
- JavaScript
- Python  

Since there are multiple version of the Form Recognizer API, you need to check the version of SDK you using support for the API version you aims.  
Check the support client [here](https://learn.microsoft.com/zh-tw/azure/applied-ai-services/form-recognizer/sdk-preview?view=form-recog-3.0.0&tabs=csharp#supported-languages)  

## Train your model
There are 2 type of custom model:
- Custom Template Model (custom form)  
- Custom Neural Model (custom document)  

If you would like to use custom model, you must make use of [Form Recognizer v3.0 or above](https://learn.microsoft.com/zh-tw/azure/applied-ai-services/form-recognizer/containers/form-recognizer-container-install-run?view=form-recog-3.0.0&tabs=read)  

## Using Form Recognizer in container
Using Form Recognizer in container, you may reference to Azure Docs on [GitHub](https://github.com/MicrosoftDocs/azure-docs/blob/main/articles/applied-ai-services/form-recognizer/containers/form-recognizer-container-configuration.md)) or [Microsoft Learn](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/containers/form-recognizer-container-install-run?view=form-recog-3.0.0&tabs=read)  
You could find the Container Images from [Microsoft Artiface Registry](https://mcr.microsoft.com/en-us/catalog?search=form%20recognizer)  

| Image | Source |
| --- | --- |
| [Azure Cognitive Services](https://hub.docker.com/_/microsoft-azure-cognitive-services) | Docker |
| [Azure Cognitive Services Form Recognizer Studio](https://hub.docker.com/_/microsoft-azure-cognitive-services-form-recognizer-studio) | Docker |
| [Azure Cognitive Services Form Recognizer Custom API](https://hub.docker.com/_/microsoft-azure-cognitive-services-form-recognizer-custom-api) | Docker |
| [Azure Cognitive Services Form Recognizer Custom Supervised](https://hub.docker.com/_/microsoft-azure-cognitive-services-form-recognizer-custom-supervised) | Docker |
| [Azure Cognitive Services Form Recognizer Studio](https://mcr.microsoft.com/en-us/product/azure-cognitive-services/form-recognizer/studio/about) | Microsoft Artifact Registry |
| [Azure Cognitive Services Form Recognizer Custom Template 3.0](https://mcr.microsoft.com/en-us/product/azure-cognitive-services/form-recognizer/custom-template-3.0/about) | Microsoft Artifact Registry |




## Latest udpates in Azure Form Recognizer
[What's new in Azure Form Recognizer](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/whats-new?view=form-recog-3.0.0&tabs=csharp)  

## Reference
[Form Recognizer 3.0 Documentation](https://learn.microsoft.com/pdf?url=https%3A%2F%2Flearn.microsoft.com%2Fzh-tw%2Fazure%2Fapplied-ai-services%2Fform-recognizer%2Ftoc.json%3Fview%3Dform-recog-3.0.0)  
[Microsoft Learn - Use prebuilt Form Recognizer models](https://learn.microsoft.com/en-us/training/modules/use-prebuilt-form-recognizer-models/)  
[Azure Products available by region](https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/?products=cognitive-services&regions=all)  
[Language support for Form Recognizer](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/language-support?view=form-recog-3.0.0)  
[Prerequisties - Install and run Form Recognizer containers](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/containers/form-recognizer-container-install-run?view=form-recog-3.0.0&tabs=custom#prerequisites)  
[GitHub - Azure-Docs](https://github.com/MicrosoftDocs/azure-docs)  