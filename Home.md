  # Knight-Swift Logistics
This project is manage load progress for the knight-swift loads for the carriers.
this project has three part
- Web Application
  - built in ASP.Net MVC
  - Web app has 2 functional parts
    - Public Loadboard (Open for all, no login require)
    - My Load (Secured with authentication & authorization by login credentials)
- Driver mobile App (developed separatly for android and IOs)
- REST API for communication between WebApp, mobileApp & the Internal Database
 

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

### Repository 

[Clone knight .net code](https://github.com/gate6/knightcarrier)


### Project Structure

- KnightCarrier.Web
  - Main project which holds all presentation layors for the web app.
- KnightCarrier.WebAPI
  - Contains all REST APIs to provide data via the the Rest Call for web and Mobile App.
- KnightCarrier.ViewModel
  - Collection of all ViewModel classes used in all projects, these classes communicat data betwwen different project.
- KnightCarrier.Utils
  - Contains classes to have common functionality accross all projects.
- KnightCarrier.Repositories
  - contains classes and code to communicate with the data project and provide result in ViewModels classed to other project
- KnightCarrier.ReportsApi
  - API Based system for all kind of reporting in the application.
- KnightCarrier.Data
  - Contains edmx classes and structure to deal directly with the SQL Server database.
- KnightCarrier.Bll
  - Contains classes to perform businness logic on the data provided by different projects.
- KnightBackgroundServices
- KnightCleanUpService
  - perform veriouse cleaning operation onece in a day.
- KnightEmailServices
  - system to send all emails in background.
- KnightLoadSync.WebApi
  - Contains classes to perform syncing functionality between Web & TMW loads.
- KnightLoadSync.Bll
  - - Contains classes to perform business logics for syncing functionality between Web & TMW loads.

### Prerequisites

What things you need to install the software and how to install them

- .Net Framwork (4.6.1)
- Web API	2.0
- ReactJS	15.4
- Azure DocumentDb	
- SignalR	2.0
- Google Map	
- MS Sql server 2014	
- Firebase real time database	
- FCM (Push Notification)	
- WPS Writer	


### Installing

A step by step series of examples that tell you have to get a development env running

#### Install Visual Studio

Download the setup and follow the instruction as descibe in the followin url

[Visual Studio Setup](https://msdn.microsoft.com/en-us/library/e2h7fzkw.aspx)


#### Install MS Sql Server 2014 and above
[MS Sql Server](https://www.microsoft.com/en-us/download/details.aspx?id=53168)

#### Google API keys for Map
[Google Map Key](https://developers.google.com/maps/documentation/javascript/get-api-key)

#### Install fireBase
[Firebase](https://firebase.google.com/docs/database/rest/start)

#### Download and Install WPS
[WPS](https://www.wps.com/download/)

#### Setting Firebase Cloud Messaging(FCM)
[FCM](https://firebase.google.com/docs/cloud-messaging/)

#### Install Signal R
[Signal R](https://www.nuget.org/packages/microsoft.aspnet.signalr)

#### Downloading and Installing React.Net
[React.Net](https://reactjs.net/getting-started/download.html)


#### Getting Started with Azure DocumentDB 
[Azure DocumentDB](https://docs.microsoft.com/en-us/azure/cosmos-db/sql-api-get-started)

###  Configurations

#### Setting in Web.config

##### Document Path
```
<add key="DocumentsPath" value="E:\xxx\xxx\xxx\xxx\xxx\web\KnightCarrier.Web\"/>
```
##### Database Connecton String
````
<add name="DefaultConnection" connectionString="Data Source=your Db name;initial catalog=KnightCarrier;user id=your user name;password=your db password ;" providerName="System.Data.SqlClient"/>
````

````
    <add name="KnightCarrierEntities" connectionString="metadata=res://*/Store.KnightCarrierModel.csdl|res://*/Store.KnightCarrierModel.ssdl|res://*/Store.KnightCarrierModel.msl;provider=System.Data.SqlClient;provider connection string=&quot;data source=your db name ;initial catalog=KnightCarrier;user id=your db user name;password=your db Password ;MultipleActiveResultSets=True;App=EntityFramework&quot;" providerName="System.Data.EntityClient"/>
````
##### Document DB Name
````
 <add key="database" value="your db name"/>
`````
##### SMTP Setting for mails

````
 <system.net>
    <mailSettings>
      <smtp>
        <network host="your smtp server" userName="your smtp user name" password="smtp password" port="587" enableSsl="true"/>
      </smtp>
    </mailSettings>
  </system.net>
````
##### Email from setting
````
  <add key="FromEmailAddress" value="donotreply@xyz.com"/>
`````