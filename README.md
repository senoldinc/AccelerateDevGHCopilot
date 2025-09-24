# Library App

## Description

Library App is a console-based library management system built with .NET. It allows users to search for patrons, view and manage book loans, and handle membership renewals. The application uses a clean architecture, separating core business logic, infrastructure, and presentation layers, and persists data in JSON files.

## Project Structure

- AccelerateDevGHCopilot.sln
- README.md
- src/
    - Library.ApplicationCore/
        - Library.ApplicationCore.csproj
        - Entities/
        - Enums/
        - Interfaces/
        - Services/
    - Library.Console/
        - appSettings.json
        - CommonActions.cs
        - ConsoleApp.cs
        - ConsoleState.cs
        - Library.Console.csproj
        - Program.cs
        - Json/
    - Library.Infrastructure/
        - Library.Infrastructure.csproj
        - Data/
- tests/
    - UnitTests/
        - LoanFactory.cs
        - PatronFactory.cs
        - UnitTests.csproj
        - ApplicationCore/
        - ...

## Key Classes and Interfaces

- **ConsoleApp**  
  Main class for the console UI and application workflow ([src/Library.Console/ConsoleApp.cs](src/Library.Console/ConsoleApp.cs)).

- **Program**  
  Application entry point, sets up dependency injection and configuration ([src/Library.Console/Program.cs](src/Library.Console/Program.cs)).

- **JsonData**  
  Handles loading, saving, and populating entities from JSON files ([src/Library.Infrastructure/Data/JsonData.cs](src/Library.Infrastructure/Data/JsonData.cs)).

- **JsonPatronRepository**  
  Implements patron data access using JSON ([src/Library.Infrastructure/Data/JsonPatronRepository.cs](src/Library.Infrastructure/Data/JsonPatronRepository.cs)).

- **JsonLoanRepository**  
  Implements loan data access using JSON ([src/Library.Infrastructure/Data/JsonLoanRepository.cs](src/Library.Infrastructure/Data/JsonLoanRepository.cs)).

- **IPatronRepository, ILoanRepository, ILoanService, IPatronService**  
  Core interfaces for repository and service abstractions ([src/Library.ApplicationCore/Interfaces/](src/Library.ApplicationCore/Interfaces/)).

- **Entities**  
  Domain models such as Patron, Loan, Book, Author ([src/Library.ApplicationCore/Entities/](src/Library.ApplicationCore/Entities/)).

## Usage

1. **Build the project:**
   ```sh
   dotnet build