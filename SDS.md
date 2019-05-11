   # SDS - Software Design Specification
   ## Introduction Document Goals
According to the use cases and the user stories we described on the SRS page before, we'll build a guideline scheme for our project.
This Document will describe the system architecture.

The goals of design page are:

* Preparation for the realization of our software.
* Help us to split the tasks of the implementation between team members.
* Checking correctness of software design.
* Risk table and demands chart prioritizing.
* Realizing preparation clearly code.
* Focus on the developments we should think about in advance, before we start coding.

In this document you will find several diagrams: Deployment diagram,Class diagram and state chart.
### Capabilities
|   | Ability | Risk | Description |
|---|---------|------|---------------|
|1|Lack of database|High|Offering a free database or using an existing one|
|2|Creating new volunteer or coordinator|High|Making sure that the database is usable|
|3|Generate UI & UX |High|Creating UI & UX  that will be simple and  easy .|
|4|Management|High|coordinators will be able to monitor the activities of all the volunteers in a meeting and remove volunteers if needed|
|4|App usage |Medium |Keeping user experience simple|
|5|Message system |Low| allow the volunteer to send exception message to his coordinator|
### Main Product Features 
1. volunteer panel.

The volunteers will be able to sign up to the service  and the admin will accept there requests by this way we will guard our App from foreign users.
the volunteers panel will supply a dedicated features that includes:
* report meeting with the grandfather.
* attach photos of the meeting.
* send notifications  to his coordinator in An exceptional event.

2. coordinators panel 

the coordinators panel will supply a dedicated features that includes:
* Add, Edit or delete a volunteer to/from the DB and specify it's specializations.
* receive notifications from all volunteers.
* display the reports of all the volunteers by month .

3. Admin panel
* the admin can add or delete coordinators to the service.
* display the reports by month for all area .

# Related Documentation
* [Risk Management](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification#risks-)
* [User Manual](https://github.com/mutasemNidal/Adopt-Saba/wiki/User-Manual)
* [SRS ](https://github.com/mutasemNidal/Adopt-Saba/wiki/SRS-Software-Requirements-Specification)
# UML Modeling
## Class Diagram
![class diagram](https://image.ibb.co/cDfxBn/class_diagram_5.png)
## Deployment Diagram
![Deployment diagram](https://image.ibb.co/ezNVRn/deployment_Diagram.png)

|   | Part | Description | Connection |
|---|---------|------|---------------|
|1|<b>WebServer</b>|Our application is installed on a server. Its core is MVC. This section is designed to manage the data that comes to devices from the databases and vice versa . <br/> <br/> <b>  *Execution environment :</b> is php mainly Codeigniter Framework <br> <b> *File Extension :</b> is (index.php , javascript.js , file.html , style.css )| <b>connected to the DataBase</b> by IP/TCP connection <br/><b> connected to the client device </b> by HTTP request (AJAX)  |
|2|<b>DataBase</b>|its a base to save the required data of our project  | <b> WebServer connected Database </b> by TCP/IP <br/> <b>*Server type :</b> MariaDB <br/> <b>*Server charset:</b> UTF-8 Unicode (utf8) |
|3| <b> WebBrowser <b> | This section is intended for coordinators & Admin <br> they can access the webserver interface by this device  . <br/><br/> <b>  *Execution environment :</b> any Type of Browser (chorm , explorer , fireFox or etc ..) | This device connected by HTTP with  WebServer |
|4| <b> Mobile <b>| This section is intended for volunteers </br> they can access the webserver interface by this device  . </br><br/><br/> <b>  *Execution environment : Andriod Or ios .</b> <br> <b> *File Extension :</b> .apk  | This device connected by HTTP with  WebServer | 

## CRC Diagram
![CRC Diagram](https://github.com/mutasemNidal/Adopt-Saba/blob/master/pic/CRC%20Maker-page-001.jpg)
## Behaviour: State Diagrams
This state Diagram describes how users can use our Application Such as registration, login, meeting documentation , etc .<br>
![state chart](https://image.ibb.co/je8Z2S/report_state_chart.png)
# Persistence
![state chart](https://github.com/mutasemNidal/Adopt-Saba/blob/master/diagram.png)

<b>WebServer</b>
* unzip the CodeIgniter files ( folders , css , html , php , js )
* upload the unzipped files to the php server (godady)
* files type is with extensions ( .php , .js , .css ,.html )

<b>MobileServer</b>
* minify the ionic source and remove the debugging capabilities from the APK
* after minify upload the minimized files to firebase  
* in the fireBase the app saved as apk file
# Non-functional Requirements
* The mobile app run in two platforms Android & IOS as required.
* only the coordinator can submit the volunteer sign up as required .
* the language of the app is English as required.
* Unique key ID number.
* the coordinator see a sum of the hours of volunteer meetings by month.
# Initial Test Plan (optional)
In order to make sure that our program will create genuine reports and will show the correct and realistic statistics, there is a need in tests that will verify this issue.
* Accessing from different Mobile Phones .
* creating dummy accounts and check the behavior the application.
* After insert a new volunteers to the BD there is a need to verify that all data was fully and correctly uploaded.
* check Add and remove volunteers by the coordinator.
* Creating a genuine report that reflects the correct information.
* Check the availability of push notifications by sending Exceptional event and attendance form submit.
* Build prototype sketch and present it to the client
* Testing the application with the client framework
* Test the database by trying to save a lot of information and see how we maintain it effectively.

 