# Project Summary
A high-level summary of the project is a web-based application that displays data analytics information for sales organizations that use a CRM (Customer Relationship Management, like Salesforce) to track their data. We analyze a company's data and recommend how to most effectively develop sales representatives according to the data stored in the company's respective CRM. 
The idea for the application was developed by one of the international directors of sales from Qualtrics. We are building a software founded on the ideas and principles that made him successful. 

## Technologies
* Typescript
* Node
* React
* APEX
* AWS
* PSQL

## Team members

1. Chris Bradshaw
2. Dustin Watkins
3. Justin Behnke

## Test Plan
[Test Plan](https://github.com/dustintwatkins/CS428-Content/blob/master/Requirements/TestPlan.md)

## Team Organization
![](https://github.com/dustintwatkins/CS428-Content/blob/master/Team-Organization/TeamOrg.png)

## Architecture and Design
![](https://github.com/dustintwatkins/CS428-Content/blob/master/Requirements/RedactedDataAnalyticsToolDiagram.png?raw=true)

## Gant & Pert Charts
![](https://github.com/dustintwatkins/CS428-Content/blob/master/PERT%20%26%20GANT/Gant.png)
![](https://github.com/dustintwatkins/CS428-Content/blob/master/PERT%20&%20GANT/Pert.png?raw=true)
## Requirements
Most important features to be implemented first

1. Salesforce Data Synchronizer
    
   **Leader:** Justin B.  

   **Brief Description:** 
      * We need access to a client company's sales data stored in Salesforce.  
      We need to map their data to our database and be able to query from Salesforce and
      store the pertinent data in our database.

   **User Story:**
      * A company will describe their sales pipeline and where they store that data
      and we can synchronize their information to our database so that we can query it
      from our database in a usable format.

2. Authentication

   **Leader:** Chris B.

3. Skill Recommendation Algorithm

   **Leader:** Dustin W.

   **Brief Description:**
      * An algorithm that analyzes a linear sales pipeline for an individual sales
      representative's performance over the past 90 days and recommend a skill
      that sales representative should develop.

    **User Story:**
      * A sales rep can view which skill he/she should train on
      A sales manager can view the individual's on his/her team and know what
      skill each individual should be trained on

4. What if Calculator

   **Leader:** Dustin W.

   **Brief Description:**
      * Whatever skill the `Skill Recommendation Algorithm` suggests, calculate
      the sales representative's new income IF they were to become proficient
      (meaning performing at company/industry standard) at that skill. Return 
      the difference of their past 90-day revenue and potential income. This
      provides a dollar incentive to training and development of the recommended skill.

    **User Story:**
      * A sales representative can view how much a training is worth if they
      become proficient at that skill.

## Status Reports

### 10/19/2018 - 10/26/2018
![](https://github.com/dustintwatkins/CS428-Content/blob/master/Status-Reports/10:19-10:26.png)

### 10/13/2018 - 10/19/2018
![](https://github.com/dustintwatkins/CS428-Content/blob/master/Status-Reports/10.13-10.19.png)

### 10/6/2018 - 10/12/2018
![](https://github.com/dustintwatkins/CS428-Content/blob/master/Status-Reports/10.6-10.12.png)

### 9/29/2018 - 10/5/2018
![](https://github.com/dustintwatkins/CS428-Content/blob/master/Status-Reports/9.29-10.5.png?raw=true)

### 9/21/2018 - 9/28/2018
![](https://github.com/dustintwatkins/CS428-Content/blob/master/Status-Reports/9.21-9.28.png)

