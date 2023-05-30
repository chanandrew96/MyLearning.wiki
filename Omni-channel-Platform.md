# Omni-channel Platform 

# Customer Data Platform (CDP)

# Products and Collector provided
| Product | Based | Collector |
| --- | --- | --- |
| [Microsoft Dynamics 365][Microsoft Dynamics 365 Customer Insights] ([Power Automate][Power Automate]) | Cloud-based | [APIs][Dynamics 365 Customer Insights - Connector reference] |
| | | [CSV file][Dynamics 365 Customer Insights - Import Data] |
| [Backbase][Backbase] | | |
| [Oracle Unity Customer Data Platform][Oracle Unity Customer Data Platform] | | |
| [Tealium](https://tealium.com/) | | | 


# How to achive
1. Collect data
  - Use collector to collect information and data from system
2. Unify data (整合數據) and set up relationships
  - Unification Process may included:
    - Identifing the source fields
    - Removing duplicates
    - Matching conditions
    - Unifying fields
  - Then, Create relationships between the tables system created and ingested tables  
3. Enhance unified profiles
4. Create segments and activate data



# Collector
There are serval type of collector, you may choose the one fit your solutions and see which one is provided from the product you selected  
- APIs
- Database Collector
- File-Based Integration (Mostly CSV)
- Web Scraping
- Middleware

# Microsoft Dynamics 365 Customer Insights
[Dynamics 365 Customer Insights Demo Video from YouTube](https://www.youtube.com/watch?v=dbk0vMmtrwY)  
## Indirect Connection APIs
### Limitation
If you would like to use the [Real-time data ingestion with indirect connection APIs](https://learn.microsoft.com/en-us/dynamics365/customer-insights/real-time-data-ingestion#dynamics-365-customer-insights-connection), you are required to have a **valid license for premium connectors**  
## Direct Connection APIs
To work with direct connection APIs, you could make use of the [library](https://learn.microsoft.com/en-us/dynamics365/customer-insights/apis#customer-insights-client-libraries) provided from Microsoft  
| Language | Reference | Library Link |
| --- | --- | --- |
| C# | [Microsoft Document](https://learn.microsoft.com/en-us/dynamics365/customer-insights/apis#c-nuget) | [NuGet](https://www.nuget.org/packages/Microsoft.Dynamics.CustomerInsights.Api/) |
| NodeJS | [Microsoft Document](https://learn.microsoft.com/en-us/dynamics365/customer-insights/apis#nodejs-package) | [NPM](https://www.npmjs.com/package/@microsoft/customerinsights) |
| Python | [Microsoft Document](https://learn.microsoft.com/en-us/dynamics365/customer-insights/apis#python-package) | [Pypi](https://pypi.org/project/customerinsights/) |

## Data Source for Import
- [Azure Data Lake Storage, including Common Data Model](https://learn.microsoft.com/en-us/dynamics365/customer-insights/connect-common-data-model)
- [Azure Synapse Analytics](https://learn.microsoft.com/en-us/dynamics365/customer-insights/connect-synapse)
- [Microsoft Dataverse](https://learn.microsoft.com/en-us/dynamics365/customer-insights/connect-dataverse-managed-lake)
- [Power Query connectors](https://learn.microsoft.com/en-us/dynamics365/customer-insights/connect-power-query)


--- 

[Backbase]: https://www.backbase.com/
[Oracle Unity Customer Data Platform]: https://www.oracle.com/hk/cx/customer-data-platform/
[Microsoft Dynamics 365 Customer Insights]: https://dynamics.microsoft.com/en-sg/ai/customer-insights/
[Power Automate]: https://powerautomate.microsoft.com/zh-tw/
[Dynamics 365 Customer Insights - Connector reference]: https://learn.microsoft.com/en-us/connectors/customerinsights/
[Dynamics 365 Customer Insights - Import Data]: https://learn.microsoft.com/en-us/dynamics365/customer-insights/get-started#step-2-import-data