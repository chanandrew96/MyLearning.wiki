# Database Hosting
| Database & Platform | Free? | Remarks |
| --- | --- | --- |
| [SQLite](https://github.com/chanandrew96/MyLearning/wiki/SQLite) | Free (File-based) | | 
| MySQL Community Edition | | |
| MySQL | | |
| PostgreSQL | | |


# API Hosting
| API Platform | Free? |
| --- | --- |
| | |

# WebApp Hosting
| WebApp Platform | Free? | Remarks |
| --- | --- | --- |
| [Netlify](https://www.netlify.com/) | Both Free & Paid Plan | Host static Front-end website & Serverless backend Service |
| [Glitch](https://glitch.com/) | Both Free & Paid Plan | WebApp |
| [w3schools](https://www.w3schools.com/spaces/index.php) | | |

# VPS
| VPS Platform | Free? | Remarks |
| --- | --- | --- |
| [DigitalOcean](https://www.digitalocean.com/) | Free (Based on selected service) | WebApp / Database |
| Linode | | |
| Heroku | | |
| Glitch | | |

# DNS 
| DNS | Free? | Remarks |
| --- | --- | --- |
| Namecheap | | |
| Google Domains | | |

## Reference
- [《賴田捕手：番外篇》第 37 天：用 Netlify 佈署前端網頁 (二)](https://ithelp.ithome.com.tw/articles/10257115)  
- [使用 Cloud Build 打造無伺服器服務的自動化部署流程](https://mile.cloud/zh/resources/blog/Building-an-automated-serverless-deployment-pipeline-with-Cloud-Build_590)  
- [CloudMile - #GCP手把手教學](https://mile.cloud/zh/resources/category/blog/32)  

# Architecture Design
## Components in Azure, AWS, GCP
| Azure | AWS | GCP | Usage |
| --- | --- | --- | --- |
| [Azure Cosmos / Azure SQL Database](https://azure.microsoft.com/en-us/products/category/databases/) | [AWS RDS](https://aws.amazon.com/tw/rds/) | [Google Cloud Database](https://cloud.google.com/products/databases?hl=zh-tw) | Database |
| [API Apps](https://azure.microsoft.com/en-us/products/app-service/api) | [EC2](https://codewithmukesh.com/blog/hosting-aspnet-core-webapi-on-amazon-ec2/) | [Google Cloud APIs](https://cloud.google.com/apis?hl=zh-tw) / [App Engine](https://cloud.google.com/appengine?utm_source=google&utm_medium=cpc&utm_campaign=japac-HK-all-en-dr-BKWS-all-super-trial-EXA-dr-1605216&utm_content=text-ad-none-none-DEV_c-CRE_652211835490-ADGP_Hybrid%20%7C%20BKWS%20-%20EXA%20%7C%20Txt%20~%20Compute_App%20Engine_google%20app%20engine_main-KWID_43700075738758630-aud-1644542956068%3Akwd-30786801983&userloc_9069536-network_g&utm_term=KW_google%20engine%20app&gclid=CjwKCAjwkLCkBhA9EiwAka9QRnbVlZgzYM0CUsB0JEtE5_irSLihT2TJrt0R1ANc69WGl3L7Qo7HIRoCjIQQAvD_BwE&gclsrc=aw.ds&hl=zh-tw) / [Cloud Endpoints](https://cloud.google.com/endpoints?hl=zh-tw) | WebAPI |
| [App Service](https://learn.microsoft.com/en-us/azure/app-service/quickstart-dotnetcore?tabs=net70&pivots=development-environment-vs) | [EC2](https://www.c-sharpcorner.com/article/deploy-mvc-application-on-amazon-ec2-using-web-deploy/) | [Compute Engine](https://cloud.google.com/dotnet/docs/getting-started/getting-started-on-compute-engine) / [App Engine](https://codelabs.developers.google.com/codelabs/cloud-app-engine-aspnetcore#0) | MVC App / Web |
| [Azure Load Balancer](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview) | [Amazon Elastic Load Balancer (ELB)](https://aws.amazon.com/elasticloadbalancing/) | [Cloud Load Balancing](https://cloud.google.com/load-balancing) | Load Balancer |
| [Azure Container Instances](https://learn.microsoft.com/en-us/training/modules/run-docker-with-azure-container-instances/) | [Amazon ECS](https://docs.aws.amazon.com/zh_tw/AmazonECS/latest/developerguide/create-container-image.html) | [Virtual Machine (VM) instance or an instance template](https://cloud.google.com/compute/docs/containers/deploying-containers) | Docker container |
| [Autoscale](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-overview) | [AWS Application Auto Scaling](https://aws.amazon.com/autoscaling/) | [Auto Scaling](https://cloud.google.com/compute/docs/autoscaler) [Sample](https://kejyuntw.gitbooks.io/google-cloud-platform-learning-notes/content/google-compute-engine/auto-scaling/auto-scaling-README.html) | Auto scale |
| [Azure Files / Azure Blobs](https://learn.microsoft.com/en-us/azure/storage/common/storage-introduction#sample-scenarios-for-azure-storage-services) | [S3 / EFS / FSx](https://aws.amazon.com/tw/products/storage/) | [Cloud Storage](https://cloud.google.com/storage?hl=zh-tw) | Storage |


## Azure
[Find the Azure storage tools or products you need](https://azure.microsoft.com/en-us/products/category/storage)  

## AWS
[Web Application Deployment on AWS](https://dev.to/aws-builders/web-application-deployment-on-aws-31a7)  

