## Information on connecting to your MS SQLEXPRESS database server.

This application uses the FirDAC component library to connect with the MS SQLEXPRESS database.

Connecting to the Database over IP

To connect to the SQL Server over IP, several important steps must be completed:

    Firewall Settings:
    Ensure the computer making the connection has the necessary SQL Server ports open. The computer hosting the database server must also allow inbound traffic on these ports.

    Router Port Forwarding:
    The hub/router must be configured with port forwarding rules to direct traffic to the computer running SQL Server.

    Enable IP Connections in SQL Server Express:
    By default, SQL Server Express (SQLEXPRESS) does not enable IP-based connections. Use the SQL Server Configuration Manager to enable TCP/IP support for the instance.

    Authentication Setup:

        If using SQL logins (username/password), these must be configured in the database server.

        If using Windows Domain authentication, the sqlcmd utility supports domain-based logins via the command line.

Setting up SQL Server access over IP can involve several moving parts. It’s often seen as part of the "black arts" of IT—don’t hesitate to ask someone in your club with IT experience for assistance.

To connect over IP not only must the computer connecting have the required SQL ports open but also the Hub must have port forwarding setup and enabled. Also the computer running the DB server must have specific ports enabled for IO. Importantly, by default IP isn't enabled in SQLEXPRESS. The SQLEXPRESS configuration utility must be used to enable service over IP. If user name and password is being used then this must be setup in SQLEXPRESS. (there is a sqlcmd - command line option - to use Domain logins for authentication.) There a lot of stuff to do. IT is often considered the black arts of computer science. Most clubs have someone with some IT experience. Reach out to them for help.

### FireDAC configuration file.

The FireDAC components used to interact with the SwimClubMeet database tables uses a special file named FDConnectionDef.ini.

When FireDAC connects it uses this file to initialize and formalize the connection. For security reasons this file is placed in the USERS appdata folder. If other users login to the same computer (under a different name) and are using SCM_TimeDrops, this file MUST exist in their appdata folder, else the connection cannot be made.

### Tools - FireDAC Explorer

Press Ok to start the stand-alone FireDAC's Connection Explorer.

![image](https://github.com/user-attachments/assets/fff9b82b-12ca-4004-9fe9-f8edda7045af)

To modify the SCM_TimeDrops FDConnectionDef.ini file,
1. Once the app is running, press the 'Open ConnDef File'  button and ...
2. Enter into the filename editbox ...
          %AppData%\Artanemus\SCM
   (Or browse to the user's appdata folder. AppData is a hidden system file.
    Full path: %SYSTEMDRIVE%\Users\%USERNAME%\AppData\Roaming
\Artanemus\SCM)
3. Select file FDConnectionDefs.ini
4. Press Open.
5. You will see the available connection definitions. Select MSSQL_SwimClubMeet.

Here you can modify, delete and create connection parameters. Save your 
changes and test the connection.





