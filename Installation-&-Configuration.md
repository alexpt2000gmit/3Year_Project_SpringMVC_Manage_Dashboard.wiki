#### [The Project](https://github.com/alexpt2000gmit/3Year_Project_SpringMVC_Manage_Dashboard/wiki)   -   [User Guide](https://github.com/alexpt2000gmit/3Year_Project_SpringMVC_Manage_Dashboard/wiki/User-Guide)   -   [Technology](https://github.com/alexpt2000gmit/3Year_Project_SpringMVC_Manage_Dashboard/wiki/Technology)   -   [Installation & Configuration](https://github.com/alexpt2000gmit/3Year_Project_SpringMVC_Manage_Dashboard/wiki/Installation-&-Configuration)   -   [References](https://github.com/alexpt2000gmit/3Year_Project_SpringMVC_Manage_Dashboard/wiki/References)

## MYSQL: Create the database

```
CREATE DATABASE mymanager CHARACTER SET utf8 COLLATE utf8_general_ci;
```

## Eclipse: Create deployable WAR file for Java web application
![](https://github.com/alexpt2000gmit/3Year_Project_SpringMVC_Manage_Dashboard/blob/master/screenshot/createWARfile.gif)

## Start application on Tomcat Manager

### Using the UI manager:

1. Go to [<protocol>://]localhost:<port>/manager/html/ (usually localhost:8080/manager/html/)

This is also achievable from [<protocol>://]localhost:<port> > Manager App)

If you get:
```
403 Access Denied
````
go to %CATALINA_HOME%\conf\tomcat-users.xml and check that you have enabled a line like this:
```
<user username="tomcat" password="tomcat" roles="tomcat,role1,manager-gui"/>
```
2. In the Deploy section, WAR file to deploy subsection, click on Browse....

3. Select the .war file (E.g.: mymanager.war) > click on Deploy.
3. In the Applications section, you can see the name of your project (E.g.: mymanager).

4. Now just Start the application
![](https://github.com/alexpt2000gmit/3Year_Project_SpringMVC_Manage_Dashboard/blob/master/screenshot/TomcatManager.gif)


