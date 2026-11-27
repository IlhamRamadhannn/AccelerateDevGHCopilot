# Library App

## Description

Library App is a .NET console application for managing library patrons, books, and loans. It uses a clean architecture that separates core entities and business logic from JSON-based data access and the console interface. Library records are stored in JSON files.

## Project Structure

- `AccelerateDevGHCopilot.sln` — Solution file.
- `src/`
	- `Library.ApplicationCore/`
		- `Entities/` — Authors, books, book items, loans, and patrons.
		- `Enums/` — Status values for loan returns, extensions, and membership renewals.
		- `Interfaces/` — Contracts for repositories and services.
		- `Services/` — Patron and loan business logic.
	- `Library.Console/`
		- `Program.cs` — Configures dependency injection and starts the app.
		- `ConsoleApp.cs`, `ConsoleState.cs`, `CommonActions.cs` — Console interaction and state.
		- `appSettings.json` — Application configuration.
		- `Json/` — JSON data for authors, books, book items, loans, and patrons.
	- `Library.Infrastructure/`
		- `Data/` — JSON data loading, saving, and repository implementations.
- `tests/`
	- `UnitTests/` — Unit tests for application services, with test data factories.

## Key Classes and Interfaces

- **Entities:** `Author`, `Book`, `BookItem`, `Loan`, and `Patron` represent library records.
- **Interfaces:** `ILoanRepository`, `IPatronRepository`, `ILoanService`, and `IPatronService` define data-access and business-service contracts.
- **Services:** `LoanService` and `PatronService` implement loan and patron operations.
- **Data access:** `JsonData` loads and saves JSON records; `JsonLoanRepository` and `JsonPatronRepository` provide repository implementations.
- **Console:** `ConsoleApp` coordinates the interactive application.

## Usage

From the solution directory, run the console application:

```bash
dotnet run --project src/Library.Console/Library.Console.csproj
```

Run the unit tests with:

```bash
dotnet test tests/UnitTests/UnitTests.csproj
```

Follow the console prompts to search for patrons and manage their loans.

## License

Refer to the repository-level `LICENSE` file for the applicable license terms.
