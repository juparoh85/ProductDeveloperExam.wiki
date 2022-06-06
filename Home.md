# Azure Developer Exam  
(azureexamqualit20220530)  
  
Welcome to the Azure Developer exam from Qual.IT. Please read the instructions carefully before starting to resolve the exam.  
 
## Instructions  
1.	The code of the exam should be pushed to the GitHub repository azureexamqualit20220530  
2.	All the resources needed to deploy the application should be created in the Azure resource group azureexamqualit20220530 
3.	To grant access to the Azure resource group, please send the email address to be granted to Jairo.Soto@qualitservices.tech  
4.	The exam consists of 3 User Stories, and each story has a value of 30 points.  

## Exam description  
The company ABC needs to implement an inventory system, and you have been selected as Azure Developer to implement the solution. The solution should allow to:  
•	Create, update and delete products. A product has a name, a description and a brand  
•	Manage quantities per product. The interface should allow to add/subtract quantities per product.  

## User Story 1  
Description   
Define and create the resources in Azure to implement the storage to persist the data.   
Acceptance criterium  
* •	Add story points to the user story and explain why this value was assigned.  
* •	Select a kind of Azure Resource to persist data.  
* •	Explain why you choose this kind of Azure Resource.  
* •	Create the Azure Resources.  
* •	Create the data model.  

**The selected resource is SQL Azure Database to persist the products information. This resource was selected because the kind of information is intended to be rigid as not modifiable in its structure as this data structure acts like an inventory system. And as it is a Microsoft product can be linked easily with Microsoft technologies.**

![image](https://user-images.githubusercontent.com/87679263/172169669-d40ed297-da9a-4248-9f86-f1565843530f.png)

![image](https://user-images.githubusercontent.com/87679263/172169699-edc9e30b-70f3-4b29-a3c4-6b42a028ab63.png)

## User Story 2  
Description   
Define and create the resources in Azure and develop a Rest API that should be used to communicate with the Web Modules and the persistence data resources.  
Acceptance criterium  
•	Add story points to the user story and explain why this value was assigned.  
•	The Rest APIs should be developed in C# language:  
o	CRUD to maintain the products.  **DONE**
 
o	An API to affect quantities per product.  **DONE**.
* •	Choose a .Net target Framework and explain why you choose that framework. 
* **.NetFramework 4.8, its one of the most recent for .NET simple light applications. And its compatibility with these kinds of projects.**
* •	Push your changes to the code repository.  
**> This project is hosted at https://github.com/juparoh85/ProductDeveloperExam**
* •	The Rest API should be deployed to an Azure App Service, using GitHub Actions, every time there are new changes pushed into the main branch. 
* The github pipeline it is already linked and attached to the Azure Dev Ops CI/CD pipeline created for the Azure WebApp.
* •	Each time a change in a quantity applies, there should be a notification in Azure Insight.  
**There can’t not be possible to set this resource because of the permissions limitations of the subscription and my role.**
![image](https://user-images.githubusercontent.com/87679263/172171426-e0ba846d-4cd0-4f65-a926-2e1c12a4dbea.png)

![image](https://user-images.githubusercontent.com/87679263/172171532-390a7561-921c-430c-942c-c4671bcec7e3.png)


## User Story 3 - Optional  
Description   
Develop a basic user web dashboard to create/update/delete products and affect their quantities.  
Acceptance criterium  
* •	Add story point to the user story and explain why this value was assigned  
* •	Select a Web Framework to implement the Dashboard  
**> This Dashboard are going to use jQuery y Ajax**
* •	Add an authentication module  
Has a simple authentication module with individual User access
* •	Push the changes to the code repository  
**> Project Hosted in https://github.com/juparoh85/ProductDashboard**
* •	Create an app service in Azure that hosts the dashboard  

