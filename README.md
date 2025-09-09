# TestTube

TestTube is a .NET 8 Web API for managing laboratory scientists and their equipment. It provides a simple RESTful API for tracking scientists, their departments, and the laboratory equipment assigned to them.

## Features

- **Scientists Management**: Track scientists with their name, department, email, and hire date
- **Equipment Management**: Manage laboratory equipment with details like name, serial number, manufacturer, purchase date, and price
- **RESTful API**: Simple and intuitive API endpoints for accessing and managing data
- **PostgreSQL Database**: Persistent storage using PostgreSQL with Entity Framework Core
- **Comprehensive Testing**: Includes unit and integration tests with in-memory database support

## API Endpoints

### Scientists

- `GET /scientists` - Get a list of all scientists
- `GET /scientists/{id}` - Get detailed information about a specific scientist, including their equipment

### Equipment

- `GET /equipment` - Get a list of all laboratory equipment
- `GET /equipment/{id}` - Get detailed information about a specific piece of equipment, including the scientist it's assigned to

## Technology Stack

- **Framework**: .NET 8 with Minimal API
- **ORM**: Entity Framework Core 8
- **Database**: PostgreSQL
- **Testing**: xUnit with in-memory database for integration tests

## Getting Started

### Prerequisites

- .NET 8 SDK
- PostgreSQL database

### Database Setup

The application is configured to use PostgreSQL. You have two options for configuring your database connection:

#### Option 1: Using .NET User Secrets (Recommended)

For development, it's recommended to use .NET User Secrets to store your database connection string instead of putting it directly in `appsettings.json`. This helps prevent accidental exposure of sensitive information in source control.

1. Initialize user secrets for the project (run this in the TestTube project directory):
   ```bash
   dotnet user-secrets init
   ```

2. Add your database connection string to user secrets:
   ```bash
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Database=testtube;Username=your_username;Password=your_password"
   ```

3. The application is already configured to use this connection string from user secrets in `Program.cs`.

### Running the Application

1. Clone the repository
2. Navigate to the project directory
3. Run the application:

```bash
cd TestTube
dotnet run
```

The API will be available at `http://localhost:5000` by default.

### Running Tests

To run the tests:

```bash
cd TestTube.Tests
dotnet test
```

## Data Model

### Scientist

- `Id` (int): Unique identifier
- `Name` (string): Scientist's full name
- `Department` (string): Department the scientist works in
- `Email` (string): Contact email
- `HireDate` (DateTime): Date when the scientist was hired
- `Equipment` (Collection): List of equipment assigned to the scientist

### Equipment

- `Id` (int): Unique identifier
- `Name` (string): Equipment name
- `SerialNumber` (string): Unique serial number
- `Manufacturer` (string): Equipment manufacturer
- `PurchaseDate` (DateTime): Date when the equipment was purchased
- `Price` (decimal): Purchase price
- `ScientistId` (int): ID of the scientist who owns this equipment
- `Scientist` (Navigation property): Reference to the scientist

## Seed Data

The application comes pre-configured with seed data for testing:

### Scientists:
- Marie Curie (Physics)
- Albert Einstein (Physics)
- Rosalind Franklin (Chemistry)

### Equipment:
- Microscope (assigned to Marie Curie)
- Centrifuge (assigned to Marie Curie)
- Spectrometer (assigned to Albert Einstein)
- PCR Machine (assigned to Rosalind Franklin)

## License

[MIT License](LICENSE)