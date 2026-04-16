GoFit streamlines the entire gym membership process. It supports two user roles:

Admin

System User

Each role has distinct permissions and responsibilities for managing members, plans, and reports.

👥 System User Workflow
The System User handles all day-to-day gym operations:

Registers new members and selects their preferred scheme (e.g., Gym + Cardio or Gym only).

Chooses membership duration — Quarterly, Half-Yearly, or Yearly — which determines the fee.

Issues a receipt and declaration form upon registration.

Collects member documents (address proof and photo ID).

Manages renewals when memberships expire.

Generates reports:

Monthly Collection Report

Yearly Collection Report

Renewal Report to track upcoming renewals.

🛠️ Admin Workflow
The Admin oversees the entire system:

Creates and deletes System Users.

Assigns roles (Admin or System User).

Adds new Schemes and Plans.

Reviews all reports:

Monthly and yearly collections.

Renewal summaries.

Uses insights from reports to plan new offers and attract more members.

🗄️ Database Setup
Create Database:  
Name it GOFITDBMVC.

Update Connection String in Web.config:

xml
<connectionStrings>
  <add name="Mystring" 
       connectionString="Data Source=sai-pc;Database=GOFITDBMVC;UID=sa;Password=Pass$123" 
       providerName="System.Data.SqlClient" />
</connectionStrings>
Run the Project:  
This will automatically create basic membership tables:

Users

webpages_Membership

webpages_OAuthMembership

webpages_Roles

webpages_UsersInRoles

Execute the SQL Script:  
Run GOFITDBMVC.sql to populate the database.
If you encounter an error about existing membership tables, remove the CREATE TABLE statements for those tables but keep the INSERT statements.

🔐 Login Credentials
Admin

Username: Admin

Password: 123456

System User

Username: User

Password: 123456