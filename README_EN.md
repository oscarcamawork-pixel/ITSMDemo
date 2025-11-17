# ITSM Demo (Local ASP.NET Core Application)

README – ITSM Demo (Local ASP.NET Core Application)

Overview
This application is a full ITSM (IT Service Management) demo built in ASP.NET Core MVC. It manages users, devices and requests, simulating a real support environment. It runs fully local using a bundled SQLite database.

Main features
1. Requests
- Full ticket list.
- Sorting and filtering.
- Link to user profile.
- Tickets can be opened or closed.
- Simple and multipetition requests are created already closed.

2. User profile
- Name, email, simulated AD groups, assigned devices.
- Direct links from devices and requests.
- Fast user search.

3. Device inventory
- Full device list.
- Column filters and global search.
- Export to Excel.
- Link to user profile per device.

4. Simple request
- Individual add/remove actions (printers, computers, mobiles).
- Free-text requester field.
- Auto-validation.

5. Multipetition by Excel
Expected format:
username, full_name, email, requester_name, action_type, device_type, device_name
Includes validation, suggestions and bulk request creation.

6. AD Simulation
- Groups per user.
- Combined user search.

7. Demo Resources
Excel examples and full ZIP located in wwwroot/examples/.

Requirements
- .NET 8 SDK
- Visual Studio Code or VS2022

How to run
dotnet run
http://localhost:5000/

Credits
Developed by Oscar Camacho.
