# List Member RMS

A Windows desktop application for managing a directory of elected members (élus). It stores each member's identity, party, function and province in a SQL Server database, and shows who sits on the bureau and on the standing commissions. The interface is bilingual French / Arabic and built with DevExpress WinForms controls.

## Features

- **Member list** in a DevExpress grid showing French and Arabic names, function, party (sigle) and province
- **Add and edit members** (`Membres` form) with CIN, first and last name in French and Arabic, function, email, phone, date of birth, address, bank details (RIB, agency), party, province and a photo
  - Required-field validation
  - Function, party and province are picked from lookup lists loaded from the database
  - "Save", "Save and new" and "Clear" actions
  - Cancel (soft-delete) a member after confirmation; cancelled members are hidden from the list
- **Bureau members** and **standing commission members** views, built from the members' status records
- **Change a member's status** (`SituationFinal` form), which calls the `dbo.suivi_delai` stored procedure
- **Language switch** between French and Arabic: changes the culture and shows the matching columns in the grid
- **Print preview** of the member list from the ribbon
- **SMS composer** (`send_sms` form) with a live character counter that accounts for Arabic characters and warns past 160 characters (sending is not implemented yet)
- DevExpress skins and palette selector

## Tech Stack

- C# / .NET Framework 4.5.2 (Windows Forms)
- DevExpress WinForms 20.1 (Ribbon, Grid, Layout, NavBar, Editors, Printing)
- Dapper 1.50.2 and ADO.NET (`System.Data.SqlClient`)
- Microsoft SQL Server

## Project Structure

```
list_member_rms.sln
list_member_rms1/            # Main application
├── Program.cs               # Entry point, culture setup and database connection
├── accueil.cs               # Main window: ribbon, navigation, member/bureau/commission grids
├── Membres.cs               # Add / edit member form
├── SituationFinal.cs        # Change a member's status
├── send_sms.cs              # SMS composer
├── Fonctionfrm.cs           # Function (French / Arabic) form
├── Export Excel.cs          # Export form (work in progress)
├── membre.cs, Bureau.cs, Membres_des_Commissions.cs,
│   Fonction.cs, Sigle.cs, prevince.cs, Commissions.cs   # Data classes
└── Properties/DataSources/  # Data source definitions
list_member_rms/             # Initial empty WinForms project
```

## Getting Started

### Prerequisites

- Windows with Visual Studio
- .NET Framework 4.5.2
- DevExpress WinForms 20.1 installed (licensed)
- Microsoft SQL Server with a `list_member_rms` database containing the `membre`, `Fonction`, `Sigle`, `Province` and `Etat_Member` tables and the `dbo.suivi_delai` stored procedure (the database script is not included in this repository)

### Build and run

1. Open `list_member_rms.sln` in Visual Studio.
2. Restore the NuGet packages (Dapper).
3. Update the SQL Server connection string in `list_member_rms1/Program.cs` with your own server and credentials.
4. Choose the form to start with in `Program.Main` (`Application.Run(...)`), for example `new accueil()` for the main window.
5. Build and run the `list_member_rms1` project.

## Usage

- From the main window, use **Nouveau élus** to add a member, and right-click a row in the member grid to edit it or change its status.
- Use the navigation panel to switch between all members, bureau members and standing commission members.
- Use the **langue** menu (or the AR / FR buttons) to switch between Arabic and French.
