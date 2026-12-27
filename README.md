# AttendNow

A meeting and activity attendance system in ASP.NET MVC 5 (.NET Framework 4.5.2), Entity Framework 6 and SQL Server: users, roles, departments, locations, meetings, invitations, attendance, reports and e-mail notices.

This repository holds the application code only. It does not run as it is, because these parts were left out:

- **Page theme.** The pages were written for INSPINIA 2.9, a paid theme that may not be shared. With your own licence, put its files in `AttendNow/Content`, `AttendNow/Scripts` and `AttendNow/fonts`.
- **Database.** The only copy held real records. The tables are described in `Models/AttendNowDB.edmx`; the stored procedures (`SP_...`) have to be written again.
- **PDF tool.** Install the Rotativa NuGet package for the `Rotativa` folder.

Put your own `SecretKey`, `EmailAddress` and `EmailPassword` in `AttendNow/Web.local.config`:

    <appSettings>
      <add key="SecretKey" value="..." />
      <add key="EmailAddress" value="..." />
      <add key="EmailPassword" value="..." />
    </appSettings>

Known weakness: passwords are stored encrypted, so whoever has the key can read them. They should be hashed instead.
