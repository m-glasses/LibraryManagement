# LibraryManagement

A web-based library management system built with **ASP.NET Core MVC**, **Entity Framework Core**, and **SQL Server**.

LibraryManagement is designed to manage library operations, including book catalog management, physical book copies, borrowing and returning workflows, reservations, user accounts, and wallet transactions.

> **Project Status:** In Development

## Features

### Book Management
- Manage books and their bibliographic information.
- Manage physical copies of each book.
- Track total and available copies.
- View book details and availability information.

### Loan Management
- Borrow books and assign available physical copies.
- Track active, pending-return, and completed loans.
- Request book returns and confirm returned books.
- Calculate borrowing costs and late fees.
- Support loan renewal with configurable limits.
- Enforce reservation priority during the borrowing process.

### Reservation Management
- Reserve books that are currently unavailable.
- Track reservation status and expiration dates.
- Prevent duplicate active reservations.
- Cancel reservations.

### User Management and Authentication
- User registration and login.
- Role-based authorization using ASP.NET Core Identity.
- Separate administrative and regular-user areas.
- Manage user information and account status.

### Wallet and Payments
- Individual wallets for users.
- Deposit and withdrawal operations.
- Transaction history.
- Payment attempt tracking.
- ZarinPal payment gateway integration.

### Library Settings
Library settings are used to configure:
- Loan duration.
- Daily borrowing rate.
- Late return fee.
- Maximum renewal count.
- Renewal duration.
- Reservation expiration period.

## Technologies

| Technology | Purpose |
|---|---|
| C# | Main programming language |
| .NET 10 | Application platform |
| ASP.NET Core MVC | Web application framework |
| Entity Framework Core 10 | ORM and data access |
| SQL Server | Relational database |
| ASP.NET Core Identity | Authentication and authorization |
| Bootstrap 5.3.8 | Responsive UI framework |
| HTML, CSS, JavaScript | Frontend development |
| Blazor Persian DatePicker | Persian date selection |
| ZarinPal | Payment gateway integration |

## Project Structure

The project follows a layered organization, separating controllers, services, data access, domain models, DTOs, and ViewModels.

```text
LibraryManagement/
│
├── Areas/
│   └── Admin/
│       ├── Controllers/
│       ├── ViewModels/
│       └── Views/
│
├── Configuration/
│
├── Constants/
│
├── Controllers/
│
├── Data/
│   ├── Configurations/
│   ├── LibraryDbContext.cs
│   └── SeedData.cs
│
├── DTO/
│
├── Exceptions/
│
├── Helper/
│
├── Migrations/
│
├── Models/
│
├── Services/
│   ├── Interfaces/
│   └── ZarinPal/
│
├── ViewModels/
│
├── Views/
│
├── wwwroot/
│   ├── css/
│   ├── js/
│   └── lib/
│
├── Program.cs
└── LibraryManagement.csproj
```

## Architecture

The application separates responsibilities into different parts:

- **Controllers:** Handle HTTP requests, validate input, and coordinate application workflows.
- **Services:** Contain business logic and application operations.
- **Models:** Represent the main domain entities.
- **DTOs:** Transfer data between application layers.
- **ViewModels:** Provide data specifically required by MVC views.
- **Data:** Contains the EF Core DbContext, entity configurations, and seed data.
- **Migrations:** Track database schema changes.

Entity Framework Core is used for database operations, while dependency injection manages application services.

## Database

The application uses SQL Server with Entity Framework Core Code First migrations.

Main entities include:

- Book
- BookCopy
- Loan
- Reservation
- User
- Wallet
- WalletTransaction
- PaymentAttempt
- LibrarySettings

### Database Setup

1. Create a SQL Server database instance.
2. Configure the connection string in your local configuration.
3. Apply the existing EF Core migrations.

Using Package Manager Console:

```powershell
Update-Database
```

Or using the .NET CLI:

```bash
dotnet ef database update
```

## Getting Started

### Prerequisites

Make sure you have installed:

- .NET 10 SDK
- SQL Server
- Visual Studio 2022 or a compatible IDE
- Entity Framework Core tools

### Installation

Clone the repository:

```bash
git clone https://github.com/m-glasses/LibraryManagement.git
```

Navigate to the project directory:

```bash
cd LibraryManagement
```

Restore dependencies:

```bash
dotnet restore
```

### Configuration

Configure your database connection string in `appsettings.json` or, preferably, in User Secrets for local development.

Example:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER;Database=LibraryManagement;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

Configure the ZarinPal options using your own credentials and the appropriate gateway endpoints.

**Never commit real database credentials, payment gateway secrets, or production configuration values to source control.**

### Run the Application

```bash
dotnet run
```

The application will start using the configured ASP.NET Core environment and launch settings.

## Initial Data

The application includes a seed data initializer that creates:

- Default library settings.
- Admin and User roles.
- An initial administrator account.

The current development seed implementation contains a predefined administrator password. Replace this behavior with secure configuration before deploying the application.

## Development Notes

- Database schema changes are managed through EF Core migrations.
- Business rules are implemented in service classes.
- Administrative functionality is separated using MVC Areas and role-based authorization.
- Loan and reservation workflows use explicit status values.
- Wallet transactions maintain a record of deposit and withdrawal operations.

## Future Improvements

Planned improvements include:

- Completing administrative reservation management.
- Improving loan editing and cancellation workflows.
- Completing wallet transaction administration.
- Implementing library settings management.
- Developing administrative and user dashboards.
- Expanding automated testing.
- Improving audit logging and concurrency handling.
- Completing project documentation.

## License

This project is currently intended for educational and portfolio purposes.

