# Form Recognizer
Microsoft Form Recognizer provide function that can help user to read though the document.
Function:
- OCR (For both Printed and Handwritten)  
- Layout Analyst  
- Data extracting  
  - Table data  
  - Key-Value data  
There are pre-built model for process command documents (in US)  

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
