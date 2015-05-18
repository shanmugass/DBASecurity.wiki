# Release v1.0.0 Deployment notes
1. Download deployment files from [Download file](https://onedrive.live.com/redir?resid=6f883649f4eedad3!3739&authkey=!AHexbBMAkoG31tg&ithint=file%2czip)
2. Extract above ZIP file to Web Server
3. Create web site with the extracted folder in IIS
4. Enable Windows authentication for WebSite. [Configuration Steps](http://www.iis.net/configreference/system.webserver/security/authentication/windowsauthentication)
5. Create SQL Server database and [Execute create table script](https://github.com/shanmugass/DBASecurity/blob/master/DB-Script/DB-Script.sql). **Please ignore this step if you have already created database and tables**
6. Execute stored procedure script to database. [Script](https://github.com/shanmugass/DBASecurity/blob/master/DB-Script/Procedures.sql)
7. If required add execution permission to above stored procedures
8. Change connection string in the web.config 