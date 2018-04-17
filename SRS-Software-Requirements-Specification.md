#  **General Information**
# Project Name :
**Adopt Saba**-For more information visit our [Home Page](https://github.com/mutasemNidal/Adopt-Saba/blob/master/README.md) 

# Team : 
1. [Diaaldin Krea](https://github.com/diaaldin)
2. [Mutasem Nidal](https://github.com/mutasemNidal)
3. [Abed Akhras](https://github.com/abedakhras)
4. [Ahmad Asela](https://github.com/a7mad799)
5. [Tamer Dwyat](https://github.com/tameram)

For more information visit our [Team Page](https://github.com/mutasemNidal/Adopt-Saba/wiki/Team-Page)

# Related Documents : 
Visit [Project Inception](https://github.com/mutasemNidal/Adopt-Saba/wiki/Inception-Planning) to see project planning

For information in Hebrew enter [here](https://drive.google.com/open?id=12xhCzl1hKKChL8Hjabdt2-haNZNQrYTZ)

# Risks : 
|   | Risk's type | Risk | Severity (1-3)| Probability (1-3) |Response /Prevention program|
|---|-------------|------|---------------|-------------------|----------------------------|
|1  |Technology	|New Technology	|2	|1	|Take an online Mean course Build Prototype|
|2  |Resources	|Machines Breaking	|3	|2	|Back up all data & progress in the github|
|3  |Estimation	|Time Shortage	|3	|2	|Expectations management with the client along the way, maintenance of realistic goals|
|4  |Development |Lack of coordination between group members	|3	|2      |Medium
|5  |Estimation	|Client lack of confidence in his desires and needs	|2	|1	|We'll start with very clear work plan and write a program as modular as possible to enable future changes easily. Also, we'll create a prototype to present to the client as soon as possible|
|6  |Development	|Lack of back-end support	|3	|1	|Expectations management with the client, making sure they understand what needs to be done to keep the application running well after the end of development|
|7  |Estimation	|Needs changed	|3	|2	|Expectations management with the client, building a modular app so feasible changes could occur|


# Table of Contents : 
* [Introduction](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#introduction-)
  * [Goal](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#goal-)
  * [Scope](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#scope-)
    * [Front End](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#front-end)
    * [Back End](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#back-end)
    * [System Limitations](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#system-limitations)
    * [Performance and Reliability](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#performance-and-reliability)
  * [Glossary](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#glossary-)
* [Use Cases](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#use-cases-)
  * [Actor Table](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#actor-table)
  * [StakeHolder Table](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#stakeholder-table)
  * [Main Use Case Diagrams](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#main-use-case-diagrams)
  * [Application Use Case](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#application-use-case)
  * [Site Use Case](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#site-use-case)
* [User Stories](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#user-stories)
* [Other non functional requirements](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#other-non-functional-requirements)
  * [Hardware Requirements](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#hardware-requirements)
  * [Software Requirements](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#software-requirements)
  * [Additional Requirements](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#additional_requirements)
* [User Interface Prototype](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#user-interface-prototype)
* [Client review](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#client-review)

# Introduction : 
Adopt-Saba project aims to ease the loneliness of the elderly in the community and strengthen their sense of independence, through contact with student volunteers. The duo meets once a week in the elderly home, the content of the meetings varies according to the participants' interests. Our next step is to build an application that will allow volunteers to Write down their details in order to register for the program and specify the contents of the meeting with the elderly. We will transfer the details to the coordinators' interface so that they will check the details they had received and then submit final reports to the manager.

## Goal : 
The developed application will allow coordinator to manage volunteers meeting reports in an easy way, allow volunteers to report about the meetings in an easy way.

[to the contents](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#table-of-contents-)

## Scope : 
The product we developed is divided into two parts and two development environments: 
1. Web Application 
2. Mobile Application

Which communicate through external databases (Google Or Godaddy Server) and SQL – Queries . 
1. **Part One Web Application:**
  * **The server side** We developed in the language of PHP 7.2.4 latest version released, we used the CodeIgniter Web Framework environment, which is open source that provided for development and updating in the future.
  * **Client side** We have developed in different languages   :
    1. HTML-5 in which we defined the structure and content of the pages.
    2. CSS to design HTML patterns.
    3. JavaScript We used there  two important libraries, JQuery and Angular, to make the pages of the application to be more dynamic and more simple according to the requirements of the owner of the organization, and to reach the professional level of UI & UX.
2. **Part two Mobile Application:**
We developed the application in AngularJS mainly IONIC FRAMEWORK. 
The application works on the Android and IOS platforms with high level of graphic design, according to the requirements of the organization manager and to be at the professional level of UI & UX .

[to the contents](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#table-of-contents-)

### Front-End
* On the application: 
  * User (volunteer) report on volunteer meetings 
  * User (volunteer) provide private information 
* On the site:
  * User (coordinator) provide private information 
  * User (coordinator) collect the volunteer hours reports and fill monthly reports 
  * User permissions (Admin,coordinators) on the site
### Back-End
* Data persistence using a Database on the application and the site
* User permissions on the site
### System Limitations
* Internet disconnection will cause losing of reports
* limitation of volunteers number's
* Supports only android OS and IOS
### Performance and Reliability
* The application would be light
* The application will be optimized for mobile (android & iPhone) devices and computer devices 
* The application would be consistent with the given information

[to the contents](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#table-of-contents-)
# Glossary : 

|   |   Term  |                       Description                |
|---|---------|--------------------------------------------------|
| 1 | Admin   |A user who in practice can add or remove coordinators in the site |
| 2 |Coordinators|A user who in practice can edit the server stored information in the site|
| 3 |Volunteers|A user who in practice can fill information in the application|

[to the contents](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#table-of-contents-)

# Use Cases : 
## Actor Table
|   | Actor |                 Interests                |
|---|-------|----------------------------------------|
| 1 | Admin | The person that add and delete coordinators and he exist in the site use case   |  
| 2 | Coordinator | The actual person to edit the database and collect information from it, add and delete Volunteers and he exist in the application use case  |
| 3 | Volunteer | The person that fill reports on the volunteer hours on the application and he exist in the application use case|
| 4 | Database service | Holds all information regarding volunteers duration and information,including personal information on the volunteers and the coordinators and it exist in all the use cases|

## StakeHolder Table
|   | StakeHolder|                 Interests                |
|---|-------|----------------------------------------|
| 1 | The elderly | They are the main part of adopt-saba project but not used the Adopt-saba Applications    | 


[to the contents](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#table-of-contents-)

## Main Use Case Diagrams
<img width="600" src="https://i.imgur.com/AT0EBxS.jpg" alt="Main use case" border="0">

[to the contents](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#table-of-contents-)

## Mobile Application Use Case
<a href="https://image.ibb.co/kLU4Zx/useCase.png">
<img width="600" height="auto" src="https://image.ibb.co/kLU4Zx/useCase.png" alt="Application use case" border="0">
</a>

| Use cases elements | Details |
|--------------------|---------|
| Name | report page. |
| Brief Description | this use case send report to the coordinator. |
| Actors | coordinator, volunteer and database. |
| Preconditions |the data (username and password) of the volunteer should be correct. |
| Basic Flow  |  * The volunteer click on record button , The timer start counting <br> * During the meet he can attach pictures To the Report  <br>* When the Meeting end, The volunteer click on Finish button after that will appear form box <br> * He have to  fill the fields and answer the form questions . <br> * Then click on send button the report saved in database and sent to his coordinator  |
| Alternate Flows | if the volunteer hasn’t clicked on the start button he should contact with the coordinator. |
| Exception Flows |  if the volunteer details were wrong, error message will be shown. |
| Post Conditions | the volunteer report should be sent. |

[to the contents](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#table-of-contents-)

## Reports Storage Use Case
<img src="https://i.imgur.com/IgHlWlZ.jpg" alt="Website use case" border="0">

| Use cases elements | Details |
|--------------------|---------|
| Name | browsing reports |
| Brief Description | this use case collects all reports from any volunteer and shows them in a clear list. |
| Actors | coordinator, volunteer and database.. |
| Preconditions | the data (username and password) of the volunteer should be correct. |
| Basic Flow  |  * The coordinator click on browse report button.
                 * then list of the coordinator volunteers shown.
                 * and the coordinator can click on any volunteer to see the reports.   |
| Alternate Flows | if the volunteer hasn’t sent his report, nothing will be shown. |
| Exception Flows | if the coordinator details were wrong, error message will be shown. |
| Post Conditions | all the volunteers report list should be shown. |

[to the contents](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#table-of-contents-)

# User Stories
|   |   Story |                       Description                |
|---|---------|--------------------------------------------------|
|US1|New volunteer certificate |When a volunteer tries to register in the application, they need to identify themselves And approved by coordinators|
|US2|New coordinators certificate |The admin give the new coordinator user name and password|
|US3|Login to the site|When a coordinator tries to login in the site, they need to enter the user name and the password|
|US4|Login to the application|When a volunteer tries to login in the site, they need to enter the user name and the password|
|US4| Application | After the login the application give the volunteer to record the meeting and then the volunteer should fill the report and save it in the archive and send it at the end of the month to the coordinator|
|US5| Site | After the login the coordinators can follow the volunteers reports and can accept/reject or remove volunteers ,browsing the volunteers profile and contact the volunteers if there are exception cases |
|US6| Exception cases|The volunteer can report the exception cases and the coordinator recieve live notification to handle the case|
|US7| Send tips | The coordinators can send tips to their volunteer|
|US8| Mobile application platform | The application must run in the two popular platforms android and IOS|
|US9| Website platform |The website must run in the PC browser|

[to the contents](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#table-of-contents-)

# Other non functional requirements

## Hardware Requirements
A Database that will include the users details, contact information and a list that contains the volunteers reports. The users will logon using a device that supports a web applications.

## Software Requirements
* For the Site:
  * Internet Browser
* For the Application:
  * IOS 7 or later 
  * Android 5 or later 

## Additional Requirements
* User friendly interface
* Easy to use for technical and non-technical audience
* Protect sensitive user information 
* The colors of the application UI should be customized according to their [website](https://www.ametzsaba.org/)

[to the contents](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#table-of-contents-)

# User Interface Prototype
our project is divided for two parts : 
**First One is the reports management:**

<a href="https://ibb.co/fYBE27"><img width="20%" src="https://preview.ibb.co/hy4qaS/LOGIN_copy.jpg" alt="LOGIN_copy" border="0"></a>
<a href="https://ibb.co/ecfVaS"><img img width="20%" src="https://preview.ibb.co/j1kwFS/profile_copy.jpg" alt="profile_copy" border="0"></a>
<a href="https://ibb.co/enhMh7"><img img width="20%" src="https://preview.ibb.co/j34qaS/rakazem.jpg" alt="rakazem" border="0"></a>
<a href="https://ibb.co/bUaJUn"><img img width="20%" src="https://preview.ibb.co/mF0VaS/report.jpg" alt="report" border="0"></a><br />
**Second part is an application for Volunteers which work on android and ios:**

<a href="https://ibb.co/k8ba9n"><img width="10%" src="https://thumb.ibb.co/k8ba9n/1.jpg" alt="1" border="0"></a> 
<a href="https://ibb.co/hWtoUn"><img width="10%" src="https://thumb.ibb.co/hWtoUn/2.jpg" alt="2" border="0"></a> 
<a href="https://ibb.co/bN3Bh7"><img width="10%" src="https://thumb.ibb.co/bN3Bh7/3.jpg" alt="3" border="0"></a>
<a href="https://ibb.co/ixBWh7"><img width="10%" src="https://thumb.ibb.co/ixBWh7/4.jpg" alt="4" border="0"></a>
<a href="https://ibb.co/ebc427"><img width="10%" src="https://thumb.ibb.co/ebc427/5.jpg" alt="5" border="0"></a>
<a href="https://ibb.co/naYNpn"><img width="10%" src="https://thumb.ibb.co/naYNpn/6.jpg" alt="6" border="0"></a>

# Client review
The client surprised when he saw the prototype and told us that he didn't imagine it to be like this 
<a href="https://i.imgur.com/4nDg0Hz.png"><img width="250px" src="https://i.imgur.com/4nDg0Hz.png" alt="7" border="0"></a>
<a href="https://i.imgur.com/B6HLF3c.jpg"><img width="250px" src="https://i.imgur.com/B6HLF3c.jpg" alt="7" border="0"></a>

[to the contents](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#table-of-contents-)