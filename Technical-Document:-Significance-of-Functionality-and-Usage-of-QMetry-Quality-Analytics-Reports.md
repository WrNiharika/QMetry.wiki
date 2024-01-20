# Table of Contents
1. [Abstract](#abstract)
2. [Pre-requisites](#Pre-requisites)
3. [Introduction](#Introduction)
4. [Significance of QMetry Quality Analytics Reports](#Significance-of-QMetry-Quality-Analytics-Reports)
5. [Functionalities of QMetry Quality Analytics Reports](#Functionalities-of-QMetry-Quality-Analytics-Reports)
6. [Create Custom Reports with QMetry Insights](#1Create-Custom-Reports-with-QMetry-Insights)
7. [Create Custom Reports on QMetry for Business Users](#11Create-Custom-Reports-on-QMetry-for-Business-Users)
8. [Create Custom Reports on Qmetry for Technical Users](#12Create-Custom-Reports-on-Qmetry-for-Technical-Users)
9. [View Reports on Qmetry Custom Gadget](#2View-Reports-on-Qmetry-Custom-Gadget)
10. [Update/Edit/Change Reports on Qmetry Custom Gadget](#21Update/Edit/Change-Reports-on-Qmetry-Custom-Gadget)
11. [Share Reports on Qmetry Custom Gadget](#22Share-Reports-on-Qmetry-Custom-Gadget)
12. [Create new custom dashboards with Qmetry Custom Dashboard](#3Create-new-custom-dashboards-with-Qmetry-Custom-Dashboard)
13. [Scheduling a dashboard with Qmetry Custom Dashboard](#31Scheduling-a-dashboard-with-Qmetry-Custom-Dashboard)
14. [Sharing a dashboard with Qmetry Custom Dashboard](#32Sharing-a-dashboard-with-Qmetry-Custom-Dashboard)
15. [Conclusion](#Conclusion)

<div align = "left">
<a href = "[https://https://www.youtube.com/watch?v=l74p8YZFRSI">
<img src = "[https://img.youtube.com/watch?v=l74p8YZFRSI](https://urldefense.com/v3/__https:/www.youtube.com/watch?v=l74p8YZFRSI__;!!EWETVAMtCZQyTG4!X7VwOpS3fQShtpI5HuzPnFCv8QpjfKRJstykZuG0buzGJVRUtm9iF6fDM5pMsCXJAMketwUWF8qIEioAtN5YBA5GeCc$)">
</a>
</div>

# Abstract 

QMetry v-8.6 introduces an advanced reporting module which is powerful, feature-rich and easy to use. In this guide, we will walk through how users can easily create custom reports on QMetry; and the significance of its functionality and usage of these reports.

# Pre-requisites

Download and Install QMetry v 8.6.

# Introduction

Quality assurance in software development is paramount for the delivery of top-notch products to end-users. QMetry Quality Analytics Reports are a powerful tool for monitoring, analysing, and optimising software testing and quality management processes. The tool offers actionable insights, comprehensive metrics, and streamlined reporting mechanisms. 
Grounded in industry best practices, QMetry delivers exceptional system reports, ensuring optimal performance and adherence to quality standards.

# Significance of QMetry Quality Analytics Reports


* **Tailored Reports for Diverse Users:** Qmetry offers the flexibility for users to generate personalized reports, catering to both business and technical users. Business users can simply create highly tailored reports by using the drag-and-drop feature.
* **User-Controlled Customization:** Empowers users to efficiently manage and customize their gadgets, enabling them to edit, delete, and share reports within their teams, ensuring flexibility in report creation.
* **Enhanced Collaboration:** The dashboard sharing and live links feature facilitates seamless collaboration within teams. Users can share read-only dashboards, ensuring that all stakeholders have access to relevant and timely information.
* **Real-time Analytics**: Offers real-time analytics, ensuring users have access to up-to-date information on test execution, defect trends, and critical metrics. This aids in making informed and timely decisions.
* **Cross-Project Visibility:** This enables teams to share and access dashboards across different projects. This functionality facilitates the identification of trends, bottlenecks, and areas for improvement, optimizing testing efforts and improving overall test coverage.

# Functionalities of QMetry Quality Analytics Reports

## 1.	Create Custom Reports with QMetry Insights

![image](https://github.com/WrNiharika/QMetry/assets/131643245/ae5ec3e6-7a81-407f-b5b4-9cbf7f93a828)

**QMetry Insights** enables users to create custom reports called ‘Gadgets’. Users can create -
* **Visual Reports** – Tailored for business users to visualize, design and create custom reports.
* **Advance Query Report** – Tailored for technical users with SQL knowledge to generate highly customizable reports.

## 1.1	Create Custom Reports on QMetry for Business Users

![image](https://github.com/WrNiharika/QMetry/assets/131643245/fa7c73f5-a75f-46f9-b8f0-25c85abd04fc)

QMetry's Visual Reports module enables organizations to effortlessly generate customized reports for specific test environments. With easy drag-and-drop functionality, users can create gadgets and apply various customizations such as group by, sort, alias, and multiple filters on each table column, resulting in highly tailored and detailed gadgets.

* **Filters** – Apply ‘n’ number of conditions on the entities. 
  E.g. Test Execution Status = Passed
* **Alias** – Change the name of a column header.
* **Sort By** – Arrange the contents in ascending or descending.
* **Group By** - Arrange data based on common values.
* **Math** – Apply mathematical formulas like Count.
* **Remove** – Remove a particular field to edit the report.

Users can click on ‘Generate Table’ after adding all the relevant fields and applying the required customizations.  They can further make modifications to this table as needed and click on ‘re-generate’. 
If the generated report meets the user's needs, they can save it by selecting 'Add Gadget,' providing a suitable name and description (optional) that explains the report's purpose. This newly saved report can be accessed from the ‘Qmetry Custom Gadget Section’.

## 1.2	Create Custom Reports on Qmetry for Technical Users 

![image](https://github.com/WrNiharika/QMetry/assets/131643245/7b940fb7-d586-4d85-a58e-182bb165ed20)

QMetry's Advanced Query Report empowers users with enhanced power and flexibility, allowing the creation of custom reports by using basic to complex SQL queries. It is tailored for technically proficient users with varying levels of SQL knowledge.

### Understanding the UI of Advanced Query Report
* On the left, there is a list of tables with expandable fields containing consolidated QMetry data for real-time report generation. 
* On the right, the Smart Query Editor enables the writing and execution of 'Select' SQL statements for report generation. The editor does not support Create, Update or Delete statements. It also has autosuggestions that assist the developer with relevant inputs. It also enables the user to apply dynamic filters.

![image](https://github.com/WrNiharika/QMetry/assets/131643245/eed0554d-664d-476c-ae01-d45608954bf2)

After composing the query, users can validate it by clicking 'Fetch Filters and Verify,' and upon confirmation, execute the query by clicking 'Run Query,' displaying the output in the table structure. Users can switch views as per their requirements.
If the generated report aligns with user needs, they can save it by selecting 'Add Gadget,' providing a relevant name and optional description explaining the report's purpose. The saved report is accessible in the 'QMetry Custom Gadget Section.'

![image](https://github.com/WrNiharika/QMetry/assets/131643245/cbe3a598-6050-4d89-801d-9fc581327699)



## 2.	View Reports on Qmetry Custom Gadget

![image](https://github.com/WrNiharika/QMetry/assets/131643245/00adc42c-7a9d-4def-a717-8f9de97ae8c7)

The ‘Qmetry Custom Gadget’ feature allows users to access saved gadgets. They can further edit, delete, or share their created gadgets with their team members. This module has two distinct tabs - 

* **'My Gadget' tab** – Shows all gadgets created by the logged-in user. When a gadget is created for the first time it set as private, on sharing it becomes a public gadget. 
* **'Shared Gadget' tab** – Displays gadgets created by others and shared with the user. Shared gadgets are view-only and un-editable. 

### 2.1	Update/Edit/Change Reports on Qmetry Custom Gadget

Within the 'My Gadget' Tab of Qmetry Custom Gadget, users can easily modify any gadget using the 'Edit Report' feature. 

![image](https://github.com/WrNiharika/QMetry/assets/131643245/7cead57c-ccc3-4618-917b-2eda0ffea8dd)

This feature enables the user to remove or add new fields to the table. Users can also customize entity names or apply more filters. Qmetry Custom Gadget further, empowers users to change the report structure, from table view to column, cross table, bar, line etc.

![image](https://github.com/WrNiharika/QMetry/assets/131643245/d3283640-ce69-438c-a885-1b78c1b7a24c)

Selecting the Column view would give you the below result:

![image](https://github.com/WrNiharika/QMetry/assets/131643245/80ea620f-f630-4ae7-a47f-9aee0fa1280c)

Upon completing all modifications, users can save the changes by selecting 'Update Gadget' and making any necessary adjustments to the gadget name and description.

![image](https://github.com/WrNiharika/QMetry/assets/131643245/51535926-1d8c-4221-8ef1-2488f3c542d4)


### 2.2	Share Reports on Qmetry Custom Gadget

The gadget/report created and owned by the user can be shared with other team members. User can share a gadget individually with users of my team or can share this gadget with all individuals of a project or for a specific role.

![image](https://github.com/WrNiharika/QMetry/assets/131643245/8ee7e93b-fed1-4937-998d-212cfc1593b7)

Initially, when a gadget is created, it is private; however, once shared with other team members, it transforms into a public gadget. The shared gadgets are view-only. These shared gadgets can be added to the dashboard, where the filters of the gadgets can be modified, but the underlying report creation logic cannot be altered.

![image](https://github.com/WrNiharika/QMetry/assets/131643245/fc74a62c-41c9-4c89-b23f-7dbe0c068c10)

## 3.	Create new custom dashboards with Qmetry Custom Dashboard 

![image](https://github.com/WrNiharika/QMetry/assets/131643245/3b3115cd-ad7d-408d-8d31-41fb0195f31a)

Qmetry Custom Dashboard UI has two sections – 

* **My Dashboard **– List of all the dashboards that the user has created. (view/edit)
* **Share Dashboard** – List of dashboards shared by other users. (view-only)

Steps to create a new custom dashboard – 

1. Click on ‘New’ on the right.
2. Enter the name of the new project dashboard.
3. Click on ‘Create Dashboard’

Once this dashboard is created, you can add custom gadgets to this dashboard.

![image](https://github.com/WrNiharika/QMetry/assets/131643245/c2fdf7c8-4bb9-4ca3-9b43-6c1eebd6fdfd)

1. Click on ‘Add Gadgets’.
2. On the gadget list there are three options –
> * System Gadget – system-defined gadgets
> * My Gadget – user-created gadgets
> * Shared Gadget – gadgets shared by other users
3. Select the desired dashboards from the list

![image](https://github.com/WrNiharika/QMetry/assets/131643245/b309ee6a-c9ac-4af9-8dee-ad644369b126)

On selecting the gadgets the dashboard would appear as above. It would display the gadgets selected. On this the following functions are available – 
* View query of the dashboard.
* View description of the dashboard.
* Change the project filters by clicking on the T on the right hand side
* Edit and export 

![image](https://github.com/WrNiharika/QMetry/assets/131643245/2058beb1-3a13-431c-ab75-f27c6ac1a07c)

### 3.1	Scheduling a dashboard with Qmetry Custom Dashboard

Users have the ability to schedule dashboards on a recurring basis with any user, on a daily, weekly, or monthly interval at specific times. This is achieved by providing a start date, end date, along with a description and body. Existing schedules can also be edited by navigating to the schedules section.

![image](https://github.com/WrNiharika/QMetry/assets/131643245/9cf41579-e46e-4b64-b601-30c948552509)

### 3.2	Sharing a dashboard with Qmetry Custom Dashboard

Dashboards are shareable with multiple users on the team, allowing them to view the gadgets in a read-only format. Users can share the dashboard directly with others by entering ‘user name’ or they can create a live link to the dashboard by selecting the "Embedded Link" option.

**Steps to create a live link to the dashboard – **

1.	Click on the share dashboard button.
2.	Select the ‘Embedded Link Tab’. 
3.	Click on ‘Generate Link’.

When a dashboard is shared with other users, it transforms into a public dashboard. The dashboard owner retains the ability to delete it at any time.

![image](https://github.com/WrNiharika/QMetry/assets/131643245/5c66c6af-eb8e-4638-a3e9-18c30bf71c83)

# Conclusion
QMetry v8.6 provides customizable dashboards, real-time analytics, cross-project visibility, and in-depth analysis tools, empowering organizations to make informed decisions, foster continuous improvement, and deliver high-quality software products to end-users.


