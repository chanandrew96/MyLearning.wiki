# Omni-channel Platform 

# Customer Data Platform (CDP)

# Products and Collector provided
| Product | Based | Collector |
| --- | --- | --- |
| Microsoft Dynamics 365 (Power Automate) | Cloud-based | [APIs][Dynamics 365 Customer Insights - Connector reference] |
| | | [CSV file][Dynamics 365 Customer Insights - Import Data] |

# How to achive
1. Collect data
  - Use collector to collect information and data from system


# Collector
There are serval type of collector, you may choose the one fit your solutions and see which one is provided from the product you selected  
- APIs
- Database Collector
- File-Based Integration (Mostly CSV)
- Web Scraping
- Middleware

# Microsoft Dynamics 365 Customer Insights
## Limitation
### Indirect Connection APIs
If you would like to use the [Real-time data ingestion with indirect connection APIs](https://learn.microsoft.com/en-us/dynamics365/customer-insights/real-time-data-ingestion#dynamics-365-customer-insights-connection), you are required to have a valid license for premium connectors  
### Direct Connection APIs
To work with direct connection APIs, you could make use of the [library](https://learn.microsoft.com/en-us/dynamics365/customer-insights/apis#customer-insights-client-libraries) provided from Microsoft  
| Language | Reference | Library Link |
| --- | --- | --- |
| C# | [Microsoft Document](https://learn.microsoft.com/en-us/dynamics365/customer-insights/apis#c-nuget) | [NuGet](https://www.nuget.org/packages/Microsoft.Dynamics.CustomerInsights.Api/) |
| NodeJS | [Microsoft Document](https://learn.microsoft.com/en-us/dynamics365/customer-insights/apis#nodejs-package) | [NPM](https://www.npmjs.com/package/@microsoft/customerinsights) |
| Python | [Microsoft Document](https://learn.microsoft.com/en-us/dynamics365/customer-insights/apis#python-package) | [Pypi](https://pypi.org/project/customerinsights/) |



[Dynamics 365 Customer Insights - Connector reference]: https://learn.microsoft.com/en-us/connectors/customerinsights/
[Dynamics 365 Customer Insights - Import Data]: https://learn.microsoft.com/en-us/dynamics365/customer-insights/get-started#step-2-import-data